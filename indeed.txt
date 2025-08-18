
import time
import random
import traceback
from typing import List, Dict
from urllib.parse import urljoin

import pandas as pd

import undetected_chromedriver as uc
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.common.exceptions import (
    TimeoutException, NoSuchElementException, StaleElementReferenceException
)


BASE_URL = ("https://www.indeed.com/jobs?"
            "q=developer&sc=0bf%3Aexrec%28%29%2Ckf%3Aexplvl%28ENTRY_LEVEL%29%3B"
            "&fromage=1&vjk=7b63c970a6a7ce91")

CHROMEDRIVER_PATH = r"D:\chromedriver-win64\chromedriver-win64\chromedriver.exe"
OUTPUT_XLSX = r"E:\Projects\indeed.xlsx"

MAX_PAGES = 10               # first 10 pages
PAGE_SIZE = 10               # Indeed increments by 10 (start=0,10,20,...)
GLOBAL_TIMEOUT = 20          # seconds max wait for page elements
SLEEP_MIN, SLEEP_MAX = 0.8, 1.8  # polite randomized delay between actions


def make_driver() -> uc.Chrome:
    """Create an undetected Chrome driver with sensible anti-detection options."""
    opts = uc.ChromeOptions()
    # A few sensible options; keep visible to help avoid blocks
    opts.add_argument("--disable-blink-features=AutomationControlled")
    opts.add_argument("--start-maximized")
    opts.add_argument("--no-sandbox")
    opts.add_argument("--disable-dev-shm-usage")
    # You may run headless if you want; often visible is safer for Indeed
    # opts.add_argument("--headless=new")

    # Create driver using your local ChromeDriver binary
    driver = uc.Chrome(driver_executable_path=CHROMEDRIVER_PATH, options=opts)
    driver.set_page_load_timeout(60)
    return driver


def rand_sleep(a=SLEEP_MIN, b=SLEEP_MAX):
    time.sleep(random.uniform(a, b))


def human_check(page_source: str) -> bool:
    """Basic checks for bot walls/captcha pages."""
    text = page_source.lower()
    return any(
        kw in text for kw in [
            "verify you are a human",
            "unusual traffic",
            "captcha",
            "are you a robot"
        ]
    )


def safe_text(parent, css_list: List[str]) -> str:
    """Try multiple CSS selectors; return first non-empty text found."""
    for css in css_list:
        try:
            el = parent.find_element(By.CSS_SELECTOR, css)
            txt = el.text.strip()
            if txt:
                return txt
        except Exception:
            continue
    return ""


def absolute_href(base: str, href: str) -> str:
    try:
        return urljoin(base, href)
    except Exception:
        return href or ""


def get_job_cards(driver):
    """
    Return a list of job card containers.
    Indeed changes classes often; use several fallbacks that have been stable.
    """
    css_candidates = [
        'div.cardOutline',                        # common wrapper
        'div.slider_container',                   # another wrapper
        'div.job_seen_beacon',                    # older wrapper
        'div[class*="jobsearch-ResultList"] div[class*="card"]',
    ]
    cards = []
    for css in css_candidates:
        found = driver.find_elements(By.CSS_SELECTOR, css)
        if found and len(found) > len(cards):
            cards = found
    return cards


def extract_card_data(card, current_url: str) -> Dict:
    """
    Extract primary data from the list card (no click):
    Title, Company, Location, Salary, Indeed Job Link
    """
    data = {
        "job_title": "",
        "company": "",
        "location": "",
        "salary": "",
        "indeed_job_link": "",
        "employer_site": ""  # to be filled from detail page if available
    }

    # Title + link
    try:
        # Most stable: h2.jobTitle a
        a = None
        for sel in ['h2.jobTitle a', 'a[id^="jobTitle"]', 'a.jcs-JobTitle', 'h2 a']:
            try:
                a = card.find_element(By.CSS_SELECTOR, sel)
                if a:
                    break
            except Exception:
                continue
        if a:
            data["job_title"] = (a.text or "").replace("- job post", "").strip()
            href = a.get_attribute("href") or a.get_attribute("data-href") or ""
            data["indeed_job_link"] = absolute_href(current_url, href)
    except Exception:
        pass

    # Company
    data["company"] = safe_text(card, [
        'span.companyName',
        'span[data-testid="company-name"]',
        'div.company_location span:first-child',
        'a[data-testid="company-name"]'
    ])

    # Location
    data["location"] = safe_text(card, [
        'div.companyLocation',
        'div[data-testid="text-location"]',
        'span.job-location'
    ])

    # Salary (if present)
    data["salary"] = safe_text(card, [
        'div.metadata.salary-snippet-container',
        'div.salary-snippet-container',
        'span.salary-snippet',
        'div[data-testid="attribute_snippet_testid_0"]'
    ])

    return data


def extract_employer_site_from_detail(driver, job_url: str) -> str:
    """
    Open the job detail in a new tab and try to find an external "Apply on company site"
    or any outbound link that isn't Indeed. Return the first such URL found.
    """
    if not job_url:
        return ""

    original = driver.current_window_handle
    employer_site = ""

    try:
        driver.execute_script("window.open(arguments[0], '_blank');", job_url)
        rand_sleep()
        driver.switch_to.window(driver.window_handles[-1])

        # Wait for body
        try:
            WebDriverWait(driver, GLOBAL_TIMEOUT).until(
                EC.presence_of_element_located((By.TAG_NAME, "body"))
            )
        except TimeoutException:
            pass

        if human_check(driver.page_source):
            # If blocked, bail out silently for this job
            return ""

        # Look for explicit "Apply on company site"/"Employer site" buttons
        button_css = [
            'a[aria-label*="company site" i]',
            'a[aria-label*="employer site" i]',
            'a:contains("company site")',  # not supported, but left for clarity
            'a:contains("employer site")',
            'a[data-tn-element="applyOnCompanySite"]',
            'a[data-tn-element="companyWebsite"]',
            'a[rel="noopener"]',
            'a[rel="nofollow noopener"]',
            'a[rel="nofollow"]'
        ]

        # Selenium CSS doesn't support :contains; use a broader strategy:
        links = driver.find_elements(By.CSS_SELECTOR, 'a[href^="http"]')
        for ln in links:
            try:
                href = ln.get_attribute("href") or ""
                # Skip Indeed/internal/mail links
                if not href:
                    continue
                low = href.lower()
                if any(bad in low for bad in ["indeed.", "mailto:", "javascript:"]):
                    continue

                # Prefer links whose visible text suggests "apply/company/employer"
                visible = (ln.text or "").strip().lower()
                if any(kw in visible for kw in ["apply", "company", "employer", "site"]):
                    employer_site = href
                    break

                # Fallback: take first decent-looking outbound link
                if not employer_site:
                    employer_site = href
            except Exception:
                continue

    except Exception:
        # swallow detail-page errors to keep the pipeline running
        employer_site = ""
    finally:
        # Close detail tab if we opened it
        try:
            if len(driver.window_handles) > 1:
                driver.close()
                driver.switch_to.window(original)
        except Exception:
            pass

    return employer_site


def scrape_page(driver, url: str) -> List[Dict]:
    """Scrape a single results page."""
    records: List[Dict] = []
    driver.get(url)
    rand_sleep(1.2, 2.2)

    # Wait for job list container or at least some job cards
    try:
        WebDriverWait(driver, GLOBAL_TIMEOUT).until(
            EC.any_of(
                EC.presence_of_element_located((By.CSS_SELECTOR, 'div#mosaic-provider-jobcards')),
                EC.presence_of_element_located((By.CSS_SELECTOR, 'div.cardOutline')),
            )
        )
    except TimeoutException:
        pass

    if human_check(driver.page_source):
        print("⚠️ Human verification page detected on:", url)
        return records

    cards = get_job_cards(driver)
    if not cards:
        return records

    for idx, card in enumerate(cards, start=1):
        try:
            data = extract_card_data(card, url)

            # Try to enrich with employer site from detail page (best-effort)
            data["employer_site"] = extract_employer_site_from_detail(
                driver, data.get("indeed_job_link", "")
            )

            records.append(data)
        except StaleElementReferenceException:
            # Card updated while reading; skip gracefully
            continue
        except Exception:
            # Log and keep going
            print("Error parsing a card:", traceback.format_exc())
            continue
        finally:
            rand_sleep()
    return records


def build_page_url(base_url: str, page_index: int) -> str:
    """Create the page URL using start=page_index*10."""
    start = page_index * PAGE_SIZE
    sep = "&" if "?" in base_url else "?"
    if "start=" in base_url:
        # normalize by removing any existing start
        from urllib.parse import urlsplit, urlunsplit, parse_qsl, urlencode
        parts = urlsplit(base_url)
        q = dict(parse_qsl(parts.query))
        q["start"] = str(start)
        base_url = urlunsplit((parts.scheme, parts.netloc, parts.path, urlencode(q), parts.fragment))
        return base_url
    return f"{base_url}{sep}start={start}"


def main():
    all_rows: List[Dict] = []
    driver = None
    try:
        driver = make_driver()

        for page in range(MAX_PAGES):
            page_url = build_page_url(BASE_URL, page)
            print(f"Scraping page {page+1}/{MAX_PAGES}: {page_url}")
            rows = scrape_page(driver, page_url)
            print(f"  -> found {len(rows)} jobs on this page")
            all_rows.extend(rows)

            # If a page returns zero jobs, break early (likely filtered out or end)
            if page > 0 and len(rows) == 0:
                print("No jobs found on this page; stopping early.")
                break

            # small rest between pages
            rand_sleep(1.5, 2.5)

    except Exception as e:
        print("Fatal error:", e)
        print(traceback.format_exc())
    finally:
        if driver:
            try:
                driver.quit()
            except Exception:
                pass

    # Deduplicate by link + title
    if all_rows:
        df = pd.DataFrame(all_rows)
        df.drop_duplicates(subset=["indeed_job_link", "job_title"], keep="first", inplace=True)
        # Reorder columns
        cols = ["job_title", "company", "location", "salary", "indeed_job_link", "employer_site"]
        df = df.reindex(columns=cols)

        # Save to Excel
        try:
            with pd.ExcelWriter(OUTPUT_XLSX, engine="openpyxl") as writer:
                df.to_excel(writer, index=False, sheet_name="Indeed_Jobs")
            print(f"Saved {len(df)} rows to: {OUTPUT_XLSX}")
        except Exception as e:
            print("Failed to save Excel:", e)
            print("Tip: Close the file if it is open, then re-run.")
    else:
        print("No data scraped.")


if __name__ == "__main__":
    main()

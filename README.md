Here’s a **README.md** you can use for my Indeed job scraper project:

---

# Indeed Job Scraper 💼

This Python script scrapes **job listings from Indeed.com** using **undetected-chromedriver (Selenium)** to help bypass bot detection. It extracts job title, company name, location, salary, job link, and employer site (if available).

The results are saved into an Excel file.

---

## Features ✨

* Scrapes job postings (title, company, location, salary, links).
* Opens each job detail page to try and capture the **employer’s application site**.
* Polite scraping with random sleeps between requests.
* Handles multiple pages (default: **first 10 pages**).
* Saves output to Excel (`indeed.xlsx`).
* Uses **undetected-chromedriver** to reduce CAPTCHAs and human verification.

---

## Requirements ⚙️

Install the required dependencies:

```bash
pip install undetected-chromedriver selenium pandas openpyxl
```

You’ll also need:

* **Google Chrome** installed
* **ChromeDriver** (matching your Chrome version).

  * In the script, update the path:

```python
CHROMEDRIVER_PATH = r"D:\chromedriver-win64\chromedriver-win64\chromedriver.exe"
```

---

## Usage 🚀

1. Clone or download this project.
2. Update the output file path if needed:

```python
OUTPUT_XLSX = r"E:\Projects\indeed.xlsx"
```

3. Run the script:

```bash
python indeed_scraper.py
```

4. The script will scrape up to **10 pages of results** and save them into `indeed.xlsx`.

---

## Example Output 📊

The Excel file will include columns:

| job\_title       | company       | location   | salary      | indeed\_job\_link                                            | employer\_site                                            |
| ---------------- | ------------- | ---------- | ----------- | ------------------------------------------------------------ | --------------------------------------------------------- |
| Python Developer | My Cloud Crew | Remote     | \$60,000/yr | [https://indeed.com/viewjob](https://indeed.com/viewjob)?... | [https://company.com/jobs/](https://company.com/jobs/)... |
| Software Intern  | Apple         | Austin, TX | Not listed  | [https://indeed.com/viewjob](https://indeed.com/viewjob)?... | (blank if none found)                                     |

---

## Configuration 🔧

* **MAX\_PAGES** → Number of pages to scrape (default: `10`).
* **SLEEP\_MIN, SLEEP\_MAX** → Randomized wait between actions.
* **GLOBAL\_TIMEOUT** → Max wait time for page elements.

Example:

```python
MAX_PAGES = 5  # scrape only first 5 pages
```

---

## Notes ⚠️

* The script is **best-effort**: Indeed’s HTML changes often. If the table structure changes, selectors may need updating.
* Running headless mode is supported but may increase the chance of CAPTCHAs.
* If you see:

  ```
  ⚠️ Human verification page detected
  ```

  then Indeed flagged your session. Restart Chrome/driver, increase sleep times, or reduce pages.
* Employer site extraction works for many jobs but not all (depends on availability of "Apply on company site" links).

---

## License 📄

This project is for educational and research purposes only. Scraping websites may violate their Terms of Service — use responsibly.

---

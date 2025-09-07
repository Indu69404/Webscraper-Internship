# Webscraper-Internship
scrape_details.py uses Selenium to open each job URL from the database and extract the full job description. It updates the job listings table by filling the job description field for records where it was previously empty.

**Webscraper-Internship**

This project is part of my internship assignment, where I built a job web scraper using Python, PostgreSQL, and BeautifulSoup/Selenium. The scraper collects job postings, stores them in a database, and extracts detailed job descriptions.

**🚀 Features**

Scrapes job listings from a target site (e.g., Wellfound or Fake Jobs for testing).

Extracts job title, company, location, salary info, job URL.

Saves results into a PostgreSQL database.

Fills in missing job descriptions by scraping individual job detail pages.

Organized into modular scripts for easy testing and extension.

**📂 Project Structure**
Webscraper-Internship/
│
├── db_setup.py          # Creates the PostgreSQL table (job_listings)
├── scrape_list.py       # Scrapes job listing summary data (title, company, location, etc.)
├── scrape_details.py    # Scrapes job descriptions for jobs already in DB
├── requirements.txt     # Python dependencies
├── .env                 # Database credentials (ignored in repo)
└── README.md            # Project documentation

**⚙️ Setup Instructions**
1. Clone the repository
git clone https://github.com/YourUsername/Webscraper-Internship.git
cd Webscraper-Internship

2. Create virtual environment
python -m venv venv
venv\Scripts\activate   # Windows

3. Install dependencies
pip install -r requirements.txt

4. Configure database

**Create a PostgreSQL database and user:**

CREATE ROLE webuser WITH LOGIN PASSWORD 'webpass';
ALTER ROLE webuser CREATEDB;
CREATE DATABASE internship_assessment;
GRANT ALL PRIVILEGES ON DATABASE internship_assessment TO webuser;


**Update .env file:**

DB_HOST=localhost
DB_PORT=5432
DB_NAME=internship_assessment
DB_USER=webuser
DB_PASS=webpass

5. Create tables
python db_setup.py

**🖥️ Usage**
Scrape job listings
python scrape_list.py


**Expected output:**

Fetching page 1...
Found 20 jobs
Inserted: Data Analyst | Example Corp

Scrape job details
python scrape_details.py


**Expected output**:

Updating: Data Analyst | Example Corp
Updated job description

**Verify in PostgreSQL**
\c internship_assessment
SELECT id, job_title, company_name, location, job_url, salary_info, source_site FROM job_listings

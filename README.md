# 🚀 OutreachFlow
### 🔍**Focuses on preparing businesses for outreach**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?logo=pandas)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-Web%20Scraping-orange)
![Requests](https://img.shields.io/badge/Requests-HTTP-red)
![Google%20Colab](https://img.shields.io/badge/Google-Colab-yellow?logo=googlecolab)

---

## 📖 Overview

**LeadForge AI** is an automated **Business Lead Enrichment System** built using Python.

The project starts by collecting business information from **Google Maps** using the **Maps Scraper AI** extension. It then enriches the exported data by visiting each business website and extracting **publicly available** contact information such as:

- 📧 Email Addresses
- 📱 Instagram Profiles
- 👍 Facebook Pages
- 💼 LinkedIn Profiles

This significantly reduces manual research and helps generate qualified business leads for outreach.

---

# ✨ Features

✅ Import Google Maps business data

✅ Read exported CSV files

✅ Automatically visit business websites

✅ Extract public email addresses

✅ Find Instagram profiles

✅ Find Facebook pages

✅ Find LinkedIn profiles

✅ Export enriched lead data

✅ Reduce manual lead generation efforts

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|----------|
| 🐍 Python | Programming Language |
| 🐼 Pandas | Data Processing |
| 🌐 Requests | Website Requests |
| 🍲 BeautifulSoup | HTML Parsing |
| 🔎 Regular Expressions | Email Extraction |
| 📄 OpenPyXL | Excel File Support |
| ☁️ Google Colab | Development Environment |

---

# ⚙️ Workflow

```text
🌍 Google Maps
        │
        ▼
🗺️ Maps Scraper AI
        │
        ▼
📄 Export CSV
        │
        ▼
☁️ Google Colab
        │
        ▼
🐍 Python Lead Enrichment
        │
        ▼
📧 Extract Contacts
        │
        ▼
📊 Enriched CSV
```

---

# 📥 Step 1 – Install Maps Scraper AI

1️⃣ Install the **Maps Scraper AI** browser extension by following the official installation instructions.

2️⃣ Open **Google Maps**.

3️⃣ Log in to the extension if required.

---

# 🔎 Step 2 – Search Businesses

Search for your desired business category.

### Example Searches

```text
cafes in Melbourne Australia

restaurants in Sydney Australia

coffee shops in Brisbane Australia
```

Wait until Google Maps loads the business listings.

---

# 📊 Step 3 – Export Business Data

Click the **Maps Scraper AI** extension.

Choose one of the following options:

✅ Start Scraping

or

✅ Bulk Export

Export the results as a **CSV** file.

Example data includes:

- 🏢 Business Name
- 📍 Address
- 📞 Phone Number
- 🌐 Website
- ⭐ Rating
- 📂 Category
- 🗺️ Google Maps URL

---

# ☁️ Step 4 – Upload CSV into Google Colab

Upload the exported CSV.

```python
from google.colab import files

uploaded = files.upload()
```

---

# 📦 Step 5 – Install Required Libraries

```python
!pip install pandas requests beautifulsoup4 lxml openpyxl
```

---

# 📚 Step 6 – Import Libraries

```python
import pandas as pd
import requests
from bs4 import BeautifulSoup
```

---

# 📂 Step 7 – Load the Dataset

```python
df = pd.read_csv("businesses.csv")
```

---

# 🌐 Step 8 – Website Processing

The application automatically visits every business website.

For each website it:

✅ Downloads HTML

✅ Parses the webpage

✅ Searches for public email addresses

✅ Searches for Instagram

✅ Searches for Facebook

✅ Searches for LinkedIn

---

# 📧 Step 9 – Contact Information Extraction

LeadForge AI extracts publicly available information using:

- 🌐 Requests
- 🍲 BeautifulSoup
- 🔎 Regular Expressions

Extracted Data

- 📧 Email Address
- 📱 Instagram
- 👍 Facebook
- 💼 LinkedIn

---

# 💾 Step 10 – Export Results

The enriched dataset is saved as:

```text
Enriched_Leads.csv
```

Example Output

| Business | Email | Instagram | Facebook | LinkedIn |
|-----------|--------|------------|------------|------------|
| Cafe A | ✅ | ✅ | ✅ | ❌ |
| Cafe B | ✅ | ❌ | ✅ | ✅ |

---

# 📁 Project Structure

```text
LeadForge-AI/

│
├── 📓 Lead_Enricher.ipynb
├── 📄 README.md
├── 📋 requirements.txt
├── 📊 sample_input.csv
├── 📊 sample_output.csv
```

---

# 🚀 Future Improvements

🔹 AI Website Quality Analysis

🔹 Lead Scoring System

🔹 Contact Page Detection

🔹 Streamlit Dashboard

🔹 AI Cold Email Generator

🔹 AI Instagram Message Generator

🔹 Business Opportunity Detection

---

# 💼 Applications

This project can be used for:

🏢 Business Lead Generation

💻 Web Development Prospecting

📈 Sales Outreach

📊 Market Research

📧 CRM Data Enrichment

📱 Digital Marketing

🌍 International Client Discovery

---
# 📸 Project Demo

Map scraper

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/939e96e5-cd93-4e4f-89fe-d630d81fecef" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9c1f57a9-573c-4ff5-bda0-14f601a1f5d6" />


## Processing

<img width="1920" height="1080" alt="{91478914-4CB2-4847-BA52-0F1E82F25DB3}" src="https://github.com/user-attachments/assets/853488e4-f8c9-4ffd-a719-12e414008cd4" />


# ⚠️ Disclaimer

This project processes **publicly available information** from business websites after the user exports business listings from a mapping tool.

Users are responsible for ensuring their use complies with applicable laws, website terms of service, and privacy regulations. The project does not access private, restricted, or authenticated information.

---

# 👨‍💻 Author

**Thanuja Thirumala Setty**

⭐ If you found this project useful, consider giving it a **Star** on GitHub!


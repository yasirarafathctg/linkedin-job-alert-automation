 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B1B3F,55:142D59,100:FF6B00&height=190&section=header&text=LINKEDIN%20JOB%20ALERT%20AUTOMATION&fontSize=30&fontColor=FFFFFF&fontAlignY=42&desc=Automated%20Job%20Discovery%20%7C%20n8n%20%7C%20Apify%20%7C%20Google%20Sheets&descSize=14&descAlignY=65&animation=fadeIn" width="100%" alt="LinkedIn Job Alert Automation Header">

<br>

### Discover. Collect. Organize. Track.

An automated job collection workflow built with **n8n, Apify, and Google Sheets** to simplify the process of finding and organizing recent LinkedIn job opportunities.

<br>

<a href="https://github.com/yasirarafathctg">
<img src="https://img.shields.io/badge/CREATED%20BY-YASIR%20ARAFATH-0B1B3F?style=for-the-badge" alt="Created by Yasir Arafath">
</a>
<a href="https://n8n.io/">
<img src="https://img.shields.io/badge/WORKFLOW-n8n-FF6B00?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
</a>
<a href="https://apify.com/">
<img src="https://img.shields.io/badge/DATA%20SCRAPING-Apify-7B3FE4?style=for-the-badge" alt="Apify">
</a>
<a href="https://www.google.com/sheets/about/">
<img src="https://img.shields.io/badge/DATA%20STORAGE-Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets">
</a>

<br><br>

<a href="https://drive.google.com/file/d/1hL7cgfVb9JBF7KPf0GT2bpXSW0Ax-uE_/view?usp=drive_link">
<img src="https://img.shields.io/badge/▶%20WATCH%20PROJECT%20DEMO-FF6B00?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch Project Demo">
</a>

</div>

---

## 📌 Project Overview

The **LinkedIn Job Alert Automation** is an n8n-based workflow designed to collect recent job listings based on user-provided search criteria.

It connects a Webhook with the Apify LinkedIn Jobs Scraper, checks the scraping process, retrieves the resulting job data, and organizes the information in Google Sheets.

Instead of manually collecting and organizing job listings, users can submit a search request and let the workflow handle the data collection process.

### 🎯 Project Objectives

- Automate LinkedIn job data collection.
- Search using a job title and location.
- Retrieve recently posted job listings.
- Organize job information in Google Sheets.
- Reduce duplicate records using Job URLs.
- Create a reusable job search automation workflow.

---

## ⚙️ Workflow Architecture

<div align="center">

<img src="https://img.shields.io/badge/STEP%2001-Webhook-0B1B3F?style=flat-square" alt="Step 1">
<img src="https://img.shields.io/badge/STEP%2002-Apify%20Actor-FF6B00?style=flat-square" alt="Step 2">
<img src="https://img.shields.io/badge/STEP%2003-Status%20Check-0B1B3F?style=flat-square" alt="Step 3">
<img src="https://img.shields.io/badge/STEP%2004-Job%20Data-FF6B00?style=flat-square" alt="Step 4">
<img src="https://img.shields.io/badge/STEP%2005-Google%20Sheets-0B1B3F?style=flat-square" alt="Step 5">

</div>

### How It Works

| Step | Workflow Node | Description |
|:---:|---|---|
| 01 | Webhook | Receives job search parameters through a POST request. |
| 02 | Start Apify Actor | Starts the LinkedIn Jobs Scraper with the provided search criteria. |
| 03 | Wait Before Status Check | Waits before checking the Apify execution status. |
| 04 | Check Apify Run Status | Retrieves the current status of the Actor run. |
| 05 | Switch | Routes the workflow based on the execution status. |
| 06 | Get LinkedIn Job Data | Retrieves job listings from the Apify dataset. |
| 07 | Prepare Job Fields | Organizes the collected job information into structured fields. |
| 08 | Google Sheets | Appends or updates job records in the spreadsheet. |

**Execution handling:**

- `SUCCEEDED` → Retrieve job data.
- `RUNNING` → Wait and check the status again.
- `FAILED` → Stop execution and return an error.

---

## 🔄 Workflow Diagram

```text
             ┌───────────────────┐
             │      Webhook      │
             │   POST Request    │
             └─────────┬─────────┘
                       │
                       ▼
             ┌───────────────────┐
             │ Start Apify Actor │
             └─────────┬─────────┘
                       │
                       ▼
             ┌───────────────────┐
             │    Wait 10 Sec    │
             └─────────┬─────────┘
                       │
                       ▼
             ┌───────────────────┐
             │ Check Run Status  │◄────────────┐
             └─────────┬─────────┘             │
                       │                       │
                       ▼                       │
                ┌─────────────┐                │
                │   Switch    │                │
                └──────┬──────┘                │
                       │                       │
          ┌────────────┼────────────┐          │
          │            │            │          │
          ▼            ▼            ▼          │
      SUCCEEDED     RUNNING       FAILED       │
          │            │            │          │
          ▼            ▼            ▼          │
    Get Job Data   Wait 10 Sec   Stop/Error    │
          │            │                       │
          ▼            └───────────────────────┘
    Prepare Fields
          │
          ▼
    Google Sheets
```

---

## 🧰 Technologies & Tools

<div align="center">

<a href="https://n8n.io/"><img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n"></a>
<a href="https://apify.com/"><img src="https://img.shields.io/badge/Apify-7B3FE4?style=for-the-badge" alt="Apify"></a>
<a href="https://www.google.com/sheets/about/"><img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"></a>
<a href="https://www.linkedin.com/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://www.json.org/"><img src="https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white" alt="JSON"></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/HTTP"><img src="https://img.shields.io/badge/REST%20API-0F766E?style=for-the-badge" alt="REST API"></a>

</div>

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| Apify | LinkedIn job data collection |
| LinkedIn Jobs Scraper | Job listing extraction |
| Google Sheets | Job data storage and organization |
| Webhook | Search request input |
| HTTP Request | Apify API communication |
| JSON | Structured data exchange |

---

## 📥 Input Parameters

The workflow starts with an HTTP POST request to the n8n Webhook.

### Example JSON Request

```json
{
  "jobTitle": "Python Developer",
  "location": "Remote",
  "limit": 20
}
```

### Parameter Details

| Parameter | Type | Description | Example |
|---|---|---|---|
| `jobTitle` | String | Target job title or keyword | Python Developer |
| `location` | String | Preferred job location | Remote |
| `limit` | Number | Maximum number of requested results | 20 |

**Webhook Path:**

```text
POST /webhook/linkedin-job-alert
```

The workflow passes these parameters to the Apify Actor.

The scraper configuration also requests jobs posted within the previous 24 hours.

---

## 📊 Google Sheets Output

Collected job information is organized into a Google Sheets spreadsheet.

### Output Fields

| Field | Description |
|---|---|
| Job Title | Position or job title |
| Company Name | Hiring company |
| Location | Job location |
| Posted Time | Job posting time |
| Job URL | Direct job listing URL |
| Company URL | Company profile URL, when available |

### Data Management

The workflow uses **Append or Update Row** in Google Sheets.

The `Job URL` field is configured as the matching column to help identify existing records and update them instead of simply creating duplicate entries.

---

## 📸 Project Resources

<div align="center">

### Explore the Project Materials

Access the workflow, documentation, screenshots, and demonstration video using the resource links below.

<br>

<a href="https://drive.google.com/file/d/1eJtbnP8pKTmYqYTy_vlfIyVd28PjIYnh/view?usp=drive_link">
<img src="https://img.shields.io/badge/01%20%E2%80%A2%20WORKFLOW%20SCREENSHOT-0B1B3F?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Workflow Screenshot">
</a>

<br>

<a href="https://drive.google.com/file/d/1vUxf2YGuSmZZ0tPl8G2b_g1IxiMNBUEu/view?usp=drive_link">
<img src="https://img.shields.io/badge/02%20%E2%80%A2%20DOWNLOAD%20WORKFLOW%20JSON-FF6B00?style=for-the-badge&logo=json&logoColor=white" alt="Workflow JSON">
</a>

<br>

<a href="https://docs.google.com/document/d/1EarHlJk_cAYusm27sHt-Kj5FFEsnhe63/edit?usp=drive_link">
<img src="https://img.shields.io/badge/03%20%E2%80%A2%20PROJECT%20REPORT-0B1B3F?style=for-the-badge&logo=googledocs&logoColor=white" alt="Project Report">
</a>

<br>

<a href="https://drive.google.com/file/d/1Z08PsI1lXGExqn0OzoTEH-vEzAv0jyJv/view?usp=drive_link">
<img src="https://img.shields.io/badge/04%20%E2%80%A2%20GOOGLE%20SHEETS%20SCREENSHOT-188038?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets Screenshot">
</a>

<br>

<a href="https://drive.google.com/file/d/1hL7cgfVb9JBF7KPf0GT2bpXSW0Ax-uE_/view?usp=drive_link">
<img src="https://img.shields.io/badge/05%20%E2%80%A2%20WATCH%20DEMO%20VIDEO-FF6B00?style=for-the-badge&logo=youtube&logoColor=white" alt="Demo Video">
</a>

</div>

---

## 🚀 Setup & Installation

Follow these steps to import and configure the workflow in your n8n environment.

### 1. Download the Workflow

Download the workflow JSON file from the Project Resources section.

### 2. Import into n8n

1. Open your n8n instance.
2. Navigate to the workflow editor.
3. Select the Import from File option.
4. Choose the downloaded JSON file.
5. Review the imported workflow nodes.

### 3. Configure Apify Credentials

1. Create or access your Apify account.
2. Obtain an Apify API token.
3. Configure an HTTP Header Auth credential in n8n.
4. Use the credential for the Apify HTTP Request nodes.

### 4. Configure Google Sheets

1. Create a Google Spreadsheet.
2. Add the required output columns.
3. Connect your Google account through n8n OAuth2.
4. Select the correct spreadsheet and worksheet.
5. Verify the column mapping.

### 5. Configure Webhook

1. Open the Webhook node.
2. Check the HTTP method and path.
3. Save the workflow.
4. Use the appropriate Test or Production Webhook URL.

### 6. Test the Workflow

Send a POST request with the required JSON parameters and verify that the workflow retrieves job listings and writes the records to Google Sheets.

---

## 🔐 Security & Configuration

Before using this workflow, review the following:

- Keep Apify API tokens private.
- Use n8n credentials instead of hardcoding API keys.
- Configure your own Google Sheets OAuth2 connection.
- Replace any personal spreadsheet references with your own.
- Do not publish private credentials or account information in the repository.
- Check third-party scraper terms and applicable website policies before use.

**Important:** Imported n8n workflows do not automatically transfer your saved credentials. You must configure your own credentials after importing the JSON file.

---

## 🧪 Testing & Results

The workflow was tested with a sample job search request:

| Test Parameter | Value |
|---|---|
| Job Title | Python Developer |
| Location | Remote |
| Requested Limit | 20 |
| Result | 20 job listings received in Google Sheets |

The successful test demonstrated that the workflow could:

- Accept search parameters through a Webhook.
- Start and monitor an Apify Actor.
- Retrieve job listing data.
- Prepare structured job fields.
- Store the results in Google Sheets.

---

## 🔮 Future Improvements

Potential improvements for future versions include:

- More precise remote-only job filtering.
- Additional job location and experience filters.
- Automated scheduled job searches.
- Email or WhatsApp job notifications.
- Advanced duplicate detection.
- Job category and company-based filtering.
- AI-powered job matching and relevance scoring.

---

## 👨‍💻 About the Creator

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B1B3F,100:FF6B00&height=3&section=header" width="100%" alt="Section Divider">

### Yasir Arafath

**AI Automation Specialist | Agentic AI Engineer**

Building intelligent automation and practical business solutions using AI agents, workflow automation, APIs, and modern integration tools.

<br>

<a href="https://yasirarafath.com">
<img src="https://img.shields.io/badge/PORTFOLIO-Visit%20Website-0B1B3F?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio">
</a>
<a href="mailto:hello@yasirarafath.com">
<img src="https://img.shields.io/badge/EMAIL-Contact%20Me-FF6B00?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
</a>

<br><br>

<a href="https://www.linkedin.com/in/yasirarafathctg/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
</a>
<a href="https://github.com/yasirarafathctg">
<img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>
<a href="https://www.facebook.com/yasirarafathctgbd">
<img src="https://img.shields.io/badge/Facebook-Follow-1877F2?style=for-the-badge&logo=facebook&logoColor=white" alt="Facebook">
</a>
<a href="https://wa.me/8801344551939">
<img src="https://img.shields.io/badge/WhatsApp-Message-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
</a>

<br><br>

<a href="https://www.credly.com/users/yasirarafathctg">
<img src="https://img.shields.io/badge/Credly-View%20Credentials-FF6B00?style=for-the-badge&logo=credly&logoColor=white" alt="Credly">
</a>

<br>

**Website:** https://yasirarafath.com

**Email:** hello@yasirarafath.com

**WhatsApp:** +880 1344-551939

**WeChat:** yasirarafathctg

</div>

---

<div align="center">

### LEARN • BUILD • AUTOMATE • INNOVATE

**Thanks for exploring this project!**

If you find this project useful, consider giving the repository a ⭐.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B1B3F,55:142D59,100:FF6B00&height=100&section=footer" width="100%" alt="Footer Banner">

<sub>Building Intelligent Systems. Creating Real-World Impact.</sub>

</div>

# AI CV Screening Agent | n8n + OpenAI 🤖

An intelligent HR automation workflow that screens CVs, matches candidates to job positions, and provides AI-powered scoring with detailed reasoning.

![Workflow Overview](assets/workflow.png)

---

## 🎯 Overview

This AI-Agent workflow automates CV screening for HR teams. It receives job applications via email, extracts candidate information, matches them to open positions, and scores them automatically - saving hours of manual work.

**Perfect for:**
- HR teams managing multiple job openings
- Recruitment agencies
- Startups automating their hiring process
- Anyone processing large volumes of CVs

---

## ✨ Features

- **🔄 Automated Email Monitoring** - Checks Gmail every minute for new applications
- **📂 Multi-Job Support** - Handles multiple positions simultaneously
- **🤖 AI-Powered Analysis** - Uses OpenAI GPT-4o-mini for CV evaluation
- **📊 Experience Validation** - Checks if candidates meet minimum experience requirements
- **🎯 Overall Scoring** - Rates candidates 0-10 based on job fit
- **📑 Skill Extraction** - Automatically pulls key skills from CVs
- **☁️ Cloud Storage** - Uploads CVs to Google Drive with shareable links
- **📈 Organized Data** - Saves everything to Google Sheets
- **⚡ Real-Time Processing** - Works 24/7 automatically

---

## 🔄 How It Works

### Workflow Steps

1. **Email Reception** → Monitors Gmail for job applications
2. **Classification** → AI checks if email is a job application
3. **Job Matching** → Extracts job title from email subject/body
4. **Database Lookup** → Finds matching job in your database
5. **CV Upload** → Saves PDF to Google Drive (public link)
6. **Text Extraction** → Pulls text content from PDF
7. **AI Analysis** → Evaluates candidate experience and skills
8. **Results** → Saves candidate data to Google Sheets

### Scoring System

The AI evaluates candidates and provides:

- **Overall Score (0-10)** - Single score based on job fit
- **Experience Check** - Yes/No if they meet minimum years required
- **Key Skills** - List of relevant skills extracted from CV
- **Reasoning** - Detailed explanation of the score

**Scoring Guidelines:**
- 0-3: Below requirements
- 4-6: Partially meets requirements
- 7-8: Meets requirements
- 9-10: Exceeds requirements

---

## 📦 Prerequisites

Before setup, you need:

- **n8n** (Cloud or self-hosted)
- **Gmail account**
- **OpenAI API key** (GPT-4o-mini)
- **Google Cloud Project** with APIs enabled:
  - Gmail API
  - Google Drive API
  - Google Sheets API

---

## 🚀 Setup Guide

### Step 1: Create Google Sheets

Create a new Google Spreadsheet with **2 sheets**:

#### Sheet 1: Job Database
| Job Title | Experience Required |
|-----------|-------------------|
| BDR | 1 |
| AI Engineer | 2 |
| Designer | 0 |

**Columns:**
- `Job Title` (text) - Position name
- `Experience Required` (number) - Minimum years (use 0 for fresh/entry-level)

#### Sheet 2: Output (Results)
Column headers (auto-created on first run):
```
First Name | Last Name | Email | Phone | Applied Position | 
Required Experience | Candidate Experience | Experience Match | 
Key Skills | Overall Score | CV Link | Reasoning
```

### Step 2: Create Google Drive Folder

### Step 3: Get OpenAI API Key

### Step 4: Import to n8n

### Step 5: Configure Credentials

### Step 6: Update Node Settings

---

## ⚙️ Configuration

### Job Database Setup

Add jobs to Sheet 1:

```
| Job Title      | Experience Required |
|----------------|-------------------|
| Developer      | 3                 |
| Marketing Lead | 2                 |
| Intern         | 0                 |
```

**Important:**
- Use plain numbers (not "3+" or "3 years")
- Use `0` for fresh/entry-level positions
- Job titles should match email subjects for best results

### Email Subject Format

Candidates should send emails with clear subjects:

✅ **Good Examples:**
- "Application for Developer Position"
- "Applying for Marketing Lead"
- "Developer Position - John Doe"

❌ **Avoid:**
- Generic subjects like "Job Application"
- Missing job title

---

## 📖 Usage

### Testing the Workflow

1. **Add a test job** to Job Database (Sheet1)
2. Click **"Execute Workflow"** in n8n
3. Send test email to your Gmail:
   - Subject: "Application for [Job Title]"
   - Attach: PDF CV
4. Wait 1-2 minutes
5. Check Sheet2 for results

### Production Mode

1. **Activate** the workflow (toggle switch in n8n)
2. Workflow runs automatically every minute
3. All applications are processed 24/7
4. Review candidates in Sheet2

![Output Example](assets/output.png)

---

## 📊 Output Structure

### Google Sheets Columns

| Column | Description |
|--------|-------------|
| **First Name** | Extracted from CV |
| **Last Name** | Extracted from CV |
| **Email** | Contact email |
| **Phone** | Contact number |
| **Applied Position** | Job they applied for |
| **Required Experience** | Years needed for job |
| **Candidate Experience** | Years they have |
| **Experience Match** | Yes ✓ or No ✗ |
| **Key Skills** | Skills extracted from CV |
| **Overall Score** | AI rating (0-10) |
| **CV Link** | Google Drive link |
| **Reasoning** | Why they got this score |

---

## 🛠️ Technical Stack

| Component | Technology |
|-----------|-----------|
| **Workflow Engine** | n8n |
| **AI Model** | OpenAI GPT-4o-mini |
| **Email** | Gmail API |
| **Storage** | Google Drive |
| **Database** | Google Sheets |
| **Code** | JavaScript |

### Workflow Nodes

- **Gmail Trigger** - Monitors email every minute
- **Text Classifier** - AI filters job applications
- **Extract Job Title** (Code) - Finds position from email
- **Lookup Job Database** (Google Sheets) - Gets job requirements
- **Match Job Position** (Code) - Matches candidate to job
- **Check Attachment** (Switch) - Verifies CV exists
- **Google Drive** - Uploads CV file
- **Make CV Public** - Creates shareable link
- **Extract from PDF** - Gets text from CV
- **Merge CV Data** - Combines all information
- **AI Agent** - Evaluates candidate
- **Save to Results Sheet** (Google Sheets) - Stores results

---

## ⚠️ Future Improvements

### Known Limitations

- Only processes PDF files
- One CV per email
- Workflow stops if no CV attached (MVP feature)

### Planned Features (v2.0)

- [ ] DOCX and TXT support
- [ ] Multiple attachments
- [ ] Error handling with notifications
- [ ] Auto-reply to candidates

---

## 🎁 Get the Template

This workflow is available as a custom implementation. 

**Interested in using this for your organization?**

I offer:
- ✅ Complete workflow setup
- ✅ Custom modifications for your needs
- ✅ Training & documentation
- ✅ Ongoing support

### Contact for Template Access

📧 **Email:** [adeelmemon096@yahoo.com](mailto:adeelmemon096@yahoo.com)  
💼 **LinkedIn:** [linkedin.com/in/adeeliqbalmemon](https://linkedin.com/in/adeeliqbalmemon)  
📱 **WhatsApp:** [+92 314 7116890](https://wa.me/923147116890)

*Note: This is a professional implementation. While the README provides detailed setup instructions, the actual n8n workflow JSON is available through direct contact for quality control and support purposes.*

---

## 📄 License

This project is created for educational and commercial purposes. 

**Usage Terms:**
- Template available for purchase/licensing
- Contact for implementation support
- Modifications and white-labeling available
- Enterprise licensing options available

---

## 🙏 Acknowledgments

Built with:
- [n8n](https://n8n.io/) - Workflow automation platform
- [OpenAI](https://openai.com/) - AI/ML models
- [Google Workspace](https://workspace.google.com/) - Cloud storage & productivity

---

## 📸 Screenshots

### Complete Workflow
![n8n Workflow](assets/workflow.png)

### Job Database Configuration
![Job Database](assets/job-database.png)

### Final Output Report
![Output Results](assets/output.png)

---

<div align="center">

**⭐ Star this repo if you find it useful!**

Made with ❤️ by [Adeel Iqbal Memon](https://linkedin.com/in/adeeliqbalmemon)

</div>

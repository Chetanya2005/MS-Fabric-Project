**# 🛡️ BI Guardian – AI-Powered Power BI Data Quality & Report Analyzer**

**BI Guardian** is an AI-assisted analytics and data quality solution designed to help users analyze, monitor, and understand their business intelligence reports more effectively.

The project aims to simplify report analysis by allowing users to upload data files, inspect analytical information, identify potential data-quality issues, and generate meaningful insights with AI-assisted explanations.

It provides a centralized interface for working with different data formats and understanding business reporting information.

---

## 🎯 Problem Statement

Business Intelligence teams frequently work with multiple reports and datasets. Identifying data-quality issues, understanding unexpected KPI changes, and analyzing report information can require significant manual effort.

Some common challenges include:

- Difficulty identifying data inconsistencies.
- Time-consuming manual report analysis.
- Limited understanding of unusual KPI variations.
- Difficulty interpreting large datasets.
- Lack of meaningful explanations behind analytical findings.

**BI Guardian aims to address these challenges** through data analysis, quality checks, and AI-assisted explanations.

---

## 💡 Key Features

### 1. Multiple File Import
- Upload CSV files.
- Import Excel files.
- Import JSON files.
- Support for Power BI `.pbix` and `.pbip` file formats.

### 2. Data Quality Analysis
- Analyze uploaded datasets.
- Identify potential data-quality problems.
- Help users understand inconsistencies in their data.

### 3. AI-Powered Explanations
- Generate understandable explanations for analytical findings.
- Help users interpret potential data-quality issues.
- Make report analysis easier for business users.

### 4. Interactive Dashboard
- Simple and user-friendly interface.
- Centralized data analysis experience.
- Clear data and refresh functionality.
- Dark mode support.

### 5. Export & Reporting
- Export analytical results to CSV.
- Print reports.
- Generate PDF reports.

---

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| FastAPI | Backend API development |
| HTML, CSS, JavaScript | Frontend interface |
| Pandas | Data processing and analysis |
| Gemini API | AI-assisted explanations |
| Uvicorn | Application server |
| Git & GitHub | Version control and project hosting |

---

## 🏗️ Project Architecture

The application follows a backend-driven architecture.

```text
              BI GUARDIAN
                   |
          File Upload Interface
                   |
          FastAPI Backend
                   |
          Data Ingestion Layer
                   |
          Data Processing
                   |
          Quality Analysis
                   |
          AI Explanation Layer
                   |
          Dashboard & Insights
                   |
          Export CSV / PDF
```

---

## 📂 Project Structure

```text
BI-Guardian/
│
├── app/
│   ├── detectors/
│   ├── services/
│   ├── static/
│   ├── ingest.py
│   ├── main.py
│   └── models.py
│
├── data/
│   ├── import/
│   └── sample/
│
├── logs/
│
├── tests/
│
├── .env.example
├── .gitignore
├── README.md
├── requirements.txt
├── run_demo.py
├── run.bat
└── test_gemini.py
```

---

## 🚀 Installation & Setup

### Prerequisites

- Python 3.10+
- Visual Studio Code
- Git
- Gemini API key (if using AI-powered functionality)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Chetanya2005/BI-Guardian.git
```

### Step 2: Navigate to Project Directory

```bash
cd BI-Guardian
```

### Step 3: Create Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate Virtual Environment

**Windows:**

```powershell
.venv\Scripts\activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure Environment Variables

Create a `.env` file using `.env.example` and configure your API credentials.

Never upload your actual API keys to GitHub.

### Step 7: Run the Application

```bash
python -m uvicorn app.main:app --reload
```

### Step 8: Open the Dashboard

Visit:

```text
http://127.0.0.1:8000/dashboard
```

---

## 📊 How It Works

1. Open the BI Guardian dashboard.
2. Upload a supported data file.
3. The application processes the uploaded information.
4. Data-quality checks analyze the available information.
5. AI-assisted explanations help interpret analytical findings.
6. Review the results and export reports when needed.

---

## 🔮 Future Enhancements

- Direct Power BI Service workspace integration.
- Automated dataset refresh monitoring.
- Power BI report health monitoring.
- KPI consistency and anomaly detection.
- Advanced AI-powered root cause analysis.
- Automated data-quality notifications.
- Integration with Microsoft Fabric.
- Role-based access and monitoring.

---

## 🎯 Project Objective

The objective of BI Guardian is to make Business Intelligence reporting more reliable, understandable, and efficient by combining data-quality analysis, monitoring capabilities, and AI-assisted insights.

**Making BI reports smarter, more reliable, and easier to understand.**

---

## 👨‍💻 Author

**Chetanya Upadhyaya**

Data Analyst | Business Intelligence | Microsoft Fabric | Power BI | Python | AI

GitHub: https://github.com/Chetanya2005

---

⭐ If you find this project interesting, consider giving the repository a star!

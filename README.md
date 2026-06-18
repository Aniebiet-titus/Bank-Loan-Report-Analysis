# Bank Loan Report Analysis Dashboard 📊

An end-to-end Power BI data analytics project designed to monitor lending health, assess credit risk distribution, evaluate Month-over-Month (MoM) growth, and optimize future underwriting policies for a financial institution.

## 🔗 Project Deliverables
* **Power BI Dashboard:** `Bank_Loan_Report.pbix` (Available in repository)
* **Dataset:** Bank loan tracking data (Cleaned and processed via Power Query)

---

## 🚀 Key Performance Indicators (KPIs)

* **Total Loan Applications:** **38.6K** overall, with a Month-to-Date (MTD) influx of **4.3K** applications (up **6.9%** MoM).
* **Total Funded Amount:** **$435.8M** disbursed globally, showing a steady growth of **13.0%** MoM.
* **Total Amount Received:** **$473.1M** successfully collected, indicating a healthy cash recovery stream (up **15.8%** MoM).
* **Portfolio Health:** An average interest rate of **12.0%** balanced against an average Debt-to-Income (DTI) ratio of **13.3%**.

---

## 🧠 Business Insights & Dashboard Structure

The report is divided into three functional views to guide users from high-level summaries down to granular transactional rows:

### 1. Summary View (Credit Risk & Portfolio Quality)
* **Good Loans (Fully Paid & Current):** Comprises **86.2%** of the portfolio (**33.2K** applications), accounting for **$370.2M** in funded capital.
* **Bad Loans (Charged Off):** Accounts for **13.8%** (**5.3K** applications), representing **$65.5M** in high-risk allocations.
* **Recovery Focus:** Only **$37.3M** has been recovered from the **$65.5M** funded to bad loans, identifying a key area for tightening credit rules.

### 2. Overview View (Trends & Borrower Demographics)
* **Seasonality:** Loan applications show an upward trajectory throughout the year, peaking sharply in **December (4.3K)** from a base of **2.3K in January**.
* **Loan Purpose:** **Debt Consolidation** is the dominant driver of loan applications (surpassing **$0.5Bn** in total volume).
* **Borrower Profile:** Applicants with **10+ years of employment history** represent the safest, highest-volume borrower segment.
* **Term Distribution:** Short-term loans (**36 months**) command **$294.7M** of the portfolio, compared to long-term (**60 months**) loans at **$162.7M**.

### 3. Details View (Granular Transactional Grid)
* Offers a fully sortable, row-level transactional view of every single loan ID, purpose, grade, and individual repayment tracking metrics for internal audit purposes.

---

## 🔧 Technical Toolkit & Skills Demonstrated

* **Data Modeling & Power Query:** Cleaned, transformed, and structured the transactional lending data for optimal visual performance.
* **Advanced DAX & Time Intelligence:** Developed dynamic measures to calculate MTD and MoM performance on shifting date scales.
* **UI/UX Design:** Designed a cohesive, dark-themed dashboard with a custom left-hand navigation pane tracking seamlessly across three major tabs.

# Unified ITR Master Processor (CG, FA, A2 & Dividend)

This tool automates the processing of foreign asset data, capital gains, cash components, and dividend INR conversions for Indian Income Tax Returns (ITR). 

The workflow has been unified into a single Graphical User Interface (GUI). You can run this tool natively as a standalone executable application (no Python required) or via the source Python script. All templates are seamlessly injected and generated automatically by the tool.

---

## General Prerequisites
Before running the application, ensure your reference exchange rates are up to date. Both rate files are already maintained in this repository so you can select them directly from their folders:
* **INTC Rates:** `INTC_RATES/FA_INTC_RATE.csv` (updated using Google Finance: `=GOOGLEFINANCE("INTC", "all", "01-01-2019", TODAY(), "DAILY")`). Ensure data is filled up to at least March 31st of the target period, covering the duration since your join date.
* **SBI TT Buy Rates:** `csv_files/SBI_REFERENCE_RATES_USD.csv` — ensure it is updated with the latest daily/monthly rates for your target period.

---

## Step 1: Downloading E-Trade Reports
To satisfy both Capital Gains (Financial Year) and Schedule FA (Calendar Year) requirements, the tool filters transactions based on the **Target Year** you enter in the GUI.

⚠️ **CRITICAL WARNING:** To prevent duplicate asset entries, you **MUST** download both your P&L Report and your Holdings Report on the **EXACT SAME DAY**. Do not download historical snapshots.

### 1. P&L / Gain & Loss Report
This file is used to calculate your sold assets and capital gains, and to reconstruct missing year-end assets.
1. Log in to E-Trade and navigate to **Stock Plan** -> **My Account** -> **Gains & Losses**.
2. Select **Custom Date** for the date range.
3. **Date Range:** You can download **all-time** history (from your start/join date up to today's date) — just make sure the range includes the full Target Year you want to calculate (January 1st, `<Target Year>` through March 31st, `<Target Year + 1>`, which covers both Calendar Year for FA and Financial Year for CG).
4. Click **Download** and select the **Expanded Excel** format. Save this file.

### 2. Current Holdings Report
This file is used to declare your active, unsold assets. The script will automatically calculate their value as of December 31st.
1. Navigate to **Portfolios** or **Holdings**.
2. Ensure the view is set to your current active holdings.
3. Click **Download / Export to Excel** and save this file. 

---

## Step 2: Cash Component Preparation (Manual Pre-requisite for A2)
> **Note:** Only complete this step if you intend to generate the optional **Schedule FA - A2** report.

1. **Download Statements:** Download your monthly account statements from **January to December** (Calendar Year).
2. **Template Setup:** Open the provided sample file `SAMPLE_ITR_TY-26-27_CashEtrade.csv` in this same folder and use it to create your own working file.
3. **Extract Data:** Open each monthly statement, navigate to the **"CASH FLOW ACTIVITY BY DATE"** section, and look for the **"Credits/(Debits)"** amounts.
4. **Determine the Date:** Check both the *Activity Date* and the *Settlement Date*. 
   * **Rule:** If a Settlement Date is present, use it. Otherwise, use the Activity Date.
5. **Compile & Save:** Fill this data accurately into your working file. **You must save this file as a CSV (`.csv`).** Do not save it as an Excel spreadsheet, as regional Excel settings can silently corrupt the US date formatting (`MM/DD/YYYY`) and ruin the timeline.

---

## Step 2b: Dividend Preparation (Optional for Dividend Report)
> **Note:** Only complete this step if you intend to generate the optional **Dividend** INR conversion report.

1. **Template Setup:** Use `Dividend_TY-2021-22.csv` in this folder as a sample format (`Date(mm/dd/yyyy),Dividend,Tax`).
2. **Format Rules:**
   * Column 1 must be the dividend date in `MM/DD/YYYY` format.
   * Column 2 is the total Dividend in USD; Column 3 is the Tax deducted in USD.
   * Save as a `.csv` file. Any existing `Total` row at the bottom is ignored and recomputed automatically.
   * **Note:** Unlike FA/CG, the Dividend processor does not filter rows by Target Year — every valid date row in the CSV is processed using the SBI TT Buy rate on or before that date (and `Target Year` is only used for naming the output file).

---

## Step 3: Automated Processing via GUI

> **📅 Note the Timeline Differences Programmed into the Tool:** 
> *   **Capital Gains:** Calculated strictly on the Financial Year (April 1 to March 31).
> *   **Foreign Assets (FA - A3 & A2):** Calculated strictly on the Calendar Year (January 1 to December 31).

### Setup & Building the Standalone App (macOS / Windows)

If you received the source bundle (`process_ITR_GUI.py`, `requirements_ITR.txt`, `README_ITR_FILING.md`, `SAMPLE_ITR_TY-26-27_CashEtrade.csv`, `SBI_REFERENCE_RATES_USD.csv`, `FA_INTC_RATE.csv`), follow these steps to build the standalone app:

1. **Install Python (3.11 or newer):**
   * **Windows:** Download from [python.org/downloads](https://www.python.org/downloads/) — during installation, **check "Add python.exe to PATH"**.
   * **macOS:** Download from [python.org/downloads](https://www.python.org/downloads/) or run `brew install python@3.11`.

2. **Open Terminal (macOS) or Command Prompt (Windows)** inside the folder containing `process_ITR_GUI.py`.

3. **Create and activate a virtual environment (`.venv`):**
   * **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```
   * **Windows (Command Prompt — recommended):**
     ```cmd
     python -m venv .venv
     .venv\Scripts\activate.bat
     ```
   * **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
     *(If PowerShell blocks the script, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once and retry, or use Command Prompt above.)*

4. **Install all dependencies (including `pyinstaller`) via `pip`:**
   `pyinstaller` is already listed in `requirements_ITR.txt`, so one command installs everything:
   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements_ITR.txt
   ```

5. **Build the standalone executable / app with PyInstaller:**
   ```bash
   pyinstaller --onefile --windowed process_ITR_GUI.py
   ```
   * **Where to find the built app:**
     * **macOS:** `dist/process_ITR_GUI.app` (double-click in Finder or run `open dist/process_ITR_GUI.app`)
     * **Windows:** `dist\process_ITR_GUI.exe` (double-click to run — no Python needed after building)

### Running the Application
* Double-click `process_ITR_GUI.app` (macOS) or `process_ITR_GUI.exe` (Windows) inside the `dist/` folder. (No Python or libraries required).

### Using the Interface
1. **Target Year:**
   * Enter the exact reporting period in `YYYY-YYYY` format (e.g., `2026-2027`). The tool will automatically use this to set date boundaries and format the headers in your generated reports.
2. **Group 1 (Mandatory Base Files):** 
   * Click **Browse** to select your E-Trade **P&L Excel file**.
   * Click **Browse** to select your **Holdings Excel file** (downloaded on the same day as your P&L).
3. **Group 2 (Mandatory Rate Files):** 
   * Click **Browse** to select your **INTC Rates CSV** (`INTC_RATES/FA_INTC_RATE.csv`).
   * Click **Browse** to select your **SBI Rates CSV** (`csv_files/SBI_REFERENCE_RATES_USD.csv`).
4. **Group 3 (Optional A2 Report):** 
   * If you need the A2 Cash report, check the box.
   * Upload the manual **Cash CSV file** you created in Step 2.
5. **Group 4 (Output Destination):** 
   * Select a specific folder to save the generated files. If left blank, the tool saves them in the same directory as the application.
6. **Group 5 (Optional Dividend Report):**
   * If you need the Dividend INR report, check **Generate Optional Dividend Report**.
   * Click **Browse** to select your **Dividend CSV file** prepared in Step 2b.
7. Click **Run Processor**.

### Outputs Generated
Upon success, the tool will output the following finalized files directly to your chosen folder:
1. `CG_ITR_TY_YY_YY+1.csv` (Your completed Capital Gains statement)
2. `FA_ITR_TY_YY_YY+1.csv` (Your completed Schedule FA A3 statement)
3. `A2_ITR_TY_YY_YY+1.csv` *(If the optional A2 box was checked)*
4. `DIV_ITR_TY_YY_YY+1.csv` *(If the optional Dividend box was checked — includes `Date(dd/mm/yyyy)`, `SBI_TT_BUY_RATE_DATE`, `SBI_TT_BUY_RATE`, `DIVIDEND_INR`, `TAX_INR`, and a `Total` row)*

Use these exact figures to file your respective Capital Gains and Foreign Asset sections in your ITR.
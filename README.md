# Temporary Asset Management Tool

> QR-code-based IT asset assignment system — scan, fill, track. Automated overdue alerts keep IT team in the loop without any manual follow-up.

---

## Problem

Temporary IT assets (laptops, peripherals, dongles, etc.) were tracked manually — spreadsheets updated by hand, no visibility on return deadlines, and overdue assets only caught when someone needed them.

---

## Solution

A lightweight tool that attaches a QR code to each asset. Users scan the code, fill an HTML form, and the assignment is logged automatically into Excel. A Python scheduler monitors return deadlines and fires email alerts when assets go overdue — user gets the mail, IT team stays CC'd.

---

## Workflow

```
IT Team                        User                        System (Python)
   |                              |                               |
   |-- Generate QR Code -------→  |                               |
   |   (linked to HTML form)      |                               |
   |                              |-- Scan QR                     |
   |                              |-- HTML Form opens in browser  |
   |                              |-- Fill: Name, Dept,           |
   |                              |   Return Date & Time          |
   |                              |-- Submit -----------------→   |
   |                              |                               |-- Write row to Excel
   |                              |                               |-- Start monitoring deadline
   |                              |                               |
   |                              |     [Deadline crossed]        |
   |←----------- CC -------------|←---------- Email Alert -------| (if not returned)
```

---

## Features

| Feature | Detail |
|---------|--------|
| QR Code per Asset | Each asset gets a unique QR — links directly to its HTML form |
| HTML Assignment Form | Standalone form embedded in QR; user fills name, dept, return date & time |
| Excel Logging | Every submission auto-appended as a new row in the tracker Excel file |
| Overdue Detection | Python scheduler checks deadlines periodically |
| Email Alert | Auto-email to user; IT team on CC when return deadline is missed |
| Asset Status | Tracked as Available / Assigned / Overdue inside Excel |

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| QR Code Generation | Python — `qrcode` library |
| Assignment Form | HTML + JavaScript (embedded in QR link) |
| Data Storage | Excel — `openpyxl` (Python writes rows on form submit) |
| Backend / Form Handler | Python (handles POST from HTML form) |
| Email Alerts | Python — `smtplib` |
| Scheduler (Overdue Check) | Python — `APScheduler` or `schedule` |

---

## Project Structure

```
temp-asset-tool/
├── qr_generator.py          # Generates QR code per asset (links to form)
├── form_handler.py          # Receives form submission, writes to Excel
├── scheduler.py             # Checks overdue assets, triggers email
├── mailer.py                # Sends alert email (user + IT CC)
├── templates/
│   └── asset_form.html      # Assignment form (opens on QR scan)
├── assets/
│   └── qr_codes/            # Generated QR images (one per asset)
├── data/
│   └── asset_tracker.xlsx   # Master Excel log of all assignments
├── config.py                # Email config, IT team address, file paths
├── requirements.txt
└── README.md
```

---

## How It Works

### Step 1 — Generate QR Code (IT Team)

```bash
python qr_generator.py --asset-id "ASSET-007" --asset-name "Dell Laptop"
# Creates: assets/qr_codes/ASSET-007.png
# QR encodes URL/path to asset_form.html?asset=ASSET-007
```

Print and stick the QR on the physical asset.

---

### Step 2 — User Scans & Fills Form

User scans QR → `asset_form.html` opens in browser, pre-filled with asset ID.

User fills:
- Full Name
- Employee ID
- Department
- Expected Return Date & Time

On submit → `form_handler.py` appends a row to `asset_tracker.xlsx`:

| Asset ID | Asset Name | User Name | Emp ID | Department | Assigned On | Return By | Status |
|----------|------------|-----------|--------|------------|-------------|-----------|--------|
| ASSET-007 | Dell Laptop | Raj Sharma | E1042 | IT Ops | 15-Jan-2025 10:00 | 17-Jan-2025 18:00 | Assigned |

---

### Step 3 — Overdue Alert

Scheduler runs every hour. If `Return By` has passed and `Status ≠ Returned`:

```
To:  raj.sharma@company.com
CC:  it-team@company.com
Subject: [Overdue] Temp Asset Not Returned — Dell Laptop (ASSET-007)

Hi Raj,

The following IT asset assigned to you is overdue:

  Asset     : Dell Laptop (ASSET-007)
  Assigned  : 15 Jan 2025, 10:00 AM
  Due By    : 17 Jan 2025, 06:00 PM
  Status    : OVERDUE

Please return it to the IT helpdesk immediately.

Regards,
IT Team
```

---

## Setup

```bash
# Clone
git clone https://github.com/your-username/temp-asset-tool.git
cd temp-asset-tool

# Virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

---

## Configuration (`config.py`)

```python
EXCEL_PATH      = "data/asset_tracker.xlsx"
QR_OUTPUT_DIR   = "assets/qr_codes/"
FORM_BASE_URL   = "file:///path/to/templates/asset_form.html"  # or hosted URL

IT_TEAM_EMAIL   = "it-team@company.com"
SMTP_SERVER     = "smtp.company.com"
SMTP_PORT       = 587
SMTP_USER       = "alerts@company.com"
SMTP_PASSWORD   = "your-password"

CHECK_INTERVAL_MINUTES = 60
```

---

## Requirements

```
qrcode[pil]
openpyxl
APScheduler
Pillow
```

---

## Impact

- Eliminated manual asset tracking for the IT ops team
- Return deadlines enforced automatically — no human follow-up needed
- Full assignment history maintained in Excel for audit and review

---

## Author

**Vikas**
System Analyst | IT Operations
[LinkedIn](#) · [GitHub](#)

---

## License

MIT

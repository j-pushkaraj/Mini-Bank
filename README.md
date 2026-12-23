<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:022c22,50:047857,100:34d399&height=210&section=header&text=Mini-Bank&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Admin-Operated%20Core%20Banking%20and%20e-Passbook%20Web%20Platform&descAlignY=62&descSize=17&animation=fadeIn" width="100%" alt="Mini-Bank Banner" />
  <p>
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=3000&pause=1000&color=34D399&center=true&vCenter=true&width=760&height=34&lines=Core+Banking+Ledger+with+Gmail+SMTP+OTP+Verification;Binary+KYC+Document+Vault+and+Pillow+Photo+Watermarking;Instant+WeasyPrint+PDF+e-Passbook+Generation" alt="Animated Highlights" />
  </p>


<br />

<!-- Tech Stack Badges -->
<p>
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Flask-3.1-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/WeasyPrint-PDF%20Engine-047857?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="WeasyPrint" />
  <img src="https://img.shields.io/badge/Pillow-Watermarking-10B981?style=for-the-badge&logo=python&logoColor=white" alt="Pillow" />
  <img src="https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap 5" />
</p>

<!-- GitHub Dynamic Badges -->
<p>
  <a href="https://github.com/j-pushkaraj/Mini-Bank/stargazers"><img src="https://img.shields.io/github/stars/j-pushkaraj/Mini-Bank?style=for-the-badge&color=047857&logo=github" alt="GitHub Stars" /></a>
  <a href="https://github.com/j-pushkaraj/Mini-Bank/network/members"><img src="https://img.shields.io/github/forks/j-pushkaraj/Mini-Bank?style=for-the-badge&color=059669&logo=git" alt="GitHub Forks" /></a>
  <img src="https://img.shields.io/github/repo-size/j-pushkaraj/Mini-Bank?style=for-the-badge&color=10b981&logo=files&logoColor=white" alt="Repo Size" />
  <img src="https://img.shields.io/github/last-commit/j-pushkaraj/Mini-Bank?style=for-the-badge&color=022c22&logo=clockify&logoColor=white" alt="Last Commit" />
</p>

<!-- Quick Navigation -->
<p>
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#routes--reference">Routes</a> •
  <a href="#project-structure">Structure</a>
</p>

</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="overview"></a>
## 🏦 Executive Overview

**Mini-Bank** is an admin-operated core banking web application built with **Flask**, **SQLAlchemy**, **WeasyPrint**, and **Flask-Mail**. Designed around real-world branch operations, it enables bank administrators to onboard customers with binary KYC document storage (Aadhar, PAN, and watermarked photo), execute OTP-verified **Credit**, **Debit**, and **Inter-Account Fund Transfer** operations, maintain an auditable **IST-timestamped transaction ledger**, and generate print-ready **PDF e-Passbooks** on demand.

> [!NOTE]
> Every monetary operation (Credit, Debit, and Transfer) enforces a **2-phase Email OTP verification** flow backed by a 5-minute expiry and single-use database token before balances are mutated.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="features"></a>
## ✨ Key Features

| Module | Capability | Implementation Highlights |
| :--- | :--- | :--- |
| 🔐 **Admin Access Control** | Session-protected banking console | Admin login/logout (`/login`, `/logout`) gating dashboard, onboarding, and all ledger actions. |
| 🪪 **Customer Onboarding & KYC** | End-to-end account creation | Generates unique `MINI`-prefixed 14-character account IDs (`UUID`) and persists personal, branch, IFSC, and binary KYC blobs (`PAN`, `Aadhar`, `Photo`). |
| 🖼️ **Auto Photo Watermarking** | Tamper-evident customer portraits | Uses **Pillow** RGBA alpha compositing to stamp `"MINI BANK"` across uploaded customer photos before JPEG BLOB persistence. |
| ✉️ **Email OTP Verification** | Two-phase transaction security | Dispatches 6-digit single-use OTPs via Gmail SMTP (`Flask-Mail`) with transaction summaries and 5-minute TTL validation. |
| 💸 **Core Ledger Operations** | Credit, Debit & Fund Transfers | Validates balances, updates accounts atomically, and logs double-entry records into `TransactionHistory`. |
| 📄 **PDF e-Passbook Generator** | Instant downloadable statements | Renders `passbook.html` with base64-embedded photo and IST-formatted history into a PDF via **WeasyPrint**. |
| 🔍 **MIME-Aware KYC Viewer** | Inline document inspection | Detects binary file MIME types dynamically with `python-magic` to serve stored PAN/Aadhar PDFs or images safely. |
| 🕒 **IST Timezone Formatting** | Localized ledger timestamps | Custom Jinja2 `ist` filter converts UTC timestamps to `DD-MM-YYYY hh:mm AM/PM` (UTC+5:30). |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="architecture"></a>
## 🏗️ System Architecture & Transaction Flow

```mermaid
flowchart TD
    Admin["Admin Portal (Bootstrap 5 UI)"] -->|Session Auth| Flask["Flask Blueprint Router (app/routes.py)"]

    subgraph Core["Core Services & Security"]
        Flask --> Onboard["Account Onboarding & Pillow Watermarker"]
        Flask --> TxnEngine["Credit / Debit / Transfer Engine"]
        Flask --> Passbook["WeasyPrint PDF e-Passbook Renderer"]
        Flask --> DocStream["python-magic MIME BLOB Streamer"]
    end

    TxnEngine -->|Phase 1: Generate 6-Digit OTP| OTPMod["OTP Service (app/utils.py)"]
    OTPMod -->|TLS 587| SMTP["Gmail SMTP Server (Flask-Mail)"]
    SMTP -.->|OTP Email| Customer["Customer Registered Email"]
    Admin -->|Phase 2: Submit OTP| TxnEngine
    TxnEngine -->|Verify TTL & Single-Use| OTPMod

    subgraph Persistence["SQLite + SQLAlchemy + Alembic (instance/bank.db)"]
        DB_Acc[("Account Table + KYC BLOBs")]
        DB_Txn[("TransactionHistory Table")]
        DB_OTP[("OTP Audit Table")]
    end

    Onboard --> DB_Acc
    TxnEngine --> DB_Acc
    TxnEngine --> DB_Txn
    OTPMod --> DB_OTP
    Passbook --> DB_Acc
    Passbook --> DB_Txn
    DocStream --> DB_Acc

    style Admin fill:#022c22,stroke:#34d399,stroke-width:2px,color:#ffffff
    style Flask fill:#047857,stroke:#a7f3d0,stroke-width:2px,color:#ffffff
    style Onboard fill:#065f46,stroke:#34d399,stroke-width:1.5px,color:#ecfdf5
    style TxnEngine fill:#065f46,stroke:#34d399,stroke-width:1.5px,color:#ecfdf5
    style Passbook fill:#065f46,stroke:#34d399,stroke-width:1.5px,color:#ecfdf5
    style DocStream fill:#065f46,stroke:#34d399,stroke-width:1.5px,color:#ecfdf5
    style OTPMod fill:#0f766e,stroke:#5eead4,stroke-width:2px,color:#ffffff
    style SMTP fill:#115e59,stroke:#99f6e4,stroke-width:2px,color:#ffffff
    style Customer fill:#ecfdf5,stroke:#047857,stroke-width:2px,color:#022c22
    style DB_Acc fill:#1e293b,stroke:#34d399,stroke-width:2px,color:#f8fafc
    style DB_Txn fill:#1e293b,stroke:#34d399,stroke-width:2px,color:#f8fafc
    style DB_OTP fill:#1e293b,stroke:#34d399,stroke-width:2px,color:#f8fafc
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="tech-stack"></a>
## 🛠️ Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend Framework** | ![Flask](https://img.shields.io/badge/Flask_3.1-000000?style=flat-square&logo=flask&logoColor=white) | Blueprint routing, session auth, Jinja2 templating, and HTTP responses |
| **ORM & Migrations** | ![SQLAlchemy](https://img.shields.io/badge/Flask--SQLAlchemy_&_Alembic-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) | Relational models (`Account`, `TransactionHistory`, `OTP`) and schema migrations |
| **Database** | ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) | Embedded persistence (`instance/bank.db`) including `LargeBinary` KYC storage |
| **Email & OTP** | ![Flask-Mail](https://img.shields.io/badge/Flask--Mail-EA4335?style=flat-square&logo=gmail&logoColor=white) | TLS SMTP delivery for 6-digit transaction verification codes |
| **PDF Generation** | ![WeasyPrint](https://img.shields.io/badge/WeasyPrint_65.1-047857?style=flat-square&logo=adobeacrobatreader&logoColor=white) | HTML-to-PDF conversion for customer e-Passbooks |
| **Image & File Tools** | ![Pillow](https://img.shields.io/badge/Pillow_&_python--magic-10B981?style=flat-square&logo=python&logoColor=white) | Photo watermark compositing and binary MIME type detection |
| **Frontend UI** | ![Bootstrap](https://img.shields.io/badge/Bootstrap_5.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white) | Responsive maroon-accented admin portal (`Cinzel` & `Montserrat` typography) |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="getting-started"></a>
## 🚀 Getting Started

### Prerequisites
- **Python 3.10+**
- **WeasyPrint system dependencies** (Pango/Cairo/GDK-PixBuf on macOS/Linux)
- A **Gmail account + App Password** if testing live OTP emails

### 1. Clone & Set Up Virtual Environment
```bash
git clone https://github.com/j-pushkaraj/Mini-Bank.git
cd Mini-Bank

python3 -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure Secret Key & SMTP Credentials
Open [`app/__init__.py`](app/__init__.py) and populate your Flask session secret and Gmail SMTP credentials before running:

```python
app.secret_key = "replace-with-a-strong-secret-key"

app.config.update({
    'SQLALCHEMY_DATABASE_URI': 'sqlite:///bank.db',
    'SQLALCHEMY_TRACK_MODIFICATIONS': False,
    'MAIL_SERVER': 'smtp.gmail.com',
    'MAIL_PORT': 587,
    'MAIL_USE_TLS': True,
    'MAIL_USERNAME': 'your-email@gmail.com',
    'MAIL_PASSWORD': 'your-gmail-app-password',
})
```

### 3. Run the Application
```bash
python run.py
```

The server launches in debug mode at **`http://127.0.0.1:5000`**. Database tables are automatically initialized on startup via `db.create_all()`.

> [!TIP]
> **Default Admin Credentials** (defined in `app/routes.py`):
> - **Username:** `admin`
> - **Password:** `admin`

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="routes--reference"></a>
## 📡 Routes & Database Reference

### Application Endpoints

| Route | Methods | Auth | Description |
| :--- | :---: | :---: | :--- |
| `/` | `GET` | Public | Landing page (`home.html`) |
| `/login` | `GET`, `POST` | Public | Admin authentication portal |
| `/logout` | `GET` | Admin | Clears active session and redirects to `/login` |
| `/dashboard` | `GET` | Admin | Central 6-card admin operations hub |
| `/create-account` | `GET`, `POST` | Admin | Customer onboarding, KYC BLOB upload, and photo watermarking |
| `/update-account` | `GET`, `POST` | Admin | Search account by number and update customer/branch details |
| `/account-details` | `GET`, `POST` | Admin | View full account profile, KYC links, and IST transaction history |
| `/credit` | `GET`, `POST` | Admin | 2-phase OTP-verified deposit into customer account |
| `/debit` | `GET`, `POST` | Admin | 2-phase OTP-verified withdrawal with balance validation |
| `/transfer` | `GET`, `POST` | Admin | 2-phase OTP-verified inter-account fund transfer |
| `/download-passbook/<account_number>` | `GET` | — | Streams WeasyPrint-generated PDF e-Passbook (`passbook_<acc>.pdf`) |
| `/view-aadhar/<account_id>` | `GET` | — | Streams stored Aadhar BLOB with auto-detected MIME type |
| `/view-pan/<account_id>` | `GET` | — | Streams stored PAN BLOB with auto-detected MIME type |
| `/view-photo/<account_id>` | `GET` | — | Serves watermarked JPEG customer photo |

<details>
<summary><b>🗄️ Data Models Schema (<code>app/models.py</code>)</b></summary>

- **`Account`**: `id`, `account_number` (unique), `first_name`, `middle_name`, `last_name`, `gender`, `phone` (unique), `email`, `dob`, `aadhar` (unique), `pan` (unique), `ifsc`, `branch`, `address`, `city`, `pincode`, `balance`, `account_type`, `pan_file` (`LargeBinary`), `aadhar_file` (`LargeBinary`), `photo` (`LargeBinary`).
- **`TransactionHistory`**: `id`, `account_number`, `type` (`credit` / `debit` / `transfer`), `amount`, `timestamp` (UTC), `remarks`.
- **`OTP`**: `id`, `account_number`, `otp_code` (6 digits), `purpose` (`credit` / `debit` / `transfer`), `created_at`, `is_verified` (5-minute expiry via `is_expired()`).

</details>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="project-structure"></a>
## 📁 Project Structure

```text
Mini-Bank/
├── run.py                          # Application entry point (Flask dev server)
├── requirements.txt                # Pinned Python dependencies
├── instance/
│   └── bank.db                     # SQLite database (auto-created on first run)
├── migrations/                     # Flask-Migrate / Alembic migration scripts
│   ├── alembic.ini
│   ├── env.py
│   └── versions/
└── app/
    ├── __init__.py                 # App factory, extensions, SMTP config, IST filter
    ├── models.py                   # Account, TransactionHistory, and OTP models
    ├── routes.py                   # Blueprint routes, Pillow stamping, WeasyPrint PDF
    ├── utils.py                    # 6-digit OTP generation, SMTP dispatch & verification
    ├── static/                     # Background assets and stylesheets
    │   ├── style.css
    │   ├── bank_bg.jpg
    │   └── bank_bg1.jpg
    └── templates/                  # 12 Jinja2 HTML views (dashboard, passbook, OTP, etc.)
        ├── layout.html
        ├── home.html
        ├── login.html
        ├── dashboard.html
        ├── create_account.html
        ├── update_account.html
        ├── account_details.html
        ├── credit.html
        ├── debit.html
        ├── transfer.html
        ├── verify_otp.html
        └── passbook.html
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<div align="center">

### 👨‍💻 Author

Built with ❤️ by **[Pushkaraj Joshi](https://github.com/j-pushkaraj)**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:022c22,50:047857,100:34d399&height=110&section=footer" width="100%" alt="Mini-Bank Footer" />

</div>

# 🛒 SuperMarket Billing System (SBS)

<p align="center">
  <img src="logo.png" alt="SBS Logo" width="220" height="auto">
</p>

<p align="center">
  <em>A fast, offline <strong>supermarket billing &amp; point-of-sale</strong> desktop application
  built with <strong>Qt Widgets (C++)</strong> and <strong>SQLite3</strong> — designed to let small
  and mid-sized supermarkets generate bills, manage inventory, and keep transaction records with zero fuss.</em>
</p>

<p align="center">
  <!-- Badges -->
  <img src="https://img.shields.io/badge/Language-C%2B%2B-00599C?logo=cplusplus&logoColor=white&color=00599C" alt="C++">
  <img src="https://img.shields.io/badge/Framework-Qt%20Widgets-41CD52?logo=qt&logoColor=white&color=41CD52" alt="Qt">
  <img src="https://img.shields.io/badge/Database-SQLite3-003B57?logo=sqlite&logoColor=white&color=003B57" alt="SQLite3">
  <img src="https://img.shields.io/badge/Platform-Desktop-lightgrey" alt="Desktop">
  <img src="https://img.shields.io/badge/Build-qmake-blue" alt="qmake">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License">
</p>

---

## 📖 Table of Contents

- [✨ Overview](#-overview)
- [🎯 Main Features](#-main-features)
- [🧱 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🔄 How It Works](#-how-it-works)
- [🚀 Installation & Build](#-installation--build)
- [🖥️ Usage Guide](#-usage-guide)
  - [👨‍💼 Admin Panel](#-admin-panel)
  - [🧾 Cashier Panel](#-cashier-panel)
- [🖨️ Bill & Invoice Generation](#-bill--invoice-generation)
- [🗄️ Database Schema](#-database-schema)
- [⚙️ Configuration](#-configuration)
- [🧑‍💻 Contributing](#-contributing)
- [📄 License](#-license)
- [📜 Credits](#-credits)

---

## ✨ Overview

The **SuperMarket Billing System** provides an interactive environment for small-sized supermarkets to
**easily generate bills at the counter**. A cashier simply enters the **product ID** (assigned by the
administrator) and the **quantity** requested by the customer, and the system instantly builds the bill,
computes the totals, prints an *Abbreviated Tax Invoice* to a text file, and records the transaction in
the history log.

The application ships with **two distinct roles** — an **Admin** who owns the catalogue, the company
profile and the cashier accounts, and a **Cashier** who runs the daily billing counter — all backed by a
single local **SQLite3** database (`SBS.db`), so it runs completely offline with no server required.

> 💡 **First-run note:** on launch the app checks the database for an admin account. If none exists, it
> automatically opens the **Admin Registration** page so you can create the very first administrator.

---

## 🎯 Main Features

### 🔐 Authentication & Access Control
- Role-based login for **Admin** and **Cashier** accounts.
- On-the-fly **admin registration** with full data validation:
  - Required-field checks for name, username, mobile number, e-mail and password.
  - Password **confirmation** before saving.
  - Prevents **duplicate usernames** and **duplicate e-mails**.
- Login state is tracked in dedicated `Admin_Login` / `Cashier_Login` tables, so the app always knows who is currently signed in.

### 🏢 Company Management (Admin)
- Maintain the supermarket's **company profile**: name, **VAT number**, phone, address, e-mail and website.
- Update company details at any time; details are displayed on every cashier bill and invoice.

### 👥 Cashier Management (Admin)
- **Add** cashier accounts with name, username, gender, phone, e-mail and password.
- **Edit** a cashier's details and **remove** individual cashiers.
- **Remove all cashiers** in one click and view the full cashier roster in a table.

### 📦 Product Management (Admin)
- **Add / edit / remove** products with a unique **Product ID**, name, category and price.
- **Duplicate-safe** entry: validates ID and name existence before saving.
- **Search** the catalogue by Product ID or by category.

### 🧾 Billing (Cashier)
- Look up any product by its **ID** and add it to the bill with its rate and quantity.
- Automatic **amount calculation** (`Rate × Quantity`) with a running **sub-total** and total quantity.
- **Addition / deduction** modes for correcting the bill.
- Browse the catalogue by **category**: All, Grocery, Fashion, Home Appliances, Kids, Liquor, Games, Other.

### 🖨️ Invoice & History
- **Print bill** generates an *Abbreviated Tax Invoice* as a formatted text file, saved to the directory configured by the admin.
- Every bill is automatically logged into the **History** table (bill number, date, amount, cashier).
- Transaction history can be reviewed **for today** or for any **specific date**.

### 🔒 Privacy & Profile
- Toggle **privacy mode** to hide/show login details.
- Cashiers can **edit their own profile** and **change their password**; admins can change their password from the admin panel.

---

## 🧱 Tech Stack

| Layer | Technology |
| --- | --- |
| **Language** | C++ (C++11 and above) |
| **GUI Framework** | Qt Widgets (`core`, `gui`, `widgets`, `sql` modules) |
| **Build System** | qmake (`SBS.pro` project file) |
| **Database** | SQLite3 via the Qt SQL module |
| **Resources** | Qt Resource System (`sbs.qrc`) for embedded assets |
| **IDE** | Qt Creator (also compatible with Visual Studio / CLion projects) |

---

## 📂 Project Structure

```text
SuperMarket-Billing-System/
├── 📄 main.cpp                 # Application entry point — creates QApplication and shows MainWindow
├── 📄 mainwindow.h / .cpp / .ui # Login screen: admin registration + role-based login routing
├── 📄 adminwindow.h / .cpp / .ui# Admin dashboard: company, cashier & product management, history, privacy
├── 📄 cashierwindow.h / .cpp / .ui # Cashier dashboard: billing counter, catalogue browsing, invoice, history
├── 📄 dbase.h / .cpp            # Base database class — admin auth, registration, login-session tracking
├── 📄 dbase_admin.h / .cpp      # Admin-side DB operations — Company, Cashier & Product tables
├── 📄 dbase_cashier.h / .cpp    # Cashier-side DB operations — Bill, History, profile & auth
├── 📄 SBS.pro                   # qmake project file (defines sources, headers, forms, resources)
├── 📄 SBS.pro.user              # Qt Creator user/session settings
├── 📄 sbs.qrc                   # Qt resource file — embeds the DB, images & path.txt into the binary
├── 📄 path.txt                  # (empty) path of the directory where printed invoices are saved
├── 🗄️ SBS.db                    # SQLite3 database — the application's live data store
├── 🖼️ logo.png / logo2.png      # Application logo / banner images
├── 🖼️ admin.png                 # Admin-panel illustration
├── 🖼️ male.jpeg / female.png    # Cashier profile avatars (gender-based)
└── 📄 README.md                 # Project documentation (this file)
```

> **📦 Distribution note:** the full project is delivered as the `SuperMarket-Billing-System.rar`
> archive committed to this repository. Extract the archive to get every source file listed above.

### Source File Responsibilities

| File | Responsibility |
| --- | --- |
| `main.cpp` | Creates the `QApplication`, instantiates `MainWindow` and starts the event loop |
| `mainwindow.*` | Entry UI — admin **registration**, **login** validation, and routing to the right role window |
| `adminwindow.*` | Admin dashboard — company details, cashier accounts, product catalogue, transaction history, privacy toggle, logout |
| `cashierwindow.*` | Cashier counter — product lookup, bill building, invoice printing, history, profile, logout |
| `dbase.*` | Shared DB base class — opens `SBS.db`, creates the `Admin` & `Admin_Login` tables, registration & authentication |
| `dbase_admin.*` | Admin operations — `Company`, `Cashier` & `Product` tables: create, read, add, modify, delete |
| `dbase_cashier.*` | Cashier operations — `Bill` & `History` tables, product validation, invoice amounts, bill numbering |
| `SBS.pro` | qmake project — lists all `SOURCES`, `HEADERS`, `FORMS` and `RESOURCES` |
| `sbs.qrc` | Embeds `SBS.db`, `path.txt` and all images into the executable as `:/`-prefixed resources |

---

## 🔄 How It Works

```text
                     ┌─────────────────────────────┐
                     │         MainWindow          │
                     │   (Login / Registration)    │
                     └───────────────┬─────────────┘
                                     │ authenticate
              ┌──────────────────────┴───────────────────────┐
              ▼                                                ▼
   ┌───────────────────┐                        ┌───────────────────────┐
   │    AdminWindow     │                        │     CashierWindow     │
   │                   │                        │                       │
   │ • Company profile  │                        │ • Product lookup by ID │
   │ • Cashier accounts │                        │ • Build bill (rate/   │
   │ • Product catalogue│                        │   qty/amount/subtotal)│
   │ • Transaction hist.│                        │ • Category browsing   │
   │ • Privacy & password│                       │ • Print invoice (.txt)│
   │ • Logout           │                        │ • History by date     │
   └─────────┬─────────┘                        └───────────┬───────────┘
             │                                               │
             └───────────────────┬───────────────────────────┘
                                 ▼
                     ┌───────────────────────┐
                     │   SQLite3 — SBS.db   │
                     │ Admin · Company ·      │
                     │ Cashier · Product ·    │
                     │ Bill · History        │
                     └───────────────────────┘
```

**Billing flow (cashier counter):**

1. The cashier signs in → `CashierWindow` loads their profile and the company details.
2. The cashier enters a **Product ID** → the system validates it against the `Product` table and loads rate & name.
3. Quantity is entered → `Amount = Rate × Quantity` is appended to the **bill table**; the sub-total updates live.
4. On **Print Bill**, the app writes a formatted **Abbreviated Tax Invoice** text file to the configured directory, records the sale in the `History` table (bill no., date, amount, cashier) and clears the current bill.

---

## 🚀 Installation & Build

### Prerequisites

- **Qt Creator** (or any Qt-capable IDE) with the **Qt Widgets** and **Qt SQL** modules installed.
- A C++11-compatible compiler (MSVC, MinGW, GCC/Clang).

### Step 1 — Get the sources

```bash
git clone https://github.com/hasun-max/SuperMarket-Billing-System.git
cd SuperMarket-Billing-System
```

If you received the `SuperMarket-Billing-System.rar` archive instead, extract it first:

```bash
# Windows: right-click → Extract here
# Linux:    unrar x SuperMarket-Billing-System.rar
```

### Step 2 — Open & build (Qt Creator)

1. Launch **Qt Creator**.
2. `File → Open File…` and select **`SBS.pro`**.
3. Select the desired kit (compiler + Qt version) and press **Build → Build Project**.
4. Press **Run** (or `Ctrl+R`) to launch the application.

### Step 3 — Build from the command line

```bash
qmake SBS.pro
make          # Linux/macOS — or use "mingw32-make" / "nmake" on Windows
./SBS         # run the executable (Windows: SBS.exe)
```

### First launch

- On first run the database is empty, so the app opens the **Admin Registration** page.
- Register the first admin (full name, username, mobile, e-mail, password).
- The admin can then sign in, configure the **company details**, add **cashiers** and **products** — and the cashier counter is ready for business.

---

## 🖥️ Usage Guide

### 👨‍💼 Admin Panel

After logging in with an admin account, the dashboard offers:

| Section | Capabilities |
| --- | --- |
| **Dashboard** | Current date, currently logged-in admin details, quick access buttons |
| **Company** | Set / update company name, VAT number, phone, address, e-mail and website |
| **Cashier** | Add cashier accounts, edit or remove a cashier, view the cashier table, remove all cashiers |
| **Product** | Add, edit and delete products (ID, name, category, price); search by ID or category |
| **Privacy** | Toggle to hide/show sensitive login details |
| **History** | View today's transactions, view transactions for a specific date, per-cashier history |
| **Account** | Change admin password, log out |

### 🧾 Cashier Panel

After logging in with a cashier account, the counter offers:

| Section | Capabilities |
| --- | --- |
| **Home** | Cashier profile (name, username, mobile, e-mail, gender avatar) and company details |
| **Billing** | Enter a Product ID, add items with quantity, live sub-total & total quantity, addition/deduction corrections |
| **Catalogue** | Browse products by category — All, Grocery, Fashion, Home Appliances, Kids, Liquor, Games, Other |
| **Print Bill** | Generate & save the Abbreviated Tax Invoice as a text file to the configured directory |
| **History** | Today's transactions, or transactions for any chosen date |
| **Profile** | Edit own details and change password |
| **Logout** | Clear the login session and return to the login screen |

---

## 🖨️ Bill & Invoice Generation

When the cashier presses **Print Bill**, the system produces a text-file invoice with:

- Company name, address, phone, e-mail and **VAT number**
- Header **“ABBREVIATED TAX INVOICE”**
- **Bill number** (auto-generated sequence), date, and payment mode
- A line-by-line table of `ID · Particulars · Rate · Quantity · Amount`
- **Total amount** and **total quantity**
- A thank-you note and the **name of the cashier who printed the bill**

The invoice file is written to the directory whose path is stored in **`path.txt`** (see
[Configuration](#-configuration)). After printing, the bill is cleared and the sale is recorded in the
`History` table automatically.

---

## 🗄️ Database Schema

All data lives in the local **`SBS.db`** SQLite database. Admin-related tables are created on demand by
the application; the core tables are:

| Table | Columns | Purpose |
| --- | --- | --- |
| `Admin` | `FirstName`, `LastName`, `UserName` *(unique)*, `MobileNo`, `Email` *(unique)*, `Password` | Administrator accounts |
| `Admin_Login` | `FirstName`, `LastName`, `UserName`, `MobileNo`, `Email`, `Password` | Tracks the currently signed-in admin |
| `Cashier_Login` | `Name`, `UserName`, `Gender`, `Phone`, `Email`, `Password` | Tracks the currently signed-in cashier |
| `Company` | `Name`, `VAT`, `Phone`, `Address`, `Email`, `Website` | Supermarket company profile shown on invoices |
| `Cashier` | `Name`, `UserName`, `Gender`, `Phone`, `Email`, `Password` | Cashier accounts managed by the admin |
| `Product` | `ID`, `Name`, `Category`, `Price` | Product catalogue |
| `Bill` | `ID`, `Name`, `Rate`, `Quantity`, `Amount` | The in-progress bill at the counter |
| `History` | `Bill` *(PK)*, `Date`, `Amount`, `Cashier` | Completed transaction history |

---

## ⚙️ Configuration

### `path.txt`

A plain-text file that holds the **directory path** where printed invoices are saved.

1. Unpack the app and open `path.txt` (it ships empty).
2. Write the full path of the target folder, e.g.:

```text
C:/Users/Admin/Documents/Invoices/
```

3. Save the file. When the cashier prints a bill, the invoice text file will be written there.

### Embedded resources

Through `sbs.qrc`, the database, images (`logo.png`, `logo2.png`, `admin.png`, `male.jpeg`,
`female.png`) and `path.txt` are compiled into the executable and referenced with the `:/` resource
prefix — no separate asset folders to manage.

---

## 🧑‍💻 Contributing

Contributions are welcome! To contribute:

1. **Fork** the repository and clone your copy.
2. Extract / open the project and make your changes in the relevant `.cpp` / `.h` / `.ui` files.
3. Build and test locally with Qt Creator.
4. Commit your changes with a clear message and open a **Pull Request**.

Please keep the two-role architecture (Admin / Cashier) and the SQLite schema in mind when extending the app.

---

## 📄 License

This project is released under the **MIT License** — free to use, modify and distribute, with attribution.

---

## 📜 Credits

- Built with the amazing **Qt** framework and the **SQLite** database engine.
- UI forms designed in **Qt Designer** (`.ui` files).

<p align="center">
  <strong>Made for small supermarkets — bill fast, manage smart. 🛒</strong>
</p>

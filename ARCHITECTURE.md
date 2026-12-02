# Architecture

> Last updated: 2026-12-02

## Overview
This is a single-user, offline desktop inventory management application written in Python with PySide6 (Qt for Python) and SQLite. It provides a login gate followed by a main menu that opens three data-entry modules: Goods Receiving, Sales, and Product Master. Each module collects form data, optionally computes a tax-inclusive total, and writes records to a local SQLite file (`inventory.db`). The application is packaged as a standalone Windows executable with PyInstaller.

## System Architecture

```mermaid
flowchart TD
    User([User]) --> Login[LoginApp<br/>login_main.py]
    Login -->|username/password valid| Menu[MainMenu<br/>menu_form.py]
    Login -->|invalid| Login

    Menu --> Goods[GoodsForm<br/>goods_main.py]
    Menu --> Sales[Sales_Form<br/>sales_main.py]
    Menu --> Product[Product_Form<br/>products_main.py]

    Goods --> DB[(inventory.db)]
    Sales --> DB
    Product --> DB

    DBSchema[database.py<br/>create_*_table helpers] -. called on module init .-> Goods
    DBSchema -. called on module init .-> Sales
    DBSchema -. called on module init .-> Product

    UISrc[ui_files/*.ui<br/>Qt Designer] -->|pyside6-uic| GenUI[Generated UI modules<br/>login_ui, main_menu_ui,<br/>goods_form, sales_form, product_master]
    GenUI -. imported by .-> Login
    GenUI -. imported by .-> Menu
    GenUI -. imported by .-> Goods
    GenUI -. imported by .-> Sales
    GenUI -. imported by .-> Product
```

The application is a flat collection of top-level Python modules with no package structure. Responsibility is split into two layers:

- **Generated UI layer** (`login_ui.py`, `main_menu_ui.py`, `goods_form.py`, `sales_form.py`, `product_master.py`) — compiled from Qt Designer `.ui` files by `pyside6-uic`; these only build widgets and set text/fonts.
- **Controller layer** (`login_main.py`, `menu_form.py`, `goods_main.py`, `sales_main.py`, `products_main.py`) — subclasses the generated widgets, wires signals/slots, validates input, and talks to SQLite.

## Module Breakdown

### login (entry point)
- **Purpose:** Authenticate the operator and transition to the main menu.
- **Key files:** `login_main.py`, generated `login_ui.py` (from `ui_files/login_form.ui`).
- **Dependencies:** PySide6 (`QDialog`, `QMessageBox`), `menu_form.MainMenu`.
- **Notes:** Credentials are hardcoded in `login_main.py:18` (`admin1/1234`, `admin2/4321`). On success, `MainMenu` is shown and the dialog closes.

### main menu
- **Purpose:** Navigation hub exposing buttons for the three modules.
- **Key files:** `menu_form.py`, generated `main_menu_ui.py` (from `ui_files/main_menu_form.ui`).
- **Dependencies:** `goods_main.GoodsForm`, `sales_main.Sales_Form`, `products_main.Product_Form`.
- **Notes:** Keeps references to child windows so they are not garbage-collected while open; modules are non-modal and independent.

### goods receiving
- **Purpose:** Record incoming stock with supplier, quantity, unit, rate, and tax.
- **Key files:** `goods_main.py`, generated `goods_form.py` (from `ui_files/goods_form.ui`).
- **Dependencies:** `database.create_goods_table`, SQLite.
- **Notes:** Creates the table on construction, computes total as `qty * rate * (1 + tax/100)`, and inserts into `goods_receiving`.

### sales
- **Purpose:** Record outgoing sales with customer, product, quantity, unit, rate, and tax.
- **Key files:** `sales_main.py`, generated `sales_form.py` (from `ui_files/sales_form.ui`).
- **Dependencies:** `database.create_sales_table`, SQLite.
- **Notes:** Same calculation model as goods receiving; inserts into `sales`.

### product master
- **Purpose:** Maintain a catalog of products with identifiers, categorization, tax, unit, price, and an image.
- **Key files:** `products_main.py`, generated `product_master.py` (from `ui_files/product_master.ui`).
- **Dependencies:** `database.create_product_table`, SQLite, `QFileDialog`/`QPixmap` for image selection and preview.
- **Notes:** Lets the user pick an image file, previews it scaled to 150x150, and persists the absolute file path in `product_master.image_path`.

### database helpers
- **Purpose:** Idempotently create the three tables.
- **Key files:** `database.py`.
- **Dependencies:** Python standard-library `sqlite3`.
- **Notes:** Each helper opens `inventory.db` in the current working directory, runs `CREATE TABLE IF NOT EXISTS`, commits, and closes. There is no migration or versioning mechanism.

## Data Flow

1. **Startup:** User launches `login_main.py`. `LoginApp` renders the login dialog from generated UI code.
2. **Authentication:** `handle_login` compares the entered credentials against hardcoded pairs.
3. **Navigation:** On success, `MainMenu` is instantiated and shown; the login dialog closes. Menu button clicks instantiate the corresponding module window.
4. **Module initialization:** Each module constructor calls its `create_*_table()` helper, ensuring the target table exists.
5. **Data entry:** The user fills fields, clicks *Calculate* (where present) to compute `total = qty * rate + (qty * rate * tax / 100)`, then clicks *Submit*.
6. **Validation:** Basic field checks run via `all([...])`; warnings are shown for missing/invalid values.
7. **Persistence:** The controller opens a new `sqlite3` connection, executes a parameterized `INSERT`, commits, and closes. A success dialog is shown and the form is cleared.
8. **Image flow (product master only):** The chosen image path is kept in memory, previewed via `QPixmap`, and stored as text alongside the product row.

## Key Design Decisions

- **Qt Designer + generated UI modules checked in.** Separates visual layout (`.ui`) from behavior (controllers). Regeneration overwrites the generated modules, so hand edits belong in the controllers.
- **Embedded SQLite for offline, single-user operation.** No server or network dependency; the database travels with the application.
- **Schema init on module open.** `CREATE TABLE IF NOT EXISTS` avoids a separate setup step, at the cost of no migration path for schema changes.
- **Per-module direct SQL.** Each controller opens its own connection and issues its own insert; there is no shared data-access layer.
- **PyInstaller one-file windowed build.** `login_main.spec` bundles the source, generated UI modules, and `inventory.db` into a single `.exe`.
- **Simple hardcoded auth.** Two fixed operators are checked in code, intended for a demo/internship scope rather than production identity management.

## External Integrations
- **SQLite** — the only runtime data store, accessed through Python's stdlib `sqlite3`.
- **PySide6 / Qt** — desktop GUI toolkit and generated UI runtime.
- **PyInstaller** — build-time packaging into a Windows executable.
- No network calls, remote APIs, or third-party services are used at runtime.

## Directory Structure
```
desktop-based inventory management system/
├── login_main.py          # Entry point; login dialog and credential check
├── menu_form.py           # Main menu window and module navigation
├── goods_main.py          # Goods Receiving controller
├── sales_main.py          # Sales controller
├── products_main.py       # Product Master controller (image upload/preview)
├── database.py            # Table creation helpers for all three tables
├── login_ui.py            # Generated UI (from ui_files/login_form.ui)
├── main_menu_ui.py        # Generated UI (from ui_files/main_menu_form.ui)
├── goods_form.py          # Generated UI (from ui_files/goods_form.ui)
├── sales_form.py          # Generated UI (from ui_files/sales_form.ui)
├── product_master.py      # Generated UI (from ui_files/product_master.ui)
├── ui_files/              # Qt Designer source files for all five screens
├── inventory.db           # Local SQLite database (goods, sales, product master)
├── login_main.spec        # PyInstaller build configuration
├── build/                 # PyInstaller intermediate build output
├── dist/                  # Packaged artifacts (login_main.exe, inventory.db)
├── __pycache__/           # Python bytecode cache
└── README.txt             # Project description and tech list
```

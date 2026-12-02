# Specification

> Last updated: 2026-12-02

## Project Scope
A desktop-based inventory management system for a single operator on one machine, built with Python, PySide6, and SQLite. It covers authentication, goods receiving entry, sales entry, and product master creation, storing all data in a local `inventory.db` file.

**In scope**
- Local login gate with a fixed set of operator accounts.
- Three data-entry modules: Goods Receiving, Sales, Product Master.
- Tax-inclusive total calculation on Goods Receiving and Sales.
- Local, offline persistence with SQLite.
- Packaging into a standalone Windows executable.

**Out of scope**
- Multi-user, networked, or concurrent access.
- Inventory stock reconciliation between receiving and sales.
- Reporting, dashboards, search, edit, or delete/listing views.
- User management, password reset, or role-based permissions.
- Server-side storage, sync, or remote APIs.

## Features

### Authentication
- Login dialog with operator name and password fields.
- Checks credentials against two hardcoded accounts: `admin1/1234` and `admin2/4321` (`login_main.py:18`).
- On success, shows the main menu and closes the login dialog; on failure, shows an error dialog.

### Main Menu
- Navigation hub with buttons for Goods Receiving, Sales, and Product Master.
- Opens each module as an independent, non-modal window.
- Retains references to open windows to prevent garbage collection.

### Goods Receiving
- Fields: product name, supplier name, quantity, unit (Kg / meter / L / pcs), rate per unit, tax %.
- *Calculate* computes `total = qty * rate + (qty * rate * tax / 100)` and displays it.
- *Submit* validates that name, supplier, quantity, rate, and tax are populated.
- Inserts a row into the `goods_receiving` table; shows a success dialog and clears the form.
- *Clear* resets fields and total.

### Sales
- Fields: customer name, product name, quantity, unit (Kg / meter / pcs), rate per unit, tax %.
- *Calculate* uses the same total formula as Goods Receiving.
- *Submit* validates that product, customer, quantity, rate, and tax are populated.
- Inserts a row into the `sales` table; shows a success dialog and clears the form.
- *Clear* resets fields.

### Product Master
- Fields: product name, category, subcategory, SKU ID, barcode, description, unit (Kg / meter / L), tax %, price.
- *Upload* opens a file dialog for images (`*.png *.xpm *.jpg *.bmp`), stores the selected absolute path, and previews the image scaled to 150x150.
- *Save* requires a product name and a price greater than zero.
- Inserts a row into the `product_master` table; shows a success dialog and clears the form.
- *Clear* resets all fields and the image preview.

### Persistence
- All data is written to `inventory.db` in the current working directory.
- Tables are created automatically (`CREATE TABLE IF NOT EXISTS`) when each module opens.
- Each submit uses a parameterized `INSERT` and commits a short-lived connection.

### Packaging
- `login_main.spec` builds a one-file, windowed (`console=False`) PyInstaller executable named `login_main`.
- `dist/` contains the built `login_main.exe` and a copy of `inventory.db`.

## API / Interfaces

There is no network API. Interfaces are the GUI controllers and the SQLite schema.

**Entry point**
```bash
python login_main.py          # launch the application
```

**Regenerate UI modules** (from Qt Designer `.ui` sources)
```bash
pyside6-uic ui_files/login_form.ui -o login_ui.py
pyside6-uic ui_files/main_menu_form.ui -o main_menu_ui.py
pyside6-uic ui_files/goods_form.ui -o goods_form.py
pyside6-uic ui_files/sales_form.ui -o sales_form.py
pyside6-uic ui_files/product_master.ui -o product_master.py
```

**Build the executable**
```bash
pyinstaller login_main.spec
```

**Public classes**
| Class | File | Base widget |
|---|---|---|
| `LoginApp` | `login_main.py` | `QDialog` |
| `MainMenu` | `menu_form.py` | `QMainWindow` |
| `GoodsForm` | `goods_main.py` | `QWidget` |
| `Sales_Form` | `sales_main.py` | `QWidget` |
| `Product_Form` | `products_main.py` | `QWidget` |

**Database helpers** (`database.py`)
| Function | Creates |
|---|---|
| `create_goods_table()` | `goods_receiving` |
| `create_sales_table()` | `sales` |
| `create_product_table()` | `product_master` |

## Data Models

All tables are created in `inventory.db` via `database.py`.

### `goods_receiving`
| Column | Type | Notes |
|---|---|---|
| id | INTEGER | Primary key, autoincrement |
| product_name | TEXT | |
| supplier_name | TEXT | |
| quantity | INTEGER | |
| unit | TEXT | Default choices: Kg, meter, L, pcs |
| rate_per_unit | REAL | |
| tax | REAL | Percentage |
| total | REAL | Tax-inclusive total |

### `sales`
| Column | Type | Notes |
|---|---|---|
| id | INTEGER | Primary key, autoincrement |
| customer_name | TEXT | |
| product_name | TEXT | |
| quantity | INTEGER | |
| unit | TEXT | Default choices: Kg, meter, pcs |
| rate_per_unit | REAL | |
| tax | REAL | Percentage |
| total | REAL | Tax-inclusive total |

### `product_master`
| Column | Type | Notes |
|---|---|---|
| id | INTEGER | Primary key, autoincrement |
| product_name | TEXT | |
| barcode | TEXT | |
| sku_id | TEXT | |
| category | TEXT | |
| subcategory | TEXT | |
| description | TEXT | |
| image_path | TEXT | Absolute path to selected image |
| tax | REAL | Percentage |
| unit | TEXT | Default choices: Kg, meter, L |
| price | REAL | |

## Configuration

- **Database path:** hardcoded as `inventory.db` (relative to the working directory) in `database.py` and each controller.
- **Credentials:** hardcoded in `login_main.py:18`.
- **No environment variables, config files, or CLI flags.**
- **UI is compiled into Python modules** checked into the repo; `.ui` sources live in `ui_files/`.
- **Build settings:** `login_main.spec` (one-file, windowed, UPX enabled, `inventory.db` listed in `datas`).

## Non-Functional Requirements

- **Offline / no network:** The application must run without internet access; SQLite is the sole runtime data store.
- **Single-user:** Designed for one operator per machine; no concurrency handling.
- **Portability:** Distributed as a standalone Windows `.exe`; the database file travels alongside the app.
- **Responsiveness:** Forms are simple local widgets; no long-running operations.
- **Security:** Authentication is a fixed plaintext username/password check; data is stored unencrypted in SQLite. Appropriate for demo/internship use, not production.
- **Data integrity:** Schema enforced by SQLite table definitions; no foreign keys, constraints beyond the primary key, or transactions spanning modules.

## Known Limitations

- **No read/update/delete UI.** Modules only insert rows; there is no list, search, edit, or delete.
- **No inventory reconciliation.** Goods Receiving and Sales do not affect a shared stock quantity or validate against `product_master`.
- **Weak validation.** Goods Receiving and Sales show a warning for missing fields but continue (no `return`), so incomplete rows can be written. Product Master requires name and price only.
- **`sales_main.py` clear bug.** `pagevanish()` calls `self.ui.total_label`, which does not exist on `Ui_unit_input_2` (the label is `totale_rate_label`), so *Clear* can raise `AttributeError`.
- **Image paths are absolute.** `product_master.image_path` stores the machine-specific path, so images break if files move or the app is used on another machine; images are not bundled.
- **Hardcoded, plaintext credentials.** No hashing, user table, or account management; credentials are visible in source.
- **No schema migration.** `CREATE TABLE IF NOT EXISTS` cannot evolve existing tables when fields change.
- **Generated UI churn.** Editing `.ui` files and re-running `pyside6-uic` overwrites the checked-in UI modules; handwritten changes there are lost.
- **Packaging detail.** `login_main.spec` lists `('inventory.db', ',')` as the data target, using `,` rather than `.` as the destination path.
- **No automated tests, linter, or CI.** No dependency manifest (`requirements.txt` / `pyproject.toml`) is present.
- **Environment mismatch.** The checked-in `dist/login_main.exe` is a Windows build; the source has no platform-specific code but the packaged artifact targets Windows.

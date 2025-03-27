# Welcome to the OdooScan Wiki!

## Overview
OdooScan is a tool designed to scan and analyze Odoo instances for vulnerabilities, misconfigurations, and other security-related issues. This document provides technical insights into the packages used, licensing, and folder architecture.

---

## Packages Used
OdooScan leverages several Python libraries to perform its tasks effectively:
- **Click**: Used for building the command-line interface (CLI) with options and arguments.
- **odoorpc**: A library for interacting with Odoo instances via RPC (Remote Procedure Call).
- **BeautifulSoup**: Used for parsing and extracting data from HTML responses.
- **Requests**: A popular HTTP library for making API calls and fetching web content.
- **JSON**: For handling configuration files and structured data.
- **os**: Provides utilities for interacting with the operating system, such as file paths.

---

## Licenses
OdooScan dependencies adhere to the following licenses:
- **Click**: BSD License.
- **odoorpc**: LGPL License.
- **BeautifulSoup**: MIT License.
- **Requests**: Apache License 2.0.

Please ensure compliance with these licenses when using or distributing OdooScan.

---

## Folder Architecture
The folder structure of OdooScan is organized as follows:

```
odooscan/
├── lib/
│   ├── core/
│   │   ├── odoo_command.py   # Core logic for interacting with Odoo instances.
│   │   ├── odoo_info.py      # Data structure for storing Odoo instance information.
│   │   ├── state.py          # Manages the scan state and Odoo connection.
│   │   ├── logic.py          # Additional logic for scanning and processing.
│   ├── option/
│   │   ├── db_manager.py     # Handles database manager checks.
│   │   ├── enumerate_modules.py # Enumerates installed Odoo modules.
│   │   ├── test_demo_login.py # Tests demo login credentials.
│   ├── __init__.py           # Initialization file for the `lib` package.
├── odooscan.py               # Main entry point for the CLI.
├── data/                     # Contains configuration files (e.g., JSON files for URLs).
```

### Key Components
- **`lib/core/`**: Contains the core logic and data structures for interacting with Odoo.
- **`lib/option/`**: Implements specific scanning options like database manager checks, module enumeration, and demo login tests.
- **`odooscan.py`**: The main script that ties everything together and provides the CLI interface.

---

Feel free to explore the repository and contribute to its development!

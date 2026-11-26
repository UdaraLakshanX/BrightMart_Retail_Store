<div align="center">

# 🛒 BrightMart Retail Store

### A desktop retail management system for products, suppliers, stock receiving, and checkout.

[![Java](https://img.shields.io/badge/Java-20-orange?logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0%2B-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![UI](https://img.shields.io/badge/UI-Java%20Swing-6DB33F)](https://docs.oracle.com/javase/tutorial/uiswing/)
[![Build](https://img.shields.io/badge/Build-Apache%20Ant-A81C7D?logo=apacheant&logoColor=white)](https://ant.apache.org/)

**BrightMart** is a Java Swing application backed by MySQL. It brings everyday store operations into one desktop interface, with a dashboard for sales and low-stock visibility alongside product, supplier, goods-received, and invoice workflows.

</div>

---

## ✨ Features

- **Dashboard** — today's sales, product count, low-stock count, and reorder alerts.
- **Product management** — maintain a product catalogue with item codes, barcodes, categories, prices, stock, and reorder levels.
- **Supplier management** — keep supplier details available for stock purchasing.
- **Goods Received Notes (GRN)** — record supplier deliveries and received stock.
- **Invoices / checkout** — create sales transactions and invoice line items.
- **Sign-in and roles** — user login with Admin and Cashier roles in the sample database.
- **Desktop UI** — Java Swing interface with FlatLaf styling.

## 🧰 Technology

- Java 20
- Java Swing and FlatLaf
- MySQL 8.0+
- MySQL Connector/J
- Apache Ant / NetBeans project setup
- JasperReports and supporting libraries included under `lib/`

## 🚀 Getting started

### Prerequisites

- JDK 20 (the project is configured with Java source and target 20)
- MySQL Server 8.0 or later
- Apache Ant, or Apache NetBeans with Ant support

### 1. Get the project

```bash
git clone https://github.com/UdaraLakshanX/BrightMart_Retail_Store.git
cd BrightMart_Retail_Store
```

### 2. Create and seed the database

The SQL script creates `brightmart_db`, its tables, and sample suppliers, products, and users. Run it against your MySQL server:

```bash
mysql -u root -p < database.sql
```

> **Heads up:** `database.sql` drops and recreates the application's tables before creating them. Do not run it against a database containing data you need to keep.

### 3. Configure the database connection

The application connects to `localhost:3306/brightmart_db` as the MySQL user `root`. Set the password before launching:

```bash
# macOS / Linux
export DB_PASSWORD='your_mysql_password'

# Windows PowerShell
$env:DB_PASSWORD = 'your_mysql_password'
```

Alternatively, pass the Java system property `-Ddb.password=your_mysql_password`. The connection settings (host, port, database name, and username) are currently defined in `src/db/DBConnection.java`; update them there if your local MySQL setup differs. Use a dedicated local development account rather than a privileged database account where possible.

### 4. Build and run

From the project directory, use the included Ant build:

```bash
ant clean jar
ant run
```

You can also open the project in NetBeans and use **Clean and Build** followed by **Run Project**. The project configuration sets `view.Login` as the application entry point and uses the dependencies checked into `lib/`.

## 🔐 Sample login

The seed script inserts these local development accounts:

| Role | Username | Password |
| --- | --- | --- |
| Admin | `admin` | `admin123` |
| Cashier | `cashier` | `cashier123` |

These are example credentials from the seed data, not production credentials. Change or remove them before using the application with real data.

## 🗂️ Project layout

```text
.
├── database.sql        # MySQL schema and sample data
├── build.xml           # Apache Ant build file
├── lib/                # JDBC driver and UI/reporting dependencies
├── nbproject/          # NetBeans project configuration
├── src/
│   ├── db/              # Database connection
│   ├── model/           # Domain models and user session
│   ├── reports/         # Reporting resources
│   ├── view/            # Swing screens and workflows
│   └── assest/          # UI assets (directory name as committed)
└── test/                # Test sources
```

## 🧪 Tests

The repository includes a `test/` source directory. Run the project's configured test target with Ant when tests are present:

```bash
ant test
```

## ⚠️ Development and security notes

- The bundled seed users use simple sample passwords; replace them before any non-demo use.
- Store database credentials outside source control. `DB_PASSWORD` or the `db.password` system property can provide the password at runtime.
- The current JDBC configuration uses a local MySQL connection. Review the connection URL and security settings before adapting it for a networked or production deployment.
- Back up your database before applying schema changes or re-running the seed script.

## 🤝 Contributing

Contributions and suggestions are welcome. For substantial changes, open an issue first to discuss the proposed improvement, then submit a pull request with a concise description and relevant testing notes.

## 📄 License

No license file is currently included. Unless a license is added, the project’s source remains under its default copyright; please contact the repository owner before redistributing or reusing it.

<div align="center">

**Built for simpler day-to-day retail operations.**

</div>

# 🐬 SQLyog Portable Utility Archive for Laragon

[![Database](https://img.shields.io/badge/Database-MySQL-blue?style=flat-square&logo=mysql)](https://www.mysql.com/)
[![Environment](https://img.shields.io/badge/Environment-Laragon-green?style=flat-square)](https://laragon.org/)

A quick-access, lightweight, and portable utility archive of the **SQLyog** client. This repository is curated to streamline local MySQL database management, schema design, and query execution, specifically optimized for seamless integration with the **Laragon** local server environment.

---

## 🚀 Features

* **Zero Installation (Portable):** Just extract and run. No registry bloat or system-wide installation required.
* **Laragon Integration Ready:** Easily drop into Laragon's tool directory for one-click access.
* **Lightweight & Fast:** Highly responsive database client compared to heavy web-based alternatives.
* **All-in-One Management:** Perfect for managing local database schemas, running complex queries, and performing migrations during local development.

---

## ⚙️ How to Setup with Laragon

To integrate this portable SQLyog into your Laragon environment so it launches automatically when you click the **"Database"** button, follow these steps:

### 1. Download/Clone this Repository
Download the archive files or clone this repository directly into your local machine:
```bash
git clone [https://github.com/syfrzkngl/SQLYog-apk.git](https://github.com/syfrzkngl/SQLYog-apk.git)
2. Add to Laragon Tools (Optional but Recommended)Navigate to your Laragon installation folder (usually C:\laragon\bin\).Create a folder named sqlyog if it doesn't exist, or place the extracted executable files inside it.If you want to replace Laragon's default database manager (HeidiSQL/phpMyAdmin):Right-click anywhere on the Laragon UI.Go to Tools > Quick Settings > Database Client.Select SQLyog (or configure the path to point to your SQLyog.exe).3. Connection Settings for LocalhostWhen launching SQLyog to connect to Laragon's default MySQL server, use the following credentials:FieldValueMySQL Hostlocalhost or 127.0.0.1UsernamerootPassword(Leave blank by default)Port3306🛠️ RequirementsOS: Windows 7 / 8 / 10 / 11Local Server: Laragon (with MySQL / MariaDB service running)📄 DisclaimerThis repository serves as a personal/utility archive configuration for local web development purposes. All rights to the SQLyog software belong to its respective owners (Webyog / Idera, Inc.).

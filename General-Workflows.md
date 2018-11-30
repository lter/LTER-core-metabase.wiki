# DBeaver

DBeaver is a database manager. Unlike pgAdmin, the database manager shipped with Postgres, DBeaver lets you add rows without writing any SQL.

## Installation

1. Install Postgres for Windows using the **EnterpriseDB installer**.
2. Install **DBeaver**. 
3. Run DBeaver and connect to your Postgres instance.

## Exclude owner objects from SQL exports

1. In DBeaver, right-click the database and click **Tools > Backup**.
2. Select schemas to include and click **Next**.
3. For Format, choose **Plain**.
4. Place a check next to these boxes:
    1. Do not backup privileges (GRANT/REVOKE)
    2. Discard objects owner
5. Click **Start**.

## Import a database from a SQL export

Use these steps to import a database from a database backup saved as a SQL file, i.e., from a SQL export.

1. Make a new database.
2. Right-click the database and click **Tools > Execute script**.
3. Select the SQL file and click **Start**.
4. You may need to restart DBeaver to see the schemas and tables.

## Import from CSV

1. right-click a table click Import Data.
2. With **CSV** selected, click **Next**.
3. For Input files, in the Source column, click **<none>** to open a file browser.
4. Browse to the CSV file and click **Open**.
5. Click **Next** and preview the data if desired.
6. Click **Next**, **Next**, and **Finish**.
7. Open the table (or refresh the window if the table was already open) to see the data.


# MySQL Lesson 2 — Installing MySQL Server and Workbench

## 1. Learning objectives
By the end of this lesson, you should understand:
- The difference between MySQL Server and MySQL Workbench.
- What a MySQL service does.
- How a client connects to a database server.
- How to verify that MySQL is installed and running.
- How to connect using MySQL Workbench.

## 2. MySQL Server vs MySQL Workbench

### MySQL Server
MySQL Server is the database server software. It accepts database connections, processes SQL statements, manages data, and returns results.

### MySQL Workbench
MySQL Workbench is a graphical client application. It lets you connect to a MySQL Server, write SQL, inspect schemas and tables, and administer the server.

| MySQL Server | MySQL Workbench |
|---|---|
| Runs the database service | Provides a graphical interface |
| Stores and manages database data | Helps users interact with the server |
| Processes SQL statements | Lets users write and execute SQL |
| Can run without Workbench | Needs a database server connection for database operations |

Workbench is not the database server. Installing Workbench alone does not mean that a local MySQL Server is installed.

## 3. Before installation
For a local learning environment, install:
1. MySQL Server.
2. MySQL Workbench.
3. The required MySQL installer or packages for your operating system.

Download installation software from the official MySQL website: https://dev.mysql.com/downloads/

Choose the installer appropriate for your operating system and follow the current official installation instructions. Installer screens and options can change between versions.

## 4. Important configuration concepts

During setup, you may be asked to configure:

- **Port:** The default MySQL TCP port is `3306`. A different port may be selected if it is already in use.
- **Root account:** The administrative account commonly named `root`.
- **Password:** A password used to authenticate the account. Keep it private and do not put it in source control.
- **Windows service / system service:** Allows the MySQL server to run as a background service.
- **Startup setting:** Determines whether the service starts automatically with the operating system.

Do not share your database password in screenshots, code, or chat messages.

## 5. Start and verify the MySQL service

On Windows, open the Services application and look for the MySQL service installed on your machine. Its exact service name can vary by installation.

You can also use Windows PowerShell to inspect services:

```powershell
Get-Service *mysql*
```

If the service is stopped, start it through Services or an appropriately privileged PowerShell session:

```powershell
Start-Service -Name MySQL80
```

`MySQL80` is an example service name. Use the actual name shown on your machine.

## 6. Connect using MySQL Workbench
1. Open MySQL Workbench.
2. Create or select a MySQL connection.
3. Enter the host, port, username, and password for your server.
4. For a local default setup, the host is often `localhost` and the port is often `3306`.
5. Test the connection.
6. Open the connection and create a SQL editor tab.

A successful connection means Workbench can communicate with the configured MySQL Server and authenticate using the supplied account.

## 7. Run your first SQL statements

```sql
SELECT VERSION();
```

This returns the version of the connected MySQL Server.

```sql
SELECT CURRENT_USER();
```

This displays the authenticated MySQL account.

```sql
SHOW DATABASES;
```

This lists databases visible to the current account.

Example result for `SELECT VERSION()` (the actual version depends on your installation):

| VERSION() |
|---|
| 8.0.x |

## 8. Server, client, host, and port
- **Server:** The MySQL process that manages databases.
- **Client:** A program such as Workbench that connects to the server.
- **Host:** The machine or network address where the server runs.
- **Port:** The network endpoint used by the server.
- **Connection:** The communication session between client and server.

When the server and Workbench run on the same computer, `localhost` commonly identifies the local machine.

## 9. Common installation and connection problems

### Problem: Cannot connect to MySQL Server
Check:
1. Is the MySQL service running?
2. Is the hostname correct?
3. Is the port correct?
4. Is the username correct?
5. Is the password correct?
6. Is another program already using the configured port?

### Problem: Access denied
This usually indicates an authentication or account-permission problem. Verify the username and password, and check that the account is permitted to connect from the specified host.

### Problem: Port 3306 is already in use
Another MySQL instance or another application may be using the port. Identify the process before changing configuration. If you configure MySQL to use another port, use that same port in Workbench and application settings.

## 10. Interview questions with answers

**Q1. What is MySQL Server?**  
It is the database server software that stores and manages data and processes SQL statements.

**Q2. What is MySQL Workbench?**  
It is a graphical client used to connect to MySQL Server, execute SQL, and administer databases.

**Q3. Are MySQL Server and Workbench the same?**  
No. Server manages the database; Workbench is a client interface for working with the server.

**Q4. What is the default MySQL port?**  
The default TCP port is `3306`, although an installation can be configured to use another port.

**Q5. What is localhost?**  
It is a hostname that refers to the local computer.

**Q6. What does an Access denied error usually indicate?**  
It generally indicates that authentication failed or the account does not have permission for the requested connection.

**Q7. How can you check the connected MySQL version?**  
Run `SELECT VERSION();`.

## 11. Lesson completion checklist
- [ ] I understand Server vs Workbench.
- [ ] I know the purpose of the MySQL service.
- [ ] I can identify host, port, and username.
- [ ] I can connect through Workbench.
- [ ] I can run `SELECT VERSION()` and `SHOW DATABASES`.

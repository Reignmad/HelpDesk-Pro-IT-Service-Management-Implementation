# Enterprise Help Desk Lab — osTicket

A self-hosted IT Help Desk environment deployed on Ubuntu Linux, demonstrating practical experience with osTicket installation, Linux server configuration, database administration, IT Service Management (ITSM), ticket management, SLA configuration, incident troubleshooting, and technical documentation.

---

## 📌 Project Overview

This project involved deploying and configuring **osTicket**, an open-source help desk ticketing system, on an Ubuntu Linux server.

The objective was to simulate a corporate IT Support environment where users can submit technical issues, support agents can manage and investigate incidents, and tickets can be assigned, prioritised, tracked, and resolved through a structured support process.

The project covers the complete help desk workflow, from initial system deployment and database configuration to ticket submission, troubleshooting, resolution, and closure. It also demonstrates how IT support processes can be organised using departments, Help Topics, Service Level Agreements (SLAs), ticket priorities, and agent permissions.

### Project Objectives
- Install and configure osTicket on Ubuntu Linux.
- Configure the Apache web server and PHP environment.
- Install and configure MariaDB for database management.
- Create a dedicated database and database user for osTicket.
- Configure departments and agent access permissions.
- Implement SLA plans for different incident priorities.
- Configure Help Topics for structured ticket submission and routing.
- Simulate common IT support incidents.
- Practise incident investigation, root-cause analysis, and resolution.
- Document technical configurations and troubleshooting procedures.
- Capture screenshots as evidence of the completed implementation.

---

## 🏗️ System Architecture

The project uses a self-hosted web-based help desk architecture:

```text
                  END USER
                     |
                     |
             Support Centre Portal
                     |
                     |
              Submit IT Ticket
                     |
                     |
              osTicket System
                     |
          +----------+----------+
          |          |          |
          |          |          |
      Departments  Priorities   SLAs
          |          |          |
          +----------+----------+
                     |
                     |
              Support Agent
                     |
                     |
             Incident Investigation
                     |
                     |
             Troubleshooting
                     |
                     |
              Ticket Resolution
                     |
                     |
               Ticket Closure


          UBUNTU LINUX SERVER
                     |
          +----------+----------+
          |                     |
       Apache                 MariaDB
       PHP                  osticket_db
          |                     |
          +----------+----------+
                     |
                osTicket
```

### Technology Stack

| Category | Technology |
| :--- | :--- |
| **Operating System** | Ubuntu Linux |
| **Help Desk Application** | osTicket |
| **Web Server** | Apache |
| **Server-Side Language** | PHP |
| **Database** | MariaDB |
| **Database Management** | MariaDB Shell |
| **Database Encoding** | UTF-8 (`utf8mb4`) |
| **ITSM** | Incident Management and Ticket Lifecycle |
| **Access Management** | Agent Permissions and Department Access |
| **Documentation** | GitHub Markdown |
| **Virtualisation** | Ubuntu Linux Virtual Machine |

---

## 📂 Repository Navigation

This repository is organised as a technical documentation wiki.

| Section | Description |
| :--- | :--- |
| [Project Overview](#-project-overview) | Project purpose and objectives |
| [System Architecture](#-system-architecture) | Overview of the deployed environment |
| [Ubuntu Installation](#1-ubuntu-linux-installation--environment-setup) | Linux server and application deployment |
| [Database Configuration](#2-mariadb-database-installation--configuration) | MariaDB database and user provisioning |
| [osTicket Installation](#3-osticket-installation--configuration) | Web installer and application configuration |
| [Security Hardening](#33-post-installation-security) | Post-installation security measures |
| [SLA Configuration](#4-service-level-agreement-sla-configuration) | Service Level Agreement setup |
| [Department Configuration](#5-department-configuration--agent-access) | Support departments and agent access |
| [Help Topic Configuration](#6-help-topic-configuration--automated-ticket-routing) | Ticket categorisation and routing |
| [Ticket Lifecycle](#7-ticket-lifecycle--help-desk-operations) | End-user and support-agent workflow |
| [Incident Record 001](#8-incident-record-001--hardware-failure) | Hardware troubleshooting |
| [Incident Record 002](#9-incident-record-002--network-connectivity) | Network connectivity troubleshooting |
| [Incident Record 003](#10-incident-record-003--active-directory-account-lockout) | Active Directory account lockout |
| [Screenshots](#11-screenshots--visual-evidence) | Visual evidence of the implementation |
| [Skills Demonstrated](#12-skills--competencies-demonstrated) | Technical skills practised |

---

## 1. Ubuntu Linux Installation & Environment Setup

### 1.1 Operating System Deployment
The osTicket environment was deployed on an Ubuntu Linux virtual machine. Ubuntu was used as the server operating system to host the web application, web server, and database services.

**Components Installed:**
- Ubuntu Linux
- Apache Web Server
- PHP
- Required PHP extensions
- MariaDB Database Server
- osTicket application files

### 1.2 Web Server Configuration
Apache was installed and configured to serve the osTicket application through a web browser. The application files were placed in the web server directory:

```text
/var/www/html/osticket/
```

PHP was configured with the extensions required by osTicket:
- `mysqli`
- `gd`
- `imap`
- `mbstring`
- `xml`

These extensions support application functionality such as database connectivity, image processing, and message handling.

---

## 2. MariaDB Database Installation & Configuration

### 2.1 Database Setup
During the initial deployment, MySQL was tested as the database backend. However, database connectivity with the osTicket PHP environment presented compatibility difficulties. The database setup was subsequently changed to **MariaDB**, which was installed and configured to provide the database service required by osTicket.

### 2.2 Database Security Configuration
The MariaDB security configuration process included:
- Setting up database administrator authentication.
- Removing anonymous database users.
- Disabling remote root login.
- Removing the default test database.
- Creating a dedicated application database.
- Creating a dedicated database user.
- Assigning database permissions.

### 2.3 Database Creation
A dedicated database named `osticket_db` was created for the application using UTF-8 support:

```sql
CREATE DATABASE osticket_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

### 2.4 Application Database User
A separate database account was created for osTicket rather than using the MariaDB `root` account:

```sql
CREATE USER 'osticket_user'@'localhost'
IDENTIFIED BY 'YOUR_DATABASE_PASSWORD';

GRANT ALL PRIVILEGES ON osticket_db.*
TO 'osticket_user'@'localhost';

FLUSH PRIVILEGES;
```

> **Security Note:** The actual database password is intentionally excluded from this repository.

### 2.5 Database Authentication Verification
The database user was tested through the MariaDB command-line client. The authentication test confirmed that the application database user could successfully connect and view the database:

```bash
mariadb -u osticket_user -p
```

After authentication:

```sql
SHOW DATABASES;
```

Expected database visibility included:
```text
information_schema
osticket_db
```

This verified that the database account could authenticate and access the application database.

---

## 3. osTicket Installation & Configuration

### 3.1 Application Deployment
The osTicket application was installed on the Ubuntu Linux server and hosted through Apache. The application was made accessible through a web browser using the osTicket web installation wizard.

The deployment process involved:
1. Preparing the Ubuntu Linux environment.
2. Installing Apache and PHP.
3. Installing the required PHP extensions.
4. Installing and configuring MariaDB.
5. Creating the osTicket database.
6. Creating the dedicated database user.
7. Preparing the osTicket application configuration.
8. Accessing the browser-based installation wizard.
9. Connecting osTicket to the MariaDB database.
10. Completing the application installation and administrator setup.

### 3.2 Configuration File Preparation
The sample osTicket configuration file was copied to create the application configuration file:

```bash
cp /var/www/html/osticket/include/ost-sampleconfig.php \
/var/www/html/osticket/include/ost-config.php
```

Temporary write permissions were applied to allow the installation wizard to configure the application:

```bash
chmod 0666 /var/www/html/osticket/include/ost-config.php
```

The browser-based installer was then used to complete the installation and database configuration.

### 3.3 Post-Installation Security
After completing the installation, the configuration file permissions were restricted:

```bash
chmod 0644 /var/www/html/osticket/include/ost-config.php
```

The installation directory was also removed to prevent the installer from being accessed again:

```bash
rm -rf /var/www/html/osticket/setup/
```

These steps helped reduce unnecessary exposure of the installation and configuration components.

---

## 4. Service Level Agreement (SLA) Configuration

### 4.1 Overview
Service Level Agreements (SLAs) were configured to simulate how an IT support department manages incidents according to their urgency and expected response or resolution timeframe. Three SLA plans were created.

### 4.2 Configured SLA Plans

| SLA Plan | Grace Period | Intended Use |
| :--- | :--- | :--- |
| **SEV-A** | 1 Hour | Critical outages and network connectivity incidents |
| **SEV-B** | 4 Hours | Hardware failures |
| **SEV-C** | 8 Hours | Password resets and general support requests |

#### SEV-A — Critical
- **Grace Period:** 1 Hour
- **Usage:** Used for high-priority incidents that significantly affect connectivity or access to important resources.
- **Example:** Network connectivity problems.

#### SEV-B — High
- **Grace Period:** 4 Hours
- **Usage:** Used for hardware-related incidents that prevent a user from working normally.
- **Example:** Computer display failure.

#### SEV-C — Normal
- **Grace Period:** 8 Hours
- **Usage:** Used for standard support requests and account-related issues.
- **Example:** Password reset requests.

> **Note:** These SLA plans represent the configuration used in this lab. They are simulated service targets, not official industry-wide SLA standards.

---

## 5. Department Configuration & Agent Access

### 5.1 Department Structure
Two support departments were created to simulate a basic corporate IT support structure:

| Department | Purpose |
| :--- | :--- |
| **Support / IT Support** | General IT support and hardware-related incidents |
| **Support / Networking** | Network connectivity and related incidents |

- **IT Support:** The default department responsible for general support requests and hardware troubleshooting.
- **Networking:** A separate department responsible for network-related incidents.

### 5.2 Agent Access
The support agent was configured with extended access across the relevant departments. This allowed the agent to manage tickets assigned to both **IT Support** and **Networking**, demonstrating basic access management and departmental ticket ownership within a help desk environment.

---

## 6. Help Topic Configuration & Automated Ticket Routing

### 6.1 Overview
Help Topics were configured on the osTicket Support Centre portal to organise incoming support requests. Each Help Topic was associated with a department, ticket priority, and SLA plan, allowing incoming tickets to follow a predefined support workflow.

### 6.2 Configured Help Topics

| Help Topic | Assigned Department | Priority | SLA |
| :--- | :--- | :--- | :--- |
| **Hardware Issue** | IT Support | High | SEV-B |
| **Network Connectivity** | Networking | Emergency | SEV-A |
| **Password Reset** | IT Support | Normal | SEV-C |

- **Hardware Issue:** Routes hardware-related incidents to the **IT Support** department (`Priority: High`, `SLA: SEV-B`).
- **Network Connectivity:** Routes connectivity-related incidents to the **Networking** department (`Priority: Emergency`, `SLA: SEV-A`).
- **Password Reset:** Routes account-related support requests to **IT Support** (`Priority: Normal`, `SLA: SEV-C`).

---

## 7. Ticket Lifecycle & Help Desk Operations

### 7.1 End-User Workflow
1. The user accesses the osTicket Support Centre portal and submits a support request.
2. The ticket is categorised using the available Help Topics.
3. The system applies the configured routing, SLA, and priority settings.

### 7.2 Support Agent Workflow
The support agent accesses the agent control panel to manage incoming tickets:
1. Receiving a submitted ticket.
2. Reviewing the user's problem description.
3. Identifying the relevant Help Topic.
4. Checking ticket priority and SLA.
5. Reviewing the incident details.
6. Investigating the reported issue.
7. Recording troubleshooting steps.
8. Adding internal notes where required.
9. Applying a resolution.
10. Updating the ticket status.
11. Closing the resolved ticket.

### 7.3 ITSM Concepts Practised
- Incident logging
- Ticket categorisation
- Ticket prioritisation
- Departmental assignment
- SLA management
- Incident investigation
- Root-cause analysis
- Internal ticket notes
- Resolution documentation
- Ticket closure

---

## 8. Incident Record 001 — Hardware Failure

- **Ticket Number:** `#371646`
- **Assigned Department:** IT Support
- **SLA Applied:** SEV-B — 4 Hours
- **Final Status:** Resolved

### 8.1 Problem Description
A user submitted a ticket under the **Hardware Issue** Help Topic. The reported problem was that the computer powered on, but nothing appeared on the monitor.

### 8.2 Initial Investigation
The following troubleshooting steps were performed:
1. Verified that the computer was receiving power.
2. Confirmed that the computer powered on.
3. Checked the physical connection between the monitor and computer.
4. Attempted to reseat the existing HDMI cable.
5. Tested the display using a known working HDMI cable.

### 8.3 Root Cause
The investigation identified a faulty HDMI cable that prevented the video signal from reaching the monitor.

### 8.4 Resolution
The faulty HDMI cable was replaced with a working cable.

### 8.5 Verification
The display output was restored. The user confirmed that the monitor was functioning and that they could successfully access Windows.

### 8.6 Ticket Closure
Internal notes were added to the osTicket ticket thread, and the ticket was marked as resolved and closed by the support agent.

**Skills Demonstrated:** Hardware troubleshooting, physical connectivity checks, fault isolation, root-cause identification, incident documentation, resolution verification, ticket management.

---

## 9. Incident Record 002 — Network Connectivity

- **Ticket Number:** `#727877`
- **Assigned Department:** Networking
- **SLA Applied:** SEV-A — 1 Hour
- **Final Status:** Resolved

### 9.1 Problem Description
A user reported that their browser displayed a network connectivity warning and that they could not access the shared network folder (`\\fileserver\shared`). The network icon displayed a warning indicator.

### 9.2 Initial Investigation
The workstation's network configuration was inspected using:

```cmd
ipconfig /all
```

The investigation identified an APIPA address (`169.254.x.x`), indicating that the workstation had not obtained a valid DHCP-assigned IPv4 address. A physical inspection also identified that the network link light on the wall jack was off.

### 9.3 Root Cause
The Ethernet patch cable was loose at the wall network port, interrupting the physical network connection and preventing the workstation from obtaining a valid DHCP lease.

### 9.4 Resolution
The Ethernet cable was firmly reconnected to the wall port, and the workstation's IP configuration was refreshed:

```cmd
ipconfig /release
ipconfig /renew
```

### 9.5 Verification
The following checks were performed:
- Confirmed that the workstation received a valid `192.168.1.x` IPv4 address.
- Tested connectivity to the default gateway.
- Verified DNS resolution.
- Confirmed access to the shared network folder.

### 9.6 Ticket Closure
The troubleshooting process and resolution were documented in the ticket's internal notes, and the ticket was marked as resolved.

**Skills Demonstrated:** Network troubleshooting, TCP/IP fundamentals, IPv4 addressing, APIPA identification, DHCP troubleshooting, physical network connectivity, gateway connectivity testing, DNS verification, incident documentation.

---

## 10. Incident Record 003 — Active Directory Account Lockout

- **Ticket Number:** `#522180`
- **Assigned Department:** IT Support
- **SLA Applied:** SEV-C — 8 Hours
- **Final Status:** Resolved

### 10.1 Problem Description
A user reported that their Windows account had been locked after multiple unsuccessful password attempts and requested assistance with unlocking the account and resetting their temporary password.

### 10.2 Initial Investigation
The following steps were performed:
1. Verified the user's identity using the simulated support verification process.
2. Accessed Active Directory Users and Computers (ADUC) on the domain controller.
3. Located the affected user account.
4. Confirmed that the account lockout status had been triggered.

### 10.3 Root Cause
The account lockout threshold had been triggered following multiple consecutive unsuccessful password attempts.

### 10.4 Resolution
The account was unlocked through Active Directory Users and Computers. A temporary password was issued, and **User must change password at next logon** was enabled so the user would establish a new password when signing in.

### 10.5 Verification
The user successfully signed in, changed the temporary password, and regained access to their Windows desktop.

### 10.6 Ticket Closure
The resolution was documented in the osTicket ticket thread, and the ticket was marked as resolved and closed.

**Skills Demonstrated:** Active Directory Users and Computers, user account administration, account lockout troubleshooting, password reset procedures, identity verification concepts, access management, incident documentation.

> **Note:** The Active Directory account administration was practised using a separate Active Directory lab environment. This project documents the help desk ticket workflow and the associated troubleshooting scenario; it does not claim that osTicket was directly integrated with Active Directory.

---

## 11. Screenshots & Visual Evidence

The following screenshots provide visual evidence of the osTicket deployment, configuration, and ticket management activities. All screenshots are stored in the repository's `screenshots/` directory.

### 11.1 Initial Dashboard
Evidence of the osTicket agent dashboard.

![Initial Ticket Dashboard](screenshots/01_ticket_dashboard_initial.png)

### 11.2 SLA Configuration
Evidence of creating and configuring SLA plans.

![Add SLA Plan](screenshots/02_add_sla_plan.png)
![SLA Plans List](screenshots/03_sla_plans_list.png)

### 11.3 Department Configuration
Evidence of department creation and configuration.

![Add Department](screenshots/04_add_department.png)
![Departments List](screenshots/05_departments_list.png)

### 11.4 Agent Permissions
Evidence of agent department access configuration.

![Agent Extended Access](screenshots/06_agent_extended_access.png)

### 11.5 Help Topic Configuration
Evidence of Help Topic creation and ticket routing configuration.

![Add Help Topic](screenshots/07_add_help_topic.png)
![Help Topic Routing](screenshots/08_help_topic_routing.png)
![Help Topics List](screenshots/09_help_topics_list.png)

### 11.6 End-User Support Centre
Evidence of the user-facing support portal and ticket submission process.

![Support Center Portal](screenshots/10_support_center_portal.png)
![Open New Ticket User Side](screenshots/11_open_new_ticket_user_side.png)
![Ticket Created Confirmation](screenshots/12_ticket_created_confirmation.png)

### 11.7 Agent Ticket Management
Evidence of incoming ticket management and resolution.

![Agent Ticket Queue](screenshots/13_agent_ticket_queue.png)
![Ticket Resolved Thread](screenshots/14_ticket_resolved_thread.png)

### 11.8 Network Incident
Evidence of network incident submission, investigation, and resolution.

![Network Ticket Submission](screenshots/15_network_ticket_submission.png)
![Network Ticket Internal Notes](screenshots/16_network_ticket_internal_notes.png)
![Network Ticket Resolved Thread](screenshots/17_network_ticket_resolved_thread.png)

### 11.9 Active Directory Incident
Evidence of the account lockout support scenario and ticket resolution.

![AD Lockout Ticket Resolved](screenshots/18_ad_lockout_ticket_resolved.png)

### 11.10 Closed Tickets
Evidence of completed tickets in the closed ticket queue.

![Closed Tickets Queue](screenshots/19_closed_tickets_queue.png)

---

## 12. Skills & Competencies Demonstrated

| Category | Skills Demonstrated |
| :--- | :--- |
| **Linux Administration** | Ubuntu Linux installation and server environment configuration |
| **Web Server Administration** | Apache configuration |
| **Application Deployment** | osTicket installation and configuration |
| **Database Administration** | MariaDB installation, database creation, and user permissions |
| **PHP Environment** | PHP extension verification |
| **IT Service Management** | ITSM fundamentals and incident management |
| **Help Desk Operations** | Ticket creation, triage, assignment, and closure |
| **SLA Management** | Configuring priority-based SLA plans |
| **Access Management** | Departmental agent permissions |
| **Networking** | IPv4, APIPA, DHCP, DNS, and connectivity troubleshooting |
| **Windows Administration** | Active Directory account management in a separate lab environment |
| **Troubleshooting** | Structured investigation and root-cause analysis |
| **Documentation** | Technical documentation and incident records |
| **Security** | Database account separation and post-installation hardening |

---

## 13. Project Outcomes

The project resulted in a functioning self-hosted osTicket help desk environment deployed on Ubuntu Linux. The completed implementation covered:
- Ubuntu Linux server preparation, Apache/PHP setup, and MariaDB database configuration.
- Dedicated database and application user creation with post-installation security hardening.
- Department creation (`IT Support`, `Networking`), agent extended access, three SLA plans (`SEV-A`, `SEV-B`, `SEV-C`), and three Help Topics with automated priority routing.
- Full end-to-end ticket simulation covering hardware failure (`#371646`), network connectivity (`#727877`), and Active Directory account lockout (`#522180`), complete with root-cause documentation and visual screenshot evidence.

---

## 14. Key Takeaways

Through this project, I gained practical experience deploying a web-based help desk system on a Linux server and configuring the supporting database environment. I also developed a stronger understanding of how IT support teams organise incoming incidents, assign responsibilities, manage priorities, work within service targets, and document resolutions:

```text
Identify the problem → Investigate → Determine the root cause → Apply a resolution → Verify the result → Document and close the ticket
```

This project forms part of my practical IT infrastructure and support portfolio.

---

## 👨‍💻 Author

**Oabusa Madubung**  
IT Graduate | IT Support | Service Desk | IT Infrastructure  
GitHub: [Reignmad](https://github.com/Reignmad)

---

## 📄 Disclaimer

This is an independently developed educational home lab created for practical learning and portfolio demonstration. The environment simulates selected corporate IT Support processes. The incidents, users, ticket numbers, departments, and service targets are part of the lab scenarios and should not be interpreted as records from a real company's production help desk.

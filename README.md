# Enterprise RBAC & Privilege Management Automation for Linux Servers

**Ansible-Based Centralized Linux User, Group, Permission and Privilege Management**

<p align="center">

**Brainware University**<br>
Department of Cyber Science & Technology<br>
B.Sc. (H) Advanced Networking & Cyber Security

**Group 6 | Academic Project | 2026**

</p>

---

## 1. Project Overview

The **Enterprise RBAC & Privilege Management Automation for Linux Servers** project aims to implement a centralized, automated access-control system for Linux server environments using Ansible.

The system manages departmental user accounts, Linux groups, directory permissions, Access Control Lists (ACLs), shared storage access and restricted sudo privileges across three managed RHEL 9 servers.

An administrator operates from a centralized Ansible Control Node and applies access policies to the Finance, Human Resources (HR) and Information Technology (IT) servers.

The primary goal is to enforce the principle of **Least Privilege**, ensuring that employees can access only the resources and administrative operations required by their responsibilities.

### Project Information

| Attribute            | Details                                                             |
| -------------------- | ------------------------------------------------------------------- |
| Project Title        | Enterprise RBAC & Privilege Management Automation for Linux Servers |
| Project Group        | Group 6                                                             |
| University           | Brainware University                                                |
| Department           | Cyber Science & Technology                                          |
| Programme            | B.Sc. (H) Advanced Networking & Cyber Security                      |
| Automation Tool      | Ansible                                                             |
| Operating System     | Red Hat Enterprise Linux 9                                          |
| Virtualization       | VMware Workstation                                                  |
| Configuration Format | YAML                                                                |
| Communication        | SSH                                                                 |
| Team Members         | Arijit Ghosh, Nilav Roy, Shusmita Pal                               |

---

## 2. Problem Statement

Managing Linux user accounts and permissions manually across multiple departmental servers can lead to inconsistent configurations, unauthorized access, excessive privileges and security vulnerabilities.

Traditional manual administration also makes employee onboarding, department transfers and account deactivation more difficult to manage consistently.

This project addresses these challenges through centralized Ansible automation.

The administrator defines access policies centrally and uses Ansible playbooks to configure users, groups, directory permissions, ACLs and sudo privileges across the managed Linux servers.

## 3. Project Objectives

- Implement Role-Based Access Control (RBAC) for Finance, HR and IT departments.
- Automate Linux user and group management.
- Apply department-specific directory permissions.
- Implement read-only cross-department file access where authorized.
- Configure restricted sudo privileges based on administrative responsibilities.
- Automate shared storage configuration using NFS.
- Enforce the principle of Least Privilege.
- Verify authorized and unauthorized access.
- Maintain consistent configurations through repeatable Ansible playbooks.
- Reduce manual administration and configuration errors.

---

## 4. System Architecture

### 4.1 Infrastructure Overview
The enterprise automation architecture separates management, execution, infrastructure, security controls, and compliance validation into five distinct architectural layers.

### 4.2 Four-VM Architecture
The target implementation consists of four Red Hat Enterprise Linux 9 (RHEL 9) virtual machines hosted on VMware Workstation communicating over a dedicated VMware NAT network (`VMnet8`):

| Node | Hostname | Role | IP Address (Lab Network) | Operating System |
| :--- | :--- | :--- | :--- | :--- |
| **VM 1** | `ansible-controller` | Centralized Ansible Control Node | `192.168.56.10` | RHEL 9 |
| **VM 2** | `finance-server` | Finance Managed Node & NFS Host | `192.168.56.11` | RHEL 9 |
| **VM 3** | `hr-server` | HR Managed Node & NFS Host | `192.168.56.12` | RHEL 9 |
| **VM 4** | `it-server` | IT Managed Node & Restricted Sudo | `192.168.56.13` | RHEL 9 |

*Note: IP addresses are illustrative of the lab NAT addressing scheme. Adjust according to local VMware subnet assignments.*

### 4.3 Department Access Control Matrix

| User Department | Finance Data (`/srv/finance`) | HR Data (`/srv/hr`) | IT Data (`/srv/it`) |
| :--- | :--- | :--- | :--- |
| **Finance** | **Read / Write** | Denied | Denied |
| **HR** | **Read Only** (via NFS / ACL) | **Read / Write** | Denied |
| **IT** | **Read Only** (via NFS / ACL) | **Read Only** (via NFS / ACL) | **Read / Write** |

### 4.4 Advanced Enterprise Architecture Diagram

The following 5-layer enterprise architectural diagram details the centralized management, automated configuration pipeline, multi-node infrastructure, security controls, and auditing framework:

```mermaid
flowchart TB
    ADMIN["SYSTEM ADMINISTRATOR"]

    subgraph L1["LAYER 1 — CENTRALIZED MANAGEMENT & CONTROL"]
        subgraph CTRL_NODE["VM 1 — ANSIBLE CONTROL NODE (RHEL 9)"]
            AC["Ansible Controller<br/>RHEL 9 Core"]
            INV["Inventory<br/>hosts.ini"]
            GV["Group Variables<br/>Department Policies"]
            PB["Ansible Playbooks<br/>& Reusable Roles"]
            SSH_MGR["SSH Connection Manager<br/>Passwordless Key Auth"]
            AC --> INV
            AC --> GV
            AC --> PB
            INV --> SSH_MGR
            GV --> SSH_MGR
            PB --> SSH_MGR
        end
    end

    subgraph L2["LAYER 2 — MANAGED SERVER INFRASTRUCTURE"]
        subgraph FIN_VM["VM 2 — FINANCE SERVER"]
            FU["Finance Users<br/>fin_user1 · fin_user2"]
            FG["Linux Group: finance"]
            FD["/srv/finance<br/>Finance ACL Policy"]
            FNFS["NFS Export<br/>Read-Only to HR & IT"]
            FU --> FG
            FG --> FD
            FD --> FNFS
        end

        subgraph HR_VM["VM 3 — HR SERVER"]
            HU["HR Users<br/>hr_user1 · hr_user2"]
            HG["Linux Group: hr"]
            HD["/srv/hr<br/>HR ACL Policy"]
            HNFS["NFS Export<br/>Read-Only to IT"]
            FNFS_M["Finance NFS Mount<br/>Read-Only"]
            HU --> HG
            HG --> HD
            HD --> HNFS
        end

        subgraph IT_VM["VM 4 — IT SERVER"]
            IU["IT Users<br/>it_user1 · it_user2"]
            IG["Linux Group: it"]
            ID["/srv/it<br/>IT ACL Policy"]
            FIN_M["Finance NFS Mount<br/>Read-Only"]
            HR_M["HR NFS Mount<br/>Read-Only"]
            SUDO_POL["Restricted Sudoers<br/>Command Allowlist"]
            IU --> IG
            IG --> ID
            IU --> SUDO_POL
        end
    end

    subgraph L3["LAYER 3 — SECURITY & ACCESS CONTROL"]
        SEC_RBAC["Role-Based Access Control (RBAC)"]
        SEC_ACL["POSIX Permissions & Fine-Grained ACL"]
        SEC_NFS["NFS Export Restrictions & root_squash"]
        SEC_SUDO["Least-Privilege Sudo Policy (/etc/sudoers.d/)"]
        SEC_FW["FirewallD & SSH Hardening"]
        SEC_UID["Consistent UID / GID Mapping Across Nodes"]
    end

    subgraph L4["LAYER 4 — AUDIT, MONITORING & VALIDATION"]
        LOGS["System & Authentication Logs (/var/log)"]
        T_ACCESS["Access Control Tests (Allowed vs. Denied)"]
        T_ANSIBLE["Ansible Verification Tasks (verify_rbac.yml)"]
        T_IDEM["Idempotence Testing & Drift Prevention"]
        REP["Security Audit Report & Compliance Status"]
        LOGS --> REP
        T_ACCESS --> REP
        T_ANSIBLE --> REP
        T_IDEM --> REP
    end

    OUTCOME["PROJECT OUTCOME<br/>✔ Centralized Automation &nbsp;|&nbsp; ✔ Department Isolation<br/>✔ Controlled Data Sharing &nbsp;|&nbsp; ✔ Least Privilege Enforcement"]

    ADMIN -->|"Manage Infrastructure"| AC

    SSH_MGR -->|"SSH / Ansible"| FIN_VM
    SSH_MGR -->|"SSH / Ansible"| HR_VM
    SSH_MGR -->|"SSH / Ansible"| IT_VM

    FNFS -->|"NFS Read-Only"| FNFS_M
    FNFS -->|"NFS Read-Only"| FIN_M
    HNFS -->|"NFS Read-Only"| HR_M

    L3 -.-> L2
    L2 --> L4
    REP --> OUTCOME

    classDef control fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px
    classDef finance fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px
    classDef hr fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px
    classDef it fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:2px
    classDef security fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:2px
    classDef monitoring fill:#E0E7FF,stroke:#4F46E5,color:#312E81,stroke-width:2px
    classDef outcome fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:3px

    class AC,INV,GV,PB,SSH_MGR control
    class FU,FG,FD,FNFS finance
    class HU,HG,HD,HNFS,FNFS_M hr
    class IU,IG,ID,FIN_M,HR_M,SUDO_POL it
    class SEC_RBAC,SEC_ACL,SEC_NFS,SEC_SUDO,SEC_FW,SEC_UID security
    class LOGS,T_ACCESS,T_ANSIBLE,T_IDEM,REP monitoring
    class OUTCOME outcome
```

### 4.5 Automation Workflow
1. **Policy Definition:** The administrator defines host inventories, group variables, and declarative playbooks on the Ansible Control Node.
2. **Secure Communication:** Ansible establishes SSH passwordless connections to managed nodes.
3. **Identity Provisioning:** Playbooks automate creation of consistent system users, groups, and synchronized UIDs/GIDs.
4. **Filesystem Hardening:** Departmental directories are created with baseline POSIX permissions (`0770`) and POSIX ACLs.
5. **NFS Cross-Sharing:** NFS exports publish read-only shares (`/srv/finance` to HR and IT, `/srv/hr` to IT) with `root_squash` enabled.
6. **Privilege Hardening:** Dynamic Jinja2 templates configure `/etc/sudoers.d/` on the IT server with explicit command allowlists.
7. **Automated Verification:** `verify_rbac.yml` executes positive and negative security tests to validate policy enforcement.

### 4.6 NFS Data Sharing Architecture
- **Export Security:** Exports restricted strictly to designated managed node IP addresses over `VMnet8`.
- **Integrity Protection:** Remote mounts are restricted to `ro` (read-only) options, preventing cross-department modifications.
- **Root Squashing:** `root_squash` prevents remote root users from escalating privileges over NFS.

### 4.7 Security Enforcement Mechanism
- **Separation of Duties:** Separation of administrative sudo privileges from operational file access.
- **POSIX ACL Inheritance:** Default ACL rules guarantee that newly created files inherit restricted departmental permissions.
- **Least Privilege (PoLP):** IT personnel can restart verified services and inspect logs without arbitrary root shell access (`!/bin/su`, `!/bin/bash`).

### 4.8 Monitoring and Verification
- **Automated Validation:** Playbook-driven tests systematically verify that unauthorized accesses are denied and authorized accesses succeed.
- **Audit Trails:** Centralized command logging and journalctl monitoring maintain tamper-resistant logs.
- **Idempotence Verification:** Re-executing playbooks confirms zero unexpected configuration drift.

> **Important:** This represents the enterprise target architecture. NFS exports, mounts, ACL inheritance, UID/GID mapping, and firewall rules are verified and validated across the virtual environment during deployment.

---

## 5. Departmental Access Control Policy

The system implements the following access policy.

| Department | Finance Data | HR Data      | IT Data      |
| ---------- | ------------ | ------------ | ------------ |
| Finance    | Read + Write | Denied       | Denied       |
| HR         | Read Only    | Read + Write | Denied       |
| IT         | Read Only    | Read Only    | Read + Write |

### 5.1 Finance Department

- Can read, create and modify files in `/srv/finance`.
- Cannot access HR departmental files.
- Cannot access IT departmental files.
- Does not receive sudo privileges.

### 5.2 Human Resources Department

- Can read, create and modify files in `/srv/hr`.
- Can read Finance departmental files.
- Cannot modify or delete Finance files.
- Cannot access IT departmental files.
- Does not receive sudo privileges.

### 5.3 Information Technology Department

- Can read, create and modify files in `/srv/it`.
- Can read Finance departmental files.
- Can read HR departmental files.
- Cannot modify or delete Finance or HR files.
- Can execute only explicitly approved sudo commands.
- Does not receive unrestricted root access.

---

## 6. Linux User and Group Management

The system uses Linux groups to represent departmental roles.

| Department | Linux Group | Example Users        |
| ---------- | ----------- | -------------------- |
| Finance    | finance     | fin_user1, fin_user2 |
| HR         | hr          | hr_user1, hr_user2   |
| IT         | it          | it_user1, it_user2   |

User accounts will be provisioned and managed using Ansible.

Departmental group membership and administrative privileges are maintained separately.

For cross-server NFS access, compatible numeric UID and GID mappings must be maintained across participating systems.

---

## 7. Directory and Permission Management

The following departmental directories are proposed:

```
/srv/
├── finance/
├── hr/
└── it/
```

### Permission Management Technologies

- Linux file ownership
- Linux groups
- chmod
- chown
- setfacl
- getfacl
- Default ACLs
- NFS exports and client mounts

Linux ACLs will be used to implement fine-grained cross-department read-only permissions.

NFS will make authorized departmental directories available to other managed nodes.

### Security Considerations

- Finance and HR shared data must remain read-only for authorized external departments.
- NFS exports must be restricted to the intended managed-node addresses.
- Root squashing and appropriate export restrictions should be enabled.
- SELinux should remain in enforcing mode.
- Directory permissions must not be weakened using `chmod 777`.

---

## 8. Restricted Sudo Management

Administrative privileges are managed separately from departmental membership.

| Department               | Sudo Access                            |
| ------------------------ | -------------------------------------- |
| Finance                  | No sudo                                |
| HR                       | No sudo                                |
| IT                       | Approved commands only                 |
| Authorized Administrator | Full administrative access as required |

Example categories of approved IT commands:

- Checking specified system services.
- Restarting explicitly authorized services.
- Viewing relevant service logs.
- Checking disk usage.
- Checking system service status.

The exact command allowlist will be defined by the administrator and implemented using sudoers configuration.

All sudoers changes must be validated using `visudo`.

Unrestricted root shells and broad administrative privileges must not be granted to ordinary departmental users.

---

## 9. Technology Stack

| Technology                 | Purpose                                  |
| -------------------------- | ---------------------------------------- |
| Red Hat Enterprise Linux 9 | Managed Linux operating system           |
| Ansible                    | Centralized configuration automation     |
| YAML                       | Playbook and variable definitions        |
| VMware Workstation         | Virtual machine environment              |
| SSH                        | Secure remote administration             |
| Linux Users and Groups     | Departmental identity management         |
| Linux ACL                  | Fine-grained file access control         |
| NFS                        | Cross-server shared directory access     |
| Sudoers                    | Restricted administrative privileges     |
| Bash                       | Verification and testing scripts         |
| Git and GitHub             | Source code management and documentation |

---

## 10. Project Directory Structure

```
GROUP6-RBAC/
│
├── ansible.cfg
│
├── inventory/
│   └── hosts.ini
│
├── group_vars/
│   └── all.yml
│
├── playbooks/
│   ├── main.yml
│   ├── users.yml
│   ├── permissions.yml
│   ├── nfs.yml
│   ├── sudo.yml
│   └── verification.yml
│
├── roles/
│   ├── common/
│   ├── user_management/
│   ├── department_rbac/
│   ├── acl_management/
│   ├── nfs_server/
│   ├── nfs_client/
│   ├── sudo_management/
│   └── security_audit/
│
├── templates/
│   ├── exports.j2
│   └── sudoers.j2
│
├── tests/
│   ├── test_finance.sh
│   ├── test_hr.sh
│   └── test_it.sh
│
├── screenshots/
│
├── documentation/
│
├── README.md
│
└── LICENSE
```

This is the proposed repository structure. Files and roles will be added as implementation progresses.

---

## 11. Installation and Configuration

### Prerequisites

- VMware Workstation.
- Four RHEL 9 virtual machines.
- Ansible installed on the Control Node.
- SSH connectivity from the Control Node to all Managed Nodes.
- Python 3 available on Managed Nodes.
- Sufficient privileges for Ansible privilege escalation.
- A shared private network between the virtual machines.

### Step 1: Clone the Repository

```bash
git clone https://github.com/arijitghosh8768-arch/ansible-rbac-automation.git
cd ansible-rbac-automation
```

### Step 2: Verify Ansible

On the Control Node:

```bash
ansible --version
```

### Step 3: Configure Inventory

Edit:

```bash
nano inventory/hosts.ini
```

Example:

```ini
[finance]
finance-server ansible_host=FINANCE_IP

[hr]
hr-server ansible_host=HR_IP

[it]
it-server ansible_host=IT_IP

[managed:children]
finance
hr
it
```

Replace the placeholder addresses with the actual managed-node IP addresses.

### Step 4: Verify SSH Connectivity

```bash
ssh USERNAME@FINANCE_IP
ssh USERNAME@HR_IP
ssh USERNAME@IT_IP
```

### Step 5: Test Ansible Connectivity

```bash
ansible managed -i inventory/hosts.ini -m ping
```

### Step 6: Execute the Main Playbook

After implementation and configuration:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/main.yml
```

### Step 7: Run Verification

```bash
ansible-playbook -i inventory/hosts.ini playbooks/verification.yml
```

**Important:** The commands above describe the intended workflow. Execute them only after the corresponding inventory and playbooks have been created and configured.

---

## 12. Security Testing and Validation

The project will be tested using actual departmental Linux user accounts.

| Test Case                              | Expected Result |
| -------------------------------------- | --------------- |
| Finance writes Finance files           | Allowed         |
| Finance accesses HR files              | Denied          |
| Finance accesses IT files              | Denied          |
| HR writes HR files                     | Allowed         |
| HR reads Finance files                 | Allowed         |
| HR modifies Finance files              | Denied          |
| HR accesses IT files                   | Denied          |
| IT writes IT files                     | Allowed         |
| IT reads Finance files                 | Allowed         |
| IT reads HR files                      | Allowed         |
| IT modifies Finance files              | Denied          |
| IT modifies HR files                   | Denied          |
| Finance executes sudo                  | Denied          |
| HR executes sudo                       | Denied          |
| IT executes approved sudo commands     | Allowed         |
| IT executes unauthorized sudo commands | Denied          |

### Additional Verification

- User account provisioning.
- Linux group membership.
- Directory ownership.
- ACL verification using `getfacl`.
- NFS export and mount verification.
- Sudo privileges using `sudo -l`.
- SELinux status.
- SSH connectivity.
- Ansible playbook idempotence.

Test results must be recorded from actual execution. Expected outcomes must not be presented as completed test results.

---

## 13. Security Principles

The implementation follows these security principles:

1. **Least Privilege:** Users receive only the permissions needed for their work.
2. **Role-Based Access Control:** Department groups represent organizational roles.
3. **Separation of Duties:** Department access and administrative privileges are managed independently.
4. **Default Denial:** Unauthorized departmental access is not permitted.
5. **Secure Automation:** SSH-based Ansible communication is used for remote management.
6. **Controlled Privilege Escalation:** Sudo privileges are explicitly restricted.
7. **Repeatability:** Ansible applies a consistent desired configuration.
8. **Auditability:** Configuration and access tests provide verifiable evidence.

---

## 14. Team Responsibilities

| Team Member  | Primary Responsibility                                        |
| ------------ | ------------------------------------------------------------- |
| Arijit Ghosh | Ansible Controller, Inventory, Finance Module and Integration |
| Nilav Roy    | HR Module and NFS Configuration                               |
| Shusmita Pal | IT Module, Restricted Sudo and Security Testing               |
| All Members  | Integration, Documentation, Testing and Presentation          |

All team members are responsible for understanding the complete project architecture and implementation.

---

## 15. Expected Outcomes

The completed system is intended to:

- Automate departmental Linux account management.
- Apply consistent departmental access policies.
- Prevent unauthorized cross-department modifications.
- Enable approved read-only departmental data sharing.
- Restrict administrative commands.
- Reduce manual configuration effort.
- Improve access-control consistency across managed Linux servers.
- Provide repeatable and verifiable security configuration.

These are project objectives and expected outcomes, not claims of completed testing.

---

## 16. Future Enhancements

Possible future improvements include:

- Centralized identity management using LDAP or FreeIPA.
- Kerberos-based authentication for shared storage.
- Centralized logging and audit monitoring.
- Automated employee onboarding and offboarding workflows.
- Access-policy change reporting.
- Integration with security monitoring platforms.
- Automated compliance verification.

---

## 17. Limitations

- The project is designed as a controlled academic RHEL 9 lab.
- NFS and UID/GID-based access require careful identity and network configuration.
- The lab's NAT network is not a production enterprise network.
- Root and unrestricted administrative accounts can bypass ordinary Linux file permissions.
- The effectiveness of the project depends on correct Ansible configuration and successful verification.
- The project does not replace a complete enterprise identity-management or security-monitoring platform.

---

## 18. Project Status

**Current status: Planned / In Progress**

| Component                  | Status                                 |
| -------------------------- | ---------------------------------------- |
| Four-VM Architecture       | Planned                                |
| VMware NAT Networking      | Pending Verification                   |
| Ansible Controller         | Existing Installation – To Be Verified |
| SSH Connectivity           | Pending Verification                   |
| User and Group Automation  | Pending                                |
| ACL Configuration          | Pending                                |
| NFS Configuration          | Pending                                |
| Restricted Sudo Management | Pending                                |
| Security Testing           | Pending                                |
| Documentation              | In Progress                            |

Update this table as implementation is completed and verified.

---

## 19. References

- Brainware University, Department of Cyber Science & Technology – Group 6 Ansible Project Assignment.
- Red Hat Enterprise Linux 9 Documentation.
- Ansible Documentation: [https://docs.ansible.com/](https://docs.ansible.com/)
- Red Hat Documentation: [https://docs.redhat.com/](https://docs.redhat.com/)
- Linux Manual Pages: `chmod`, `chown`, `setfacl`, `getfacl`, `sudoers`, `exports`, `mount`.

---

## 20. Acknowledgement

This project is developed as part of the academic work of the Department of Cyber Science & Technology, Brainware University.

The project focuses on practical Linux system administration, cybersecurity principles, automation and access-control implementation using Ansible.

**Project Group:** Group 6<br>
**Team Members:** Arijit Ghosh, Nilav Roy and Shusmita Pal<br>
**Academic Year:** 2026

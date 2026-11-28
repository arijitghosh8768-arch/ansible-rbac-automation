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

The proposed architecture consists of four RHEL 9 virtual machines running on VMware Workstation.

### 4.1 Virtual Machine Configuration

| Node | Hostname           | Role                 | Operating System |
| ---- | ------------------ | -------------------- | ---------------- |
| VM 1 | ansible-controller | Ansible Control Node | RHEL 9           |
| VM 2 | finance-server     | Finance Managed Node | RHEL 9           |
| VM 3 | hr-server          | HR Managed Node      | RHEL 9           |
| VM 4 | it-server          | IT Managed Node      | RHEL 9           |

### 4.2 Network Architecture

All four virtual machines communicate through a common VMware NAT network (VMnet8).

Example IP addressing plan:

| Machine            | Example IP Address |
| ------------------ | ------------------ |
| Ansible Controller | 192.168.56.10      |
| Finance Server     | 192.168.56.11      |
| HR Server          | 192.168.56.12      |
| IT Server          | 192.168.56.13      |

**Note:** These are illustrative addresses. Replace them with the actual addresses assigned to your VMware network.

### 4.3 Architecture Workflow

1. The administrator defines the access policy on the Ansible Controller.
2. Ansible reads the inventory, variables and playbooks.
3. The Controller connects to the managed servers using SSH.
4. Ansible creates or updates Linux users and groups.
5. Directory ownership and permissions are configured.
6. ACL rules enforce department-specific read and write permissions.
7. NFS provides authorized read-only access to shared departmental data.
8. Sudo policies restrict administrative commands.
9. Verification tasks check the resulting configuration.

### 4.4 Detailed System Architecture Diagram

The following diagram illustrates the complete four-node architecture, highlighting centralized security controls, departmental managed server infrastructure, Ansible SSH automation flow, POSIX ACLs, NFS data sharing, and security audit verification.

```mermaid
flowchart TB
    ADMIN["System Administrator"]

    subgraph CONTROL["VM 1 — ANSIBLE CONTROL NODE"]
        C["Ansible Controller<br/>RHEL 9"]
        INV["Inventory & Group Variables"]
        PLAY["Playbooks & Ansible Roles"]
        SSH["SSH Automation"]
        C --> INV
        C --> PLAY
        INV --> SSH
        PLAY --> SSH
    end

    subgraph MANAGED["MANAGED SERVER INFRASTRUCTURE — RHEL 9"]
        subgraph FIN["VM 2 — FINANCE SERVER"]
            FU["Finance Users"]
            FG["finance group"]
            FD["/srv/finance<br/><b>Finance: Read / Write</b>"]
            FU --> FG
            FG --> FD
        end

        subgraph HR["VM 3 — HR SERVER"]
            HU["HR Users"]
            HG["hr group"]
            HD["/srv/hr<br/><b>HR: Read / Write</b>"]
            HU --> HG
            HG --> HD
        end

        subgraph IT["VM 4 — IT SERVER"]
            IU["IT Users"]
            IG["it group"]
            ID["/srv/it<br/><b>IT: Read / Write</b>"]
            SUDO["Restricted Sudo<br/>Approved Commands Only"]
            IU --> IG
            IG --> ID
            IU --> SUDO
        end
    end

    subgraph SEC_LAYER["CENTRALIZED SECURITY & ACCESS CONTROL"]
        ACL["Linux Permissions & POSIX ACLs"]
        RBAC["Department-Based RBAC"]
        NFS_POL["NFS Export & Mount Restrictions"]
        AUDIT["Security Audit & Access Verification"]
    end

    RES["Verified Access Policies<br/>Least Privilege · Controlled Access · Idempotence"]

    ADMIN --> C

    SSH -->|"SSH / Ansible"| FIN
    SSH -->|"SSH / Ansible"| HR
    SSH -->|"SSH / Ansible"| IT

    FD -->|"NFS — Read Only"| HR
    FD -->|"NFS — Read Only"| IT
    HD -->|"NFS — Read Only"| IT

    SEC_LAYER -.-> MANAGED
    MANAGED --> AUDIT
    AUDIT --> RES

    classDef controller fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px
    classDef finance fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px
    classDef hr fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px
    classDef it fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:2px
    classDef security fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:2px
    classDef result fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px

    class C,INV,PLAY,SSH controller
    class FU,FG,FD finance
    class HU,HG,HD hr
    class IU,IG,ID,SUDO it
    class ACL,RBAC,NFS_POL,AUDIT security
    class RES result
```

#### Data Access Flow Matrix

| Department | Finance Data (`/srv/finance`) | HR Data (`/srv/hr`) | IT Data (`/srv/it`) |
| :--- | :--- | :--- | :--- |
| **Finance** | **Read / Write** | Denied | Denied |
| **HR** | **Read Only** (via NFS/ACL) | **Read / Write** | Denied |
| **IT** | **Read Only** (via NFS/ACL) | **Read Only** (via NFS/ACL) | **Read / Write** |

**Architecture Explanation:**
1. **Control Node:** The Ansible controller centrally manages all three RHEL 9 managed servers through SSH.
2. **Managed Nodes:** Finance, HR, and IT each have an independent Linux server and department-specific users.
3. **RBAC:** Department-based groups determine which resources users can access.
4. **NFS:** Enables controlled read-only sharing of Finance data with HR and IT, and HR data with IT.
5. **Linux ACL:** Enforces granular permissions for cross-department access.
6. **Restricted Sudo:** IT users receive only explicitly approved administrative commands.
7. **Security Verification:** Ansible checks access permissions, sudo restrictions and configuration consistency.

> **Note on Implementation:** NFS and ACL permissions must be configured on the actual exported directories and mounted paths. The diagram illustrates the logical security architecture and data access boundaries.

**Network:** All four virtual machines communicate through VMware NAT (`VMnet8`). Replace illustrative IP addresses with actual laboratory VM addresses.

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

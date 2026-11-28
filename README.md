# Ansible RBAC and Privilege Management Automation

## 📌 Project Overview
This project automates Role-Based Access Control (RBAC) and privilege management on Linux servers (RHEL 9) using **Ansible**. It simulates a real-world enterprise environment with three departments: **Finance, HR, and IT**, enforcing strict access controls and restricted sudo privileges.

## 🏗️ Architecture
- **Control Node:** Ansible Controller (RHEL 9)
- **Managed Nodes:** 3 Target Servers (Node 1, Node 2, Node 3)
- **Automation:** YAML Playbooks, SSH (Passwordless)

## 🔐 Access Control Policy (Implemented)
- **Finance:** Full access to `/srv/finance`. No sudo.
- **HR:** Full access to `/srv/hr`. Read-only access to Finance via **POSIX ACLs**. No sudo.
- **IT:** Full access to `/srv/it`. Read-only access to HR & Finance. **Restricted Sudo** (only approved `systemctl` and `journalctl` commands).

## 📂 Project Structure
```text
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── playbooks/
│   ├── advanced_rbac.yml    # Main configuration playbook
│   └── verify_rbac.yml      # Automated testing playbook
└── templates/
    └── advanced_sudoers.j2  # Restricted sudoers policy
```

## ⚙️ Key Features
1. **Idempotency:** Re-running playbooks ensures the system stays in the desired state without unnecessary changes.
2. **POSIX ACLs:** Enforces cross-department read-only access securely.
3. **Sudo Hardening:** Uses `/etc/sudoers.d/` with strict command allowlists for IT.
4. **Automated Testing:** Includes a verification playbook to prove that unauthorized actions are denied.

## 🚀 How to Run
1. Configure SSH passwordless authentication between Control and Managed nodes.
2. Update the `inventory/hosts.ini` with your target IPs.
3. Execute the master playbook:
   ```bash
   ansible-playbook playbooks/advanced_rbac.yml
   ```
4. Run the automated security tests:
   ```bash
   ansible-playbook playbooks/verify_rbac.yml
   ```

## 🧪 Verification Results
- ✅ HR user can read Finance files.
- ❌ HR user cannot write/modify Finance files (`Permission denied`).
- ✅ IT user can run `systemctl status sshd` (without password).
- ❌ IT user cannot run `sudo useradd` (unauthorized).

---
*Created as part of the Group 6 Project.*

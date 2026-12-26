# Active Directory & Group Policy

### Project Overview

This lab builds a simulated enterprise domain in **VMware Workstation** with a **Windows Server 2019** Domain Controller and **Windows 10** clients, replicating a managed endpoint environment with role-based security controls.

### Goals

1. Promote a Windows Server 2019 VM to Domain Controller.
2. Configure DNS and DHCP for the domain.
3. Organize users with Organizational Units.
4. Join Windows 10 clients to the domain.
5. Enforce security policies with Group Policy.

### Task Summary

* **Task 1: Deploy the Domain Controller.** Windows Server 2019 VM promoted to Domain Controller.

* **Task 2: Configure DNS and DHCP.** Core network services for the domain.

* **Task 3: Create OUs and Users.** Organizational Units and simulated end-user accounts.

* **Task 4: Join Clients to the Domain.** Windows 10 VMs added as managed endpoints.

* **Task 5: Enforce Group Policy.** Password, lockout, restriction and desktop policies.

---

### Step-by-Step

### Task 1: Deploy the Domain Controller

1. A `Windows Server 2019` virtual machine was deployed in `VMware Workstation`.
2. The server was promoted to a `Domain Controller`.

### Task 2: Configure DNS and DHCP

1. `DNS` and `DHCP` services were configured to support the simulated domain.

### Task 3: Create OUs and Users

1. `Organizational Units` (OUs) were created.
2. Simulated end-user accounts were provisioned.

### Task 4: Join Clients to the Domain

1. `Windows 10` client VMs were joined to the domain.

### Task 5: Enforce Group Policy

The following `Group Policy Objects` were enforced:

| Policy | Purpose |
| --- | --- |
| Password complexity | Makes passwords harder to guess |
| Account lockout | Limits repeated sign-in attempts |
| Control Panel and desktop restrictions | Prevents unapproved setting changes |
| Software restriction | Controls which programs can run |
| Screensaver and wallpaper | Standardizes the managed desktop |

---

[← Back to my profile](https://github.com/CAPR-A)

# Enterprise Windows Server Infrastructure

This repository showcases an enterprise-style Windows Server administration lab. The project demonstrates Active Directory, domain controllers, DNS, DHCP, file services, DFS, storage resiliency, VPN access, Network Policy Server, and Group Policy controls.

## Project Summary

The lab models a small-to-mid-sized business infrastructure with centralized identity, redundant services, shared storage, and policy-based administration. The goal was to build an environment that reflects real enterprise operations rather than a single-server demo.

## Environment Components

| Component | Implementation |
| --- | --- |
| Identity | Active Directory Domain Services and domain-joined workstation |
| Availability | Primary and secondary domain controllers |
| Network services | DNS, DHCP scopes, DHCP reservations, and DHCP failover/load balancing |
| Storage | RAID-5, storage pools, deduplication, SMB shares, quotas, and file screening |
| File services | DFS namespace and replication group |
| Remote access | VPN role and Network Policy Server controls |
| Policy | GPO-based password policy and user restrictions |
| Backup | Scheduled Windows Server backup configuration |

## Implementation Highlights

### Active Directory and Domain Services

- Built a new Active Directory forest and domain.
- Promoted the first server as a primary domain controller.
- Added a second domain controller for redundancy.
- Joined a workstation to the domain for centralized authentication and policy enforcement.
- Created users, organizational units, and security groups to model department-level access.

Evidence:

<img width="822" height="436" alt="Primary domain controller computer name" src="https://github.com/user-attachments/assets/6f73d68d-316d-4cd2-9de8-79f655bdea9b" />

<img width="824" height="434" alt="Second domain controller properties" src="https://github.com/user-attachments/assets/f41ba510-8ad3-4874-9f77-0447b20de418" />

<img width="1127" height="594" alt="Active Directory user creation" src="https://github.com/user-attachments/assets/7fca1f80-34ae-4681-922c-362458917bc0" />

### Storage and File Services

- Configured RAID-5 for storage resiliency.
- Created SMB shares for department access.
- Configured DFS namespace and replication for shared resource availability.
- Applied file quotas and file screening to enforce storage policy.
- Enabled data deduplication to reduce duplicate storage usage.

Evidence:

<img width="699" height="337" alt="RAID-5 storage configuration" src="https://github.com/user-attachments/assets/12e42c76-c5ae-495c-8498-2354a490ebcf" />

<img width="594" height="539" alt="DFS role installation" src="https://github.com/user-attachments/assets/8567a4cd-4419-45d6-9250-f44d64b2b34a" />

<img width="541" height="557" alt="Quota configuration" src="https://github.com/user-attachments/assets/6c1ae69e-10e2-4272-8822-aafbc8ba485f" />

### DNS, DHCP, and Backup

- Created DNS lookup zones and host records.
- Configured DNS zone transfer for consistency between domain controllers.
- Installed DHCP and created scopes, exclusions, and reservations.
- Configured DHCP load balancing for high availability.
- Scheduled Windows Server backup for protected shared storage.

Evidence:

<img width="739" height="637" alt="Windows Server backup configuration" src="https://github.com/user-attachments/assets/5af6f911-e7be-4fd5-92a0-0f88e09b97ab" />

<img width="858" height="567" alt="DHCP role installation" src="https://github.com/user-attachments/assets/61865a16-092d-4ccc-b9c3-4ec91343ec5e" />

<img width="909" height="354" alt="DHCP reservation and scope configuration" src="https://github.com/user-attachments/assets/bcd9dbf7-3099-4e83-9ef0-efd153bc261d" />

### VPN, Network Policy, and Group Policy

- Installed Remote Access and Network Policy Services.
- Enabled VPN access for remote connectivity.
- Created a network policy to control authorized access.
- Applied time-based restrictions for access governance.
- Configured password policy through Group Policy.
- Verified password policy behavior from the workstation.

Evidence:

<img width="544" height="450" alt="Remote Access and VPN setup wizard" src="https://github.com/user-attachments/assets/e6f9d9d2-e18a-42e9-a542-21f9dc298e83" />

<img width="530" height="331" alt="Network Policy time restriction" src="https://github.com/user-attachments/assets/a53565ab-45d0-44b7-bceb-b8a85721a962" />

<img width="868" height="600" alt="Group Policy password policy configuration" src="https://github.com/user-attachments/assets/c1ff6f63-ff27-4ab4-8aa7-ed4e65f92eb2" />

<img width="975" height="628" alt="Password policy validation" src="https://github.com/user-attachments/assets/b37bf0de-ff66-4e39-995c-5174093619b0" />

## Skills Demonstrated

- Windows Server administration
- Active Directory design and user management
- Domain controller promotion and redundancy
- DNS and DHCP configuration
- DHCP failover/load balancing
- SMB share and NTFS permission planning
- DFS namespace and replication
- Storage resiliency and deduplication
- VPN and Network Policy Server configuration
- Group Policy enforcement
- Backup and recovery planning

## What I Learned

This lab strengthened my understanding of how enterprise infrastructure depends on coordinated identity, network, storage, and policy services. A reliable Windows environment is not just one domain controller or one file share; it requires redundancy, access control, monitoring, and administrative structure.

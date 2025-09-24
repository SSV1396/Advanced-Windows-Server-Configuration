# Advanced-Windows-Server-Configuration
Advanced Windows Server configuration project demonstrating Active Directory, Domain Controllers, DFS, DHCP, VPN, RAID, Storage Management, and Group Policy Objects for enterprise IT infrastructure.The project demonstrates practical skills in designing and managing IT infrastructure aligned with real-world corporate setups.
## Introduction
This project demonstrates the configuration and management of an Advanced Windows Server Environment for enterprise IT infrastructure. The objective was to design a secure, fault-tolerant, and efficient network environment that replicates real-world corporate setups.
The environment is built with:
- Active Directory (AD): To centralize user and computer management.
- Domain Controllers (DCs): For redundancy and authentication.
- Workstations: Joined to the domain for centralized policy enforcement.
- Storage Solutions (RAID, Storage Pools, Deduplication): For resilience and space optimization.
- File Services (DFS, SMB Shares, Quotas, Screens): For collaboration and controlled data usage.
- DNS & DHCP: To automate IP addressing and name resolution.
- VPN & Network Policies: For secure remote access and controlled access windows.
- Group Policy Objects (GPOs): To enforce security policies like password complexity and login restrictions.</br>

By combining these components, the project mimics the IT backbone of a small to mid-sized organization, preparing it for scalability, high availability, and security compliance.

1 – Initial Domain Setup on Server-1
- Renamed SERVER-1 to DC1_KSV for clear identification as the first domain controller.
- Assigned a static IP address - : 198.168.1.10 to avoid conflicts and ensure reliable connectivity.
- Installed Active Directory Domain Services (ADDS) and promoted the server to create a new forest and domain: IT.com.
- This step established the primary domain controller that will handle authentication, DNS, and group policies.

<img width="822" height="436" alt="Computer name" src="https://github.com/user-attachments/assets/6f73d68d-316d-4cd2-9de8-79f655bdea9b" />


2 – Adding a Second Domain Controller

- Renamed SERVER-2 to DC2_KSV.
- Assigned static IP: 198.168.1.20.
- Promoted the server to be a replica domain controller for IT.com.
- Purpose: Provides redundancy (if DC1 fails, authentication continues) and load balancing for user logins.

<img width="824" height="434" alt="PROPERTIES" src="https://github.com/user-attachments/assets/f41ba510-8ad3-4874-9f77-0447b20de418" />

3 - Workstation Domain Join

- Changed workstation name to Desktop_KSV for easy management.
- Joined the workstation to the IT.com domain.
- Advantage: Centralized authentication, applying group policies, and accessing domain resources like shared drives.

<img width="622" height="386" alt="Windows edition" src="https://github.com/user-attachments/assets/1f4f67ce-0b3a-4df8-9031-f1bbf1694bcd" />




4 - Workstation IP Setup

- Configured workstation with static IP: 198.168.1.30.
- Ensures stable network identity and avoids DHCP conflicts for a critical test machine.
<img width="437" height="496" alt="Internet Protocol Version 4 (TCPIPv4) Properties" src="https://github.com/user-attachments/assets/bdc1b638-abc1-47a6-9d83-e917a6aa1fce" />


5 – User Creation in Active Directory

- Created three users: User1_KSV, User2_KSV, User3_KSV.
- Purpose: Simulates employees of the organization, who will later be grouped into departments and given access permissions.

<img width="1127" height="594" alt="unknown" src="https://github.com/user-attachments/assets/7fca1f80-34ae-4681-922c-362458917bc0" />


6 - RAID-5 Setup for Data Redundancy
- Configured RAID-5 Array on SERVER-2.
- RAID-5 provides fault tolerance with distributed parity — if one disk fails, data can be rebuilt.
- Ensures business continuity in case of storage failures.
<img width="699" height="337" alt="Dynamic" src="https://github.com/user-attachments/assets/12e42c76-c5ae-495c-8498-2354a490ebcf" />


7 – Organizational Units (OUs) & Security Groups
- Created OUs (e.g., Miami Sales, HR, IT).
- Created Security Groups to manage permissions collectively.
- OUs allow structured AD management, while groups make permission assignments scalable.
<img width="856" height="394" alt="unknown" src="https://github.com/user-attachments/assets/944709ef-867a-4621-8bde-027a1327a6a4" />


8 – Assigning Users to Groups
- Added User1, User2, User3 to Miami Sales Group.
- This group-based model ensures that instead of configuring access per user, permissions are applied once to the group, making it easier to manage.
<img width="1122" height="719" alt="unknown" src="https://github.com/user-attachments/assets/3fd3772a-72ba-49f5-9850-53ea8a0421aa" />


 9 – File Sharing via SMB
- Created a SMB Share named Miami Sales Home Drive.
- Centralized file storage for the sales team, accessible only to group members.
- Improves collaboration and secures department-specific data.
<img width="773" height="306" alt="Volumes" src="https://github.com/user-attachments/assets/f414917d-43e0-4fa4-8016-e7a34dab1889" />


10 – Mapping Network Drive on Workstation
- Configured Miami Sales group workstations to map the shared drive automatically.
- Allows users to access files seamlessly as if they were stored locally, with centralized backup and security.
<img width="453" height="546" alt="Permissions for Demo" src="https://github.com/user-attachments/assets/180ac215-b1b2-48f0-aff2-5b047efb65c5" />

11 - Installing DFS (Distributed File System)

- Installed DFS Namespaces & Replication.
- DFS provides a single logical view of multiple shared folders, making resources easier to find.
- Replication ensures data is synced between multiple servers.
<img width="594" height="539" alt="Server Roles" src="https://github.com/user-attachments/assets/8567a4cd-4419-45d6-9250-f44d64b2b34a" />

12 – Creating DFS Namespace
- Created Miami DFS Namespace.
- Acts as a virtual directory that maps multiple file shares into one logical structure for easier access.
<img width="867" height="201" alt="unknown" src="https://github.com/user-attachments/assets/03157627-0c8c-4f98-aef7-6b4bfbadb2f6" />

13 – Adding Namespace Targets
- Added a target (Miami_KSV) pointing to the Miami Sales Home Drive.
- Ensures redundancy — if one server hosting the share fails, DFS redirects users to another target.
<img width="860" height="301" alt="unknown" src="https://github.com/user-attachments/assets/f0caf223-7e0a-443f-8bc0-1609c34d28f0" />



14 – DFS Replication Group Setup
- Created Miami Replication Group with SERVER-1 & SERVER-2.
- Keeps Miami Sales Home Drive synchronized across servers.
- Ensures availability and disaster recovery.
<img width="877" height="303" alt="unknown" src="https://github.com/user-attachments/assets/f4627dbe-7e57-4d92-a403-dc93e2612abe" />


15 – Configuring Quotas
- Applied a 2 GB Folder Quota on SERVER-1.
- Purpose: Prevents excessive storage use by limiting folder growth.
- Useful in shared environments to avoid one department consuming all resources.
<img width="541" height="557" alt="Configure quota" src="https://github.com/user-attachments/assets/6c1ae69e-10e2-4272-8822-aafbc8ba485f" />

16 – File Screening for Data Security
- Configured File Screen to block saving Audio/Video files on C:.
- Helps enforce corporate policies and prevent misuse of company storage.
<img width="541" height="557" alt="Configure quota" src="https://github.com/user-attachments/assets/739e1e34-3e24-4723-a61e-b595ad5aacdc" />

17 – Creating Additional Volume
- On SERVER-2, created a 5 GB Volume named Seattle Drive.
- Useful for separating data storage and preparing for advanced features like deduplication.
  <img width="840" height="354" alt="unknown" src="https://github.com/user-attachments/assets/e8e11e48-a125-471d-bd88-ae4fa202bcd1" />

18 – Creating Storage Pool
- Configured a new Storage Pool on SERVER-2.
- Pools allow combining multiple disks into one logical unit, improving flexibility and scalability.
  <img width="840" height="354" alt="unknown" src="https://github.com/user-attachments/assets/ccfac9b6-73c2-448f-8f2a-b027b42897b0" />

19 – Enabling Data Deduplication
- Enabled Data Deduplication on Seattle Drive.
- Set throughput optimization for better performance.
- Reduces duplicate data and saves storage space significantly.
<img width="689" height="733" alt="DC2_KSV IT com" src="https://github.com/user-attachments/assets/2151d4b5-0294-4da0-80a6-7da620746745" />

20 – DNS and Backup Configuration
- Configured Windows Backup on SERVER-2 to Miami Sales Home Drive (6 PM daily).
- Created Forward Lookup Zone (KSV.com) on SERVER-1.
- Added Host Record (DC3 – 198.168.1.20).
- Adjusted SOA TTL to 2 hours for faster DNS updates.
- These steps ensure both data protection and efficient DNS resolution.
<img width="739" height="637" alt="Select Backup Configurat…" src="https://github.com/user-attachments/assets/5af6f911-e7be-4fd5-92a0-0f88e09b97ab" />
<img width="818" height="244" alt="unknown" src="https://github.com/user-attachments/assets/1b7a3cd8-1ba0-40d4-9fc7-dac9090baabd" />
<img width="827" height="204" alt="unknown" src="https://github.com/user-attachments/assets/33d7929f-ac07-42ad-839c-ef3a52b84a4c" />
<img width="431" height="530" alt="KSV com Properties" src="https://github.com/user-attachments/assets/6ceb7e5a-549c-4d1a-b22e-6d7fe94e67ee" />


21 – Zone Transfer Configuration
- Enabled Zone Transfers to SERVER-2.
- Ensures DNS consistency between both domain controllers.
<img width="435" height="539" alt="KSV com Properties" src="https://github.com/user-attachments/assets/bf646d1d-25a5-4d41-86d6-2808d41e1d37" />


22 – DHCP Installation on SERVER-1
- Installed DHCP Role on SERVER-1.
- Automates IP distribution, reducing manual configuration.
<img width="858" height="567" alt="Select server roles" src="https://github.com/user-attachments/assets/61865a16-092d-4ccc-b9c3-4ec91343ec5e" />



23 – DHCP Installation & Scope Setup on SERVER-2
- Installed DHCP role on SERVER-2.
- Created Scope: 198.168.1.30 – 60, excluded 198.168.1.40–45.
- Created a reservation for Sales_Printer_KSV (IP: 198.168.1.41) to ensure static addressing for network printers.
<img width="863" height="560" alt="Select server roles" src="https://github.com/user-attachments/assets/7c5ccd30-b207-4770-900a-17ae55325bca" />


24 – DHCP Load Balancing
- Configured load balancing between SERVER-1 & SERVER-2.
- Set Max Client Lead Time: 3 hours.
- Ensures high availability of DHCP services.
<img width="909" height="354" alt="Reservations" src="https://github.com/user-attachments/assets/bcd9dbf7-3099-4e83-9ef0-efd153bc261d" />

<img width="540" height="592" alt="Scopes" src="https://github.com/user-attachments/assets/213a6ce9-e1f1-41b4-98a8-bedd2934afcd" />


25 – Enabling VPN Access
- Installed Remote Access and Network Policy Services role.
- Enabled VPN access for secure remote connectivity.
- Essential for employees working outside office premises.
<img width="544" height="450" alt="Routing and Remote Access Server Setup Wizard" src="https://github.com/user-attachments/assets/e6f9d9d2-e18a-42e9-a542-21f9dc298e83" />


26 – Creating Network Policy
- Configured a Network Policy named Miami_KSV.
- Controls who can access VPN and under what conditions.
<img width="739" height="646" alt="Completing New Network Policy" src="https://github.com/user-attachments/assets/92e385a2-9712-47be-a187-137414dac84f" />


27 – Time-Based Policy Restriction
- Configured policy to allow access only Mon–Fri, 7 AM – 9 PM.
- Helps enforce working hours and security compliance.
<img width="530" height="331" alt="Day and time restrictions" src="https://github.com/user-attachments/assets/a53565ab-45d0-44b7-bceb-b8a85721a962" />


28 – Group Policy for Users
- Created New York GPO.
- Applied it to User1_KSV.
- Used for department-level policy enforcement.
<img width="1136" height="651" alt="unknown" src="https://github.com/user-attachments/assets/d244afb9-20f5-4e4e-af61-4593ea5d20ea" />


29 – Password Policy Enforcement
- Configured GPO for password complexity:
- Minimum length
- Expiration period
- Complexity requirements
- Strengthens authentication security.
<img width="868" height="600" alt="unknown" src="https://github.com/user-attachments/assets/c1ff6f63-ff27-4ab4-8aa7-ed4e65f92eb2" />


30 – Testing Password Policy
- Verified that the password policy works successfully on the workstation.
- Confirms security configurations are properly applied.
<img width="975" height="628" alt="Change a password" src="https://github.com/user-attachments/assets/b37bf0de-ff66-4e39-995c-5174093619b0" />








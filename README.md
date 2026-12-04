# active-directory-home-lab
 
Environment Overview:
Active Directory Structure
User and Group Management
Shared Folder Configuration
Domain-Joined Client
Network Share Access
DNS Validation

This project is a Windows Active Directory home lab built in Oracle VirtualBox to develop practical system administration, networking, and identity management skills. The lab simulates a small business environment with centralized authentication, DNS services, organizational units, security groups, shared departmental resources, and domain-joined client systems.
Lab Objectives

- Deploy and configure Active Directory Domain Services (AD DS)
- Manage users, groups, and Organizational Units (OUs)
- Implement centralized authentication and authorization
- Configure DNS services for domain name resolution
- Create and manage SMB network shares
- Join Windows client systems to the domain
- Test domain-based authentication and resource access
Environment Components
Domain Controller

- Windows Server 2022
- Active Directory Domain Services (AD DS)
- DNS Server
- Group and User Management
- Shared Folder Management
Client Workstation

- Windows 11 Enterprise
- Domain-Joined Client
- Domain User Authentication
- Network Resource Access Testing
Domain Configuration

- Domain Name: LAB.local
- Organizational Units: 
- HR
- Sales
- IT
User and Group Management
Department-specific user accounts and security groups were created to simulate a business environment and support role-based administration.
Security groups include:

- HR Group
- Sales Group
- IT Group
Department users were assigned to their corresponding groups to simplify permission management and resource access.
File Sharing Configuration
Departmental SMB shares were created on the Domain Controller to provide centralized file storage and resource access.
Configured shares include:

- Shares_HR
- Shares_Sales
- Shares_IT
The shares were successfully published and verified from a domain-joined Windows 11 client.
Validation and Testing
The following tests were successfully completed:

- Verified network connectivity between client and server using ICMP (Ping)
- Verified DNS name resolution
- Verified domain authentication using domain credentials
- Verified successful domain logon from Windows 11 client
- Verified SMB share enumeration
- Verified access to network shares from a domain-joined client
Skills Demonstrated

- Active Directory Administration
- User and Group Management
- Organizational Unit Design
- Windows Server Administration
- DNS Configuration and Troubleshooting
- SMB File Sharing
- Windows Client Management
- Domain Join Operations
- Network Troubleshooting
- Virtualization with Oracle VirtualBox
Lessons Learned
This project provided hands-on experience configuring and troubleshooting Active Directory services, DNS resolution, client connectivity, authentication issues, SMB file sharing, and virtual machine networking within a Windows enterprise environment.


 

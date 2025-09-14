# Penetration Test Report

###  Executive Summary
A penetration test was conducted on the specified network ranges to identify and exploit security vulnerabilities. The assessment successfully identified three critical vulnerabilities that could be leveraged by an attacker to gain unauthorized access to sensitive information and user credentials.

The key findings include:

1)Critical SQL Injection (SQLi): A web application was found to be vulnerable to SQL injection, which I exploited to extract user credentials from the database.

2)Insecure Web Server Configuration: Directory indexing was enabled, allowing me to browse the server's file structure and locate a sensitive flag file.

3)Anonymous SMB Share Access: An open Samba (SMB) share was discovered, which allowed unauthenticated access to the file system, leading to the exposure of another sensitive flag file.

This report provides detailed documentation of the vulnerabilities found, the steps taken to exploit them, and concrete recommendations for remediation.

### Scope
The scope of this engagement was limited to the following networks and their associated hosts and services:

    10.6.6.0/24
    172.17.0.0/24

## Findings and Exploitation Details

### Finding 1: SQL Injection Leading to Credential Theft

Vulnerability: SQL Injection (SQLi)

Target: Web Application at http://10.6.6.100

#### Description and Impact
The web application hosted on 10.6.6.100 contains an input field that does not properly sanitize user-supplied data. This allowed me to inject malicious SQL queries directly into the backend database. A successful exploit could lead to complete database compromise, data exfiltration, authentication bypass, and potential remote code execution.

#### Proof of Concept (PoC)
I began by accessing the DVWA application at http://10.6.6.100 and setting the security level to "low" to simulate a vulnerable environment.

-> I identified an input form vulnerable to SQL Injection and used a crafted query to extract user data from the users table.

-> This query successfully retrieved the username and password hash for the user Gordon Brown.

<img width="1610" height="1022" alt="cisco-pt-8" src="https://github.com/user-attachments/assets/faea06f4-0c3d-43c4-8ca1-9b7804871d1e" />

-> I then used a password cracking tool to reverse the MD5 hash. The cracked password was:

<img width="1915" height="933" alt="cisco-pt-9" src="https://github.com/user-attachments/assets/52bea224-f61c-4ba5-8417-0e5318a7c90a" />


-> Using the compromised credentials , I successfully authenticated to the server at 172.17.0.2 via SSH.

-> Once on the system, I navigated to the user's home directory and located the flag file.

<img width="1600" height="1041" alt="cisco-pt-10" src="https://github.com/user-attachments/assets/c94cb91d-ad45-4b89-bae5-c43d8bf2d925" />


### Remediation Recommendations
To prevent SQL injection attacks, the following five methods should be implemented:

1)Use Prepared Statements (Parameterized Queries): This is the most effective defense. It ensures that user input is always treated as data, not as executable code, by separating the SQL logic from the data.

2)Implement Strict Input Validation: All user-supplied input should be validated against a strict whitelist of allowed characters, formats, and lengths. Reject any input that does not conform.

3)Enforce the Principle of Least Privilege: The database user account that the web application connects with should have the minimum permissions necessary. It should not have administrative rights or the ability to alter database structure.

4)Utilize an Object-Relational Mapping (ORM) Layer: Modern ORM frameworks (like SQLAlchemy for Python or Eloquent for PHP) often build parameterized queries by default, abstracting the developer away from writing raw SQL and reducing the risk of errors.

5)Deploy a Web Application Firewall (WAF): A WAF can provide a layer of defense by detecting and blocking common SQL injection patterns before they reach the application. This should be used as a defense-in-depth measure, not as the primary defense.


### Finding 2: Sensitive Information Disclosure via Directory Listing
Vulnerability: Insecure Directory Listing

Target: Web Server at http://10.6.6.100

#### Description and Impact
The web server is misconfigured to allow directory indexing. This means that if a directory does not contain a default index file (e.g., index.html), the server will instead display a list of all files and subdirectories it contains. This can leak sensitive information, reveal the application's structure, and expose configuration files or source code that were not intended to be public.

#### Proof of Concept (PoC)
During my reconnaissance of the web server at 10.6.6.100, I discovered that I could browse the server's file system by manipulating the URL.

<img width="1610" height="1037" alt="cisco-pt-11" src="https://github.com/user-attachments/assets/925f9ae7-8ccb-44cd-b8c6-5a2fbad9d439" />

The following directories were found to be publicly browsable:

<img width="1597" height="1015" alt="cisco-pt-12" src="https://github.com/user-attachments/assets/df591607-aeec-4f91-b054-db9c517b063c" />


-> I manually inspected the contents of each accessible directory. The  most likely subdirectories to contain the flag were: user_form.html.

-> The flag was ultimately discovered within the directory.
<img width="1593" height="1027" alt="cisco-pt-13" src="https://github.com/user-attachments/assets/4e24b24d-0d77-4ccc-a746-964a318d14fa" />


### Remediation Recommendations
To prevent information disclosure from directory listing, apply the following controls:

1)Disable Directory Indexing on the Web Server: The most direct solution is to configure the web server to forbid directory listing.

2)For Apache, this can be done by adding Options -Indexes to the server configuration file or an .htaccess file.

3)For Nginx, ensure the autoindex off; directive is set within the relevant location block.

4)Ensure Each Directory Contains an Index File: As a best practice, every directory served by the web server should contain a default file (e.g., index.html, index.php). This will cause the server to display that page instead of the directory contents, even if indexing is accidentally enabled.


### Finding 3: Unauthenticated Access to Network Shares
Vulnerability: Anonymous SMB Share Access

Target: SMB Server on the 10.6.6.0/24 network

#### Description and Impact
A host on the network is running an SMB service with improperly configured access controls. Specifically, it allows anonymous users (null sessions) to connect and browse at least one network share. This provides an unauthenticated attacker with direct access to the file system, allowing for data exfiltration, modification, or deletion. It also serves as a prime target for ransomware attacks.

#### Proof of Concept (PoC)
I performed a port scan across the 10.6.6.0/24 subnet to identify active services. The scan revealed that host 10.6.6.23 had port 445/TCP open, indicating an active SMB service.

<img width="1597" height="1007" alt="cisco-pt-14" src="https://github.com/user-attachments/assets/fa50e6d5-cfbc-44dc-961a-c1e20193b3bc" />


-> Using an SMB enumeration tool, I scanned the target host and listed its available shares. The server exposed the following shares: 

<img width="1616" height="1032" alt="cisco-pt-15" src="https://github.com/user-attachments/assets/6f09dfd6-63ef-4d6c-be6a-40ed2d3b2892" />


-> I connected to the open share as an anonymous user and traversed its contents. The flag file was located within the share.

<img width="1596" height="1007" alt="cisco-pt-16" src="https://github.com/user-attachments/assets/f04a5677-c9a9-4434-9f9e-0ca12f1791aa" />


### Remediation Recommendations
To secure the SMB server against unauthorized access, implement the following changes:

1)Disable Anonymous/Guest Access: The primary fix is to enforce authentication for all SMB shares. Disable the "Guest" account and configure share permissions to prevent anonymous or "null session" access. All connections should require a valid username and password.

2)Apply the Principle of Least Privilege to Share Permissions: Do not grant "Everyone" or broad user groups access to shares. Instead, create specific user groups and grant them the minimum level of access required for their function . Regularly audit these permissions to ensure they remain appropriate.

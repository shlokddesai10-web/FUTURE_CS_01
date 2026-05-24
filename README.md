# Future Interns - Cyber Security Internship

## Task 1: Vulnerability Assessment Report for a Live Website
* **Track Code:** CS
* **Intern Name:** Shlok Desai
* **Target Application Under Review:** http://testfire.net
* **Assessment Date:** May 2026

### Project Overview
This repository contains the deliverables for Task 1 of the Future Interns Cyber Security Internship. The objective of this project was to perform a non-intrusive, passive vulnerability assessment on a live test web application to identify infrastructure openings and client-side design flaws. 

### Tools & Methodologies Used
* **Network Mapping (Nmap):** Conducted a perimeter service footprint check to map open communication ports.
* **Vulnerability Scanning (OWASP ZAP):** Ran a passive web crawl spider to safely identify missing security architecture layouts.
* **Manual Inspection (Browser Developer Tools):** Utilized local browser inspector environments to manually inspect response headers.

### Core Findings Summarized
1. **Service Banner Broadcasting:** Open ports are publicly broadcasting exact software brand and version specifications, leaving the host vulnerable to targeted exploit mappings.
2. **Missing Anti-Clickjacking Layer (X-Frame-Options):** The application server fails to deliver iframe blocking directives, introducing a Medium-severity risk where users can be manipulated into executing unauthorized client actions.
3. **Absence of MIME-Sniffing Protection (X-Content-Type-Options):** Browsers are left to guess data content types, exposing older client systems to secondary cross-site script execution environments.

### Project Deliverables
The complete, comprehensive 6-page PDF dossier detailing exact risk parameters, business impacts, and clear step-by-step remediation roadmaps for developer teams is uploaded directly within this repository.

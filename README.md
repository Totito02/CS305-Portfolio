# CS 305 – Software Security Portfolio

## Artemis Financial – Practices for Secure Software

### 1. Client and Software Requirements

Artemis Financial is a financial services company that needed to improve the security of its software application to protect sensitive information and provide secure communications. My responsibility was to identify software vulnerabilities, implement appropriate security controls, and verify that the application remained functional after refactoring.

### 2. Identifying Vulnerabilities and the Importance of Secure Coding

I successfully used static dependency analysis to identify vulnerabilities associated with third-party software components. I also evaluated opportunities to improve data integrity and secure communications.

Secure coding is important because it helps prevent unauthorized access, data breaches, and the exposure of sensitive information. Software security adds value to a company by protecting its customers, maintaining its reputation, reducing financial risks, and improving application reliability.

### 3. Challenges During the Vulnerability Assessment

One of the most challenging parts of the vulnerability assessment was configuring OWASP Dependency-Check and understanding the reported vulnerabilities. Learning how to distinguish potential false positives from legitimate security concerns was particularly helpful.

This experience helped me understand that identifying vulnerabilities is only the first step. Developers must also evaluate their severity, determine their applicability, and select appropriate mitigation techniques.

### 4. Increasing Layers of Security

I increased the layers of security by implementing SHA-256 checksum verification, generating a self-signed digital certificate using a 2048-bit RSA key, configuring HTTPS communications, and protecting the keystore password through an environment variable.

In future projects, I would use OWASP Dependency-Check, the National Vulnerability Database, CVSS severity ratings, manual code reviews, and risk assessments to identify vulnerabilities and prioritize appropriate mitigation techniques.

### 5. Functional and Security Testing

After refactoring the application, I performed functional testing using JUnit and manually verified the SHA-256 checksum through the HTTPS endpoint. The JUnit test completed successfully with zero errors and zero failures.

I also performed dependency analyses before and after refactoring. Both reports identified 49 dependencies, 14 vulnerable dependencies, and 254 reported vulnerabilities. The results showed no increase in the reported vulnerability counts following my modifications. However, the existing vulnerabilities still require further remediation.

### 6. Resources, Tools, and Coding Practices

Throughout this course, I gained experience using Eclipse IDE, Java, Maven, Spring Boot, OWASP Dependency-Check, Java Keytool, JUnit, and the National Vulnerability Database.

I also learned the importance of secure coding practices, including input validation, dependency management, secure communications, cryptographic hashing, protecting sensitive credentials, and incorporating security testing throughout the software development lifecycle.

These tools and practices will be valuable in future academic assignments and professional software development projects.

### 7. Demonstrating My Skills to Future Employers

I would present my completed Artemis Financial Practices for Secure Software Report to future employers as evidence of my ability to evaluate software vulnerabilities, implement security controls, configure HTTPS communications, generate digital certificates, and perform software testing.

This project demonstrates my understanding of secure software development and my ability to document technical processes, analyze risks, and identify opportunities for continuous security improvement.

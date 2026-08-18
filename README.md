# CS-305
Coursework and portfolio artifacts for CS 305: Software Security.
### Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

Financial consultancy firm Artemis Financial develops customized financial plans for its clients that cover investments, insurance, savings, and retirement. The company aimed to enhance the security of its public online application while updating its software. It was my responsibility to find security issues and implement secure software procedures to help safeguard private data and conversations.

### What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?

I performed a good job of figuring out where more security could be added and then implementing those security features in the program. Because flaws can reveal client information, harm a company's reputation, and pose financial concerns, secure coding is crucial. Software security is crucial for a financial firm like Artemis Financial because clients must have confidence that their data is secure.

### Which part of the vulnerability assessment was challenging or helpful to you?

Working with dependence vulnerabilities and identifying which discoveries needed attention was one of the most difficult aspects. Because it demonstrated to me how automated security testing might reveal known vulnerabilities that might otherwise be challenging to find manually, using dependency-checking tools was beneficial. This made it easier for me to see why developers should assess security at every stage of the development process.

### How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?
By using SHA-256 hashing, creating a self-signed certificate with Java Keytool, and setting up HTTPS to enable encrypted communication, I improved security. In order to look for known vulnerabilities in the project's software components, I also employed dependency checking. In order to identify which risks require attention and which mitigation strategies are suitable, I would integrate automatic vulnerability scanning with manual code review and up-to-date vulnerability information in future projects.

### How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

After making security adjustments, I tested the program to be sure it was still operating properly. I confirmed that the checksum feature generated the anticipated SHA-256 result and that the program could operate over HTTPS. After making modifications, I also reran OWASP Dependency-Check to see if existing dependency vulnerabilities persisted and to make sure the refactoring process hadn't created any new security issues.

### What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

Future work will benefit from a number of the techniques and tools used in this project. These include SHA-256 for cryptographic hashing, HTTPS/TLS for secure communication, Java Keytool for certificate production, and OWASP Dependency-Check for detecting known dependency issues. Additionally, I discovered how crucial it is to test software following security modifications rather than supposing that a security enhancement won't have an impact on functioning.

### Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

I may demonstrate my ability to apply software security concepts to an application by presenting the Artemis Financial Practices for Secure Software Report to potential employers. The project shows proficiency with HTTPS, certificates, cryptographic hashing, dependency analysis, testing, and recording security suggestions. It also demonstrates my comprehension of how security can be included into the software development process as opposed to being an afterthought.

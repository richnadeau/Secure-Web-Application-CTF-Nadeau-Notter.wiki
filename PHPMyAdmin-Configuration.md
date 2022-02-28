### Network
| Hostname  | Linux Distro | IP Address |
| ------------- | ------------- | ------------- | 
| Kali | Kali 2021.4  | 192.168.1.101  |
| Ubuntu  | Ubuntu 20.04.3 | 192.168.1.102  |

### Details

"An issue was discovered in phpMyAdmin 4.8.x before 4.8.2, in which an attacker can include (view and potentially execute) files on the server. The vulnerability comes from a portion of code where pages are redirected and loaded within phpMyAdmin, and an improper test for whitelisted pages. An attacker must be authenticated, except in the "$cfg['AllowArbitraryServer'] = true" case (where an attacker can specify any host he/she is already in control of, and execute arbitrary code on phpMyAdmin) and the "$cfg['ServerDefault'] = 0" case (which bypasses the login requirement and runs the vulnerable code without any authentication)."

- [CVE-2018-12613](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2018-12613)

Users will be able to obtain the usernames and passwords to perform this exploit from the Student Biographies via [Insecure Design](https://owasp.org/Top10/A04_2021-Insecure_Design/). Users will then be shown what should be fixed to patch this insecure design.

## PHPMyAdmin Vulnerable Configuration

W.I.P.
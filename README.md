# osTicket Help Desk Lab on AWS

I deployed an osTicket help desk on an AWS EC2 instance running Ubuntu Linux. I configured a LAMP stack, created a simulated company called Dodgers Technology, and practiced the full ticket lifecycle across three IT departments.

The server and ticketing system were deployed and operated in a real AWS environment. The employee conversations and endpoint troubleshooting scenarios were simulated.

[Read the full write-up as a PDF](AWS_osTicket_Lab_Writeup.pdf)

## Results at a Glance

- 12 practice tickets resolved across three departments.
- 3 support agents and 5 simulated end users.
- 0 overdue or reopened tickets in the three project departments.

![Completed ticket queue showing all 12 closed tickets](screenshots/all_tickets_rolved_11.webp)

*The completed ticket queue shows each issue and the agent who closed it.*

## Skills Demonstrated

- AWS EC2 and security groups
- Linux administration, SSH and SCP
- Apache, PHP and MariaDB configuration
- SQL database access and Linux file permissions
- Ticket triage, assignment, communication and resolution
- Log analysis and technical troubleshooting

## Environment

| Component | Configuration |
|---|---|
| Cloud platform | AWS EC2, t3.small, us-east-2 |
| Operating system | Ubuntu 24.04.5 LTS |
| Web server | Apache2 |
| PHP | 8.3.6 |
| Database | MariaDB |
| Ticketing software | osTicket v1.18.5 |

## Project Overview

1. **Deployment:** Configured the EC2 instance, installed Apache, PHP and MariaDB, and deployed osTicket.
2. **Administration:** Created departments, agent accounts and simulated users.
3. **Ticket management:** Practiced prioritization, assignment, user communication, internal notes, simulated troubleshooting and closure.
4. **Verification:** Reviewed the closed ticket queue and dashboard statistics to confirm completion.

## Ticket Examples

| Department | Example scenarios | Tickets closed |
|---|---|---:|
| IT Support | Account lockout, printer, software installation, slow workstation | 4 |
| Network Support | Wi-Fi, Ethernet, VPN and DNS issues | 4 |
| Sys Admin | Folder permissions, onboarding, file server and suspicious login | 4 |

[View representative ticket examples](tickets_examples/)

## Problems I Hit

The osTicket installer returned HTTP 500 because the database hostname could not be resolved. I reviewed the Apache error log, corrected the hostname to `localhost`, verified database privileges and completed the installation.

## Security Practices

- Restricted SSH and web access to my own IP address.
- Used SSH key-based authentication and a dedicated local database account.
- Restricted application file permissions.

For a production deployment, I would configure HTTPS, strengthen user authentication, test backup and recovery procedures, and verify post-install hardening.

## Repository Contents

- [Full project write-up](AWS_osTicket_Lab_Writeup.pdf)
- [Screenshots](screenshots/)
- [Sample ticket threads](tickets_examples/)

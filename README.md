# Task 4: Setup and Use a Firewall on Linux (Ubuntu UFW)

## Overview
This project demonstrates the configuration and management of a Linux firewall using UFW (Uncomplicated Firewall) on Ubuntu.

## Objective
To configure and test basic firewall rules to allow or block network traffic.

## Tools Used
- Ubuntu Linux
- Oracle VM VirtualBox
- UFW (Uncomplicated Firewall)
- Linux Terminal

## Practical Implementation

1. Checked the initial firewall status.
2. Enabled UFW.
3. Allowed SSH traffic through TCP port 22.
4. Created a temporary rule to block Telnet traffic through TCP port 23.
5. Verified the firewall configuration.
6. Checked listening TCP sockets using the `ss` command.
7. Removed the temporary Telnet blocking rule.
8. Verified the final firewall configuration.

## Commands Used

```bash
sudo ufw status verbose
sudo ufw allow 22/tcp
sudo ufw enable
sudo ufw deny 23/tcp
sudo ufw status numbered
sudo ss -lnt
sudo ufw delete deny 23/tcp
```

## Results
- UFW successfully enabled.
- SSH traffic allowed on port 22.
- Telnet traffic temporarily blocked on port 23.
- Firewall rules successfully verified.
- Temporary blocking rule successfully removed.

## Screenshots
See the `screenshots` folder for practical implementation and verification evidence.

## Report
Refer to `Task_4_Firewall_Configuration_Report.pdf` for the complete documentation, observations, results and interview questions.

## Conclusion
Successfully completed a basic Linux firewall configuration practical using UFW, demonstrating fundamental firewall management and network traffic filtering skills.

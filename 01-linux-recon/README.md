Linux System Reconnaissance

1. Objective

To investigate a Kali Linux system using built-in command-line utilities and understand its system configuration, network interfaces, user privileges and listening services.

2. Laboratory Environment

- Operating System: Kali Linux
- Kernel: 6.16.8+kali-amd64
- Architecture: x86_64
- Virtualization: Oracle VirtualBox
- Network Interface: eth0

3. Commands Executed

Command| Purpose
hostname| Identify system hostname
uname -a| Display kernel information
ip addr| Inspect network interfaces
ip route| Identify routing configuration
whoami| Identify current user
id| Inspect user and group privileges
ip -br addr| Display concise interface information
ss -tuln| Inspect listening sockets
sudo ss -tulpen| Inspect sockets with additional details

4. Findings

System Information

- Hostname: kali
- Kernel: 6.16.8+kali-amd64
- Architecture: x86_64

Network Configuration

- Interface: eth0
- Interface status: UP
- IPv4 address: 10.0.2.15
- Subnet prefix: /24
- Default gateway: 10.0.2.2
- Virtual networking: Consistent with VirtualBox NAT

User Information

- Username: cyberallady
- UID: 1000
- Primary GID: 1000
- Sudo group membership: Present

Listening Services

Both "ss -tuln" and "sudo ss -tulpen" displayed no listening socket entries during the assessment.

5. Security Observations

1. The network interface is active and has an assigned IPv4 address.
2. The system account has membership in the sudo group.
3. No listening TCP or UDP sockets were displayed during inspection.
4. The virtual machine uses a NAT-style network configuration.

6. Conclusion

The reconnaissance exercise successfully identified the operating system, kernel, network configuration, user identity, administrative group membership and listening socket status.

The practical provided experience with Linux system inspection and basic network reconnaissance.

7. Tools Used

- Kali Linux
- Linux Terminal
- Oracle VirtualBox
- Linux networking utilities

8. Ethical Statement

All observations were performed on my own controlled virtual laboratory environment. No unauthorized systems were accessed.

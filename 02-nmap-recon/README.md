Nmap Network Reconnaissance

1. Objective

To understand network port scanning and service detection using Nmap in a controlled Kali Linux laboratory.

2. Laboratory Environment

- Operating System: Kali Linux
- Nmap Version: 7.95
- Target: 127.0.0.1 (localhost)
- Test Service: Python HTTP Server
- Test Port: 8000

3. Commands Executed

Verify Nmap Installation

nmap --version

Start a Local HTTP Server

python3 -m http.server 8000 --bind 127.0.0.1

Perform Port Scanning

nmap -p 8000 127.0.0.1

Perform Service Version Detection

nmap -sV -p 8000 127.0.0.1

4. Findings

The initial localhost scan identified the host as active.

The subsequent port scan discovered:

- Port: 8000/tcp
- State: Open
- Service: HTTP

Service version detection identified:

- Software: SimpleHTTPServer 0.6
- Runtime: Python 3.13.9

5. HTTP Response Observations

The temporary HTTP server logged several HTTP requests.

Observed response codes included:

- 200: Successful request
- 404: Requested resource not found
- 501: Unsupported HTTP method

These responses were observed during the local testing session.

6. Security Observations

1. Nmap successfully identified an open TCP port.
2. Service detection identified the HTTP server implementation.
3. The HTTP server was bound to 127.0.0.1, restricting access to the local machine.
4. The temporary server was stopped after testing.

7. Conclusion

This exercise demonstrated how Nmap can identify open ports and detect services running on a target system.

It also provided practical experience with localhost scanning, HTTP services and interpreting network scan results.

8. Ethical Statement

All scanning activities were performed against my own controlled virtual laboratory environment.

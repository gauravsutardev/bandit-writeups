# OverTheWire Bandit: Level 0
### Establishing a Remote Connection with SSH

**Author:** Gaurav Sutar

## Overview

Bandit is a beginner-level wargame by OverTheWire that builds practical Linux skills for cybersecurity. The objective of Level 0 is to log in to a remote server using SSH.

## Background

Secure Shell (SSH) is a network protocol for accessing and managing remote systems. It encrypts the session, protecting credentials and commands from eavesdropping.

## Environment and Connection Details

I worked from a Kali Linux terminal. The level page provides the host (`bandit.labs.overthewire.org`), port (`2220`), username (`bandit0`) and password.

## Approach

I connected to the server with the following command and entered the password when prompted:

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

| Component | Purpose |
|---|---|
| `ssh` | Starts the SSH client |
| `bandit0` | User account on the remote system |
| `bandit.labs.overthewire.org` | Remote host |
| `-p 2220` | Connects on port 2220 instead of the default port 22 |

## Result

Authentication succeeded, and the `bandit0@bandit:~$` prompt confirmed an active session on the remote server.

![Successful SSH login](level0.png)

## Key Takeaways

- Connecting to a remote Linux system using SSH
- Specifying a non-default port with `-p`

## Security Relevance

SSH is central to Linux server administration, which also makes it a common target. Defenders monitor authentication logs for repeated failed logins, prefer key-based authentication and restrict who can connect.

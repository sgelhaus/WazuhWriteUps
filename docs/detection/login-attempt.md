# Login Attempt
## Wazuh Failed Login Attempts / Brute Force Investigation  
The objective of this lab is to demonstrate the Wazuh SIEM capabilities of monitoring and recording failed login attempts. This lab environment has three systems involved. The Wazuh Manager, Indexer, and Dashboard running from a Ubuntu VM. Second, A Wazuh Agent used as the target of these authentication attempts running from a Debian VM. Third, A Kali Linux which attempts authentication using an invalid username and password. 

```mermaid
flowchart TB
    subgraph HOST["Host Machine - VirtualBox"]
        subgraph VB["VirtualBox"]
            A[Ubuntu]
            B[Debian]
            C[Kali]
        end
    end
```

## Procedure 

Invoke the agent_control utility on the Wazuh Manager to list the currently connected agents. This is to be sure the Target agent is in the Active state.
```
/var/ossec/bin/agent_control -lc

Wazuh agent_control. List of available agents:
   ID: 000, Name: Ubuntu (server), IP: 127.0.0.1, Active/Local
   ID: 001, Name: Target, IP: any, Active
```
On Debian Target VM, open Wazuh’s configuration file to monitor the syslog file specifically. This will allow alerts for authentication login attempts to forward from the agent to the manager. Monitor the auth.log file for changes using the format of syslog. 
```
nano /var/ossec/etc/ossec.conf
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/auth.log</location>
</localfile>
```
Use the journalctl utility to monitor systemd logs on the target VM. Use flags to view new log entries in real time and filter results to only show those from the SSH service.
```
journalctl -f -u ssh
```
On the machine attempting to authenticate use the SSH protocol to attempt logins with wrong username and wrong password.
```
ssh wrong@192.168.1.212   
The authenticity of host '192.168.1.212 (192.168.1.212)' can't be established.
ED25519 key fingerprint is: SHA256:BvkhMl0k7X7z3p1Gt696T1ZeFexJbsprchIbB9XDvu0
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.1.212' (ED25519) to the list of known hosts.
wrong@192.168.1.212's password: 
Permission denied, please try again.
wrong@192.168.1.212's password: 
Permission denied, please try again.
wrong@192.168.1.212's password: 
wrong@192.168.1.212: Permission denied (publickey,password).
```
On the Target VM use the journalctl command from before to view the SSH authentication attempts from the systemd journal.
```
Nov 22 17:32:00 Target sshd-session[3931]: Connection closed by invalid user wrong 192.168.1.214 port 33522 [preauth]
Nov 22 17:32:01 Target sshd-session[3933]: Invalid user wrong from 192.168.1.214 port 37072
Nov 22 17:32:01 Target sshd-session[3933]: Failed none for invalid user wrong from 192.168.1.214 port 37072 ssh2
Nov 22 17:32:02 Target sshd-session[3933]: Failed password for invalid user wrong from 192.168.1.214 port 37072 ssh2
Nov 22 17:32:02 Target sshd-session[3933]: Failed password for invalid user wrong from 192.168.1.214 port 37072 ssh2
Nov 22 17:32:02 Target sshd-session[3933]: Connection closed by invalid user wrong 192.168.1.214 port 37072 [preauth]
Nov 22 17:32:03 Target sshd-session[3935]: Invalid user wrong from 192.168.1.214 port 37074
Nov 22 17:32:03 Target sshd-session[3935]: Failed none for invalid user wrong from 192.168.1.214 port 37074 ssh2
Nov 22 17:32:03 Target sshd-session[3935]: Failed password for invalid user wrong from 192.168.1.214 port 37074 ssh2
Nov 22 17:32:04 Target sshd-session[3935]: Failed password for invalid user wrong from 192.168.1.214 port 37074 ssh2
Nov 22 17:32:04 Target sshd-session[3935]: Connection closed by invalid user wrong 192.168.1.214 port 37074 [preauth]
```
Open the Wazuh dashboard. Navigate to Threat Intelligence > Threat Hunting then filter by Target agent and set the time range to the past couple of minutes.

![Login Attempt](/assets/LoginAttempt.png)   

| Field | Value |
|---|---|
| agent.ip | 192.168.1.212 |
| agent.name | Target |
| data.srcip | 192.168.1.214 |
| full_log | Nov 22 22:32:04 Target sshd-session[3935]: Failed password for invalid user wrong from 192.168.1.214 port 37074 ssh2 |
| location | Journald |
| rule.description | sshd: Attempt to login using a non-existent user |
| rule.id | 5710 |
| timestamp | Nov 22, 2026 @ 17:32:16.033 |

### Lessons Learned
In this hands-on lab, Wazuh was used as a Security Information and Event Management (SIEM) tool to detect, then record suspicious authentication attempts. This lab demonstrated how login attempts originate on the agent system, are collected by the Wazuh agent, and are forwarded to the SIEM manager for analysis.
The lab also demonstrated how details such as the agent name, rule ID, timestamps, and log entries are captured and organized in the Wazuh Manager.
After detection, appropriate next steps would include, determining whether the activity is suspicious, investigating events leading up to the security incident, and identifying appropriate mitigation measures.

# Login Attempt
## Wazuh Failed Login Attempts / Brute Force Investigation 

On Wazuh Manager Ubuntu VM
```
ubuntu@Ubuntu:~$ sudo /var/ossec/bin/agent_control -lc
[sudo: authenticate] Password:       

Wazuh agent_control. List of available agents:
   ID: 000, Name: Ubuntu (server), IP: 127.0.0.1, Active/Local
   ID: 001, Name: Target, IP: any, Active
```
On Target Debian VM
```
sudo nano /var/ossec/etc/ossec.conf
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/auth.log</location>
</localfile>
```
On Target Debian VM
```
sudo journalctl -f -u ssh
```
On Attacker Kali VM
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
On Target Debian VM 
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
On Wazuh Manager Ubuntu VM

Open the Wazuh dashboard.
Choose Threat Intelligence > Threat Hunting
Filter by Target Agent and set the time range to couple of minutes.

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
In this hands-on lab, Wazuh was used as an SIEM application to monitor and record suspect attempts to gain authentication. This lab shows how login attempts are captured and recorded in the Wazuh SIEM. This lab also showed how details such as agent, rule, timestamps, and logs are captured and organized. Detection here is the first step. Followups should include determining if the activity was suspect, actions that lead up to this security event, and mitigation steps. 

# Assessment
## Security Configuration Assessment
In the Wazuh dashboard navigate to Endpoint Security, then click Configuration Assessment. 
![Dashboard](/assets/SCA1.png)
### Policy 
Center for Internet Security Debian Linux 13 Benchmark
On the target agent run to see the yml location.
```
sudo ls /var/ossec/ruleset/sca/
cis_debian13.yml
```
Try to fix two issues from the Checks, UFW not installed and UFW not enabled.
![Dashboard](/assets/SCA2.png)

Begin installing ufw on the target agent.
```
sudo apt update && sudo apt install ufw
```
Debian's UFW package installs a systemd unit. However, installing the package does not automatically start the firewall. Enable the systemd unit to start at boot. This does not activate the firewall itself.

| Command | Purpose |
|---|---|
| `systemctl enable ufw` | Configures UFW to start automatically at boot |
| `systemctl is-enabled ufw` | Checks if UFW is configured to start at boot |
| `systemctl is-active ufw` | Checks if UFW systemd service is currently running |
| `ufw enable` | Activates ufw now + Configures UFW to start automatically when Linux boots |
| `ufw status` | Checks firewall status is active or inactive|

```
sudo systemctl enable ufw
```
Check that ufw is enabled on the target agent.
Responds with - enabled.
```
systemctl is-enabled ufw.service
enabled
```
On the target agent, restart the Wazuh agent service  to trigger the Configuration Assessment to rerun.
```
sudo systemctl restart wazuh-agent
```
However, the Wazuh dashboard is not showing ufw as enabled. Need to investigate further. 
![Dashboard](/assets/SCA3.png)
Look under the SCA, checks, Conditions for the failed check. This checks for 3 conditions.

| Condition | Desired Response | Actual Response |
|---|---|---|
| `systemctl is-enabled ufw.service` | enabled | enabled |
| `systemctl is-active ufw` | active | active |
| `ufw status` | active | command not found |


Is-active and is-enabled are responding correctly. But ufw status gives
```
ufw status
bash: ufw: command not found
```

```
debian@Target:~/Desktop$ ufw
bash: ufw: command not found
debian@Target:~/Desktop$ sudo /usr/sbin/ufw status
Status: inactive
```
The regular user's PATH did not include the location of the UFW executable. Rerunning the ufw command with sudo allowed it to locate then execute ufw.
Open firewall rule allowing incoming SSH connections to avoid accidentally locking yourself out of SSH once the firewall enables.
```
debian@Target:~/Desktop$ sudo ufw allow OpenSSH
[sudo] password for debian: 
Rules updated
Rules updated (v6)
```
ufw enable activates the firewall and configures it to start automatically at boot. Allow OpenSSH here first to avoid losing remote access.
```
debian@Target:~/Desktop$ sudo ufw enable
Firewall is active and enabled on system startup
debian@Target:~/Desktop$ sudo ufw status
Status: active

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere                  
OpenSSH (v6)               ALLOW       Anywhere (v6)
```
Restart Wazuh agent for the SCA to rerun.
```
sudo systemctl restart wazuh-agent
```
Now Wazuh dashboard shows both ufw is installed and ufw is enabled.
![Dashboard](/assets/SCA4.png)
### Lessons Learned
This lab demonstrates how Wazuh runs Security Configuration Assessments (SCA) against individual agents. The policy used was the Debian Linux 13 Benchmark from the Center for Internet Security (CIS), an industry recognized security standard. This policy is used to identify security configurations that do not match recommended checks. This demonstration shows 
 - Installing and enabling a service does not always mean it is properly configured. 
 - A service being enabled at boot does not necessarily mean it is functionality active.
 - Reviewing the individual failed conditions helps identify why the ufw command was failing. What resolved the targeted checks was installing UFW, enabling the firewall, and using sudo.
 
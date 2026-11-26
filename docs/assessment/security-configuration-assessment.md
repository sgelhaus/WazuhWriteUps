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
The postinst script starts the ufw service. But it does not enable the service.
Enable the UFW service.
```
sudo systemctl enable ufw
```
Check that ufw is enabled on the target agent.
```
sudo systemctl is-enabled ufw-service
```
Response is enabled.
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
| systemctl is-active | active | active |
| systemctl is-enabled ufw.service | enabled | enabled |
| ufw status | active | command not found |


Is-active and is-enabled are responding correctly. But ufw status gives.
```
ufw status
bash: ufw: command not found
```

```
debian@Target:~/Desktop$ ufw
bash: ufw: command not found
debian@Target:~/Desktop$ sudo /usr/sbin/ufw status
Status: inactive
debian@Target:~/Desktop$ ufw status
bash: ufw: command not found
debian@Target:~/Desktop$ sudo ufw allow OpenSSH
[sudo] password for debian: 
Rules updated
Rules updated (v6)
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
This lab demonstrates how Wazuh runs security configuration assessments against individual agents. The policy used was from the Center for Internet Security (CIS) Debian Linux 13 Benchmark, an industry recognized security standard used to identify security configurations that do not match policy recommended configurations. This demonstration shows that installing and enabling a service does not always mean it is properly configured. Investigating the individual SCA conditions helped identify why the ufw command was failing. By installing, enabling, and making the ufw command accessible within the agent's execution environment, all conditions are met allowing the benchmark check to pass.

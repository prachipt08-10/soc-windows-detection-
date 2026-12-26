# Windows Attack Detection with Wazuh and Sysmon

A home lab where I monitored a Windows 11 laptop with Wazuh and Sysmon, simulated attacker behaviour and investigated the alerts as a SOC analyst. All testing was done on my own machine.

## Lab setup
- Wazuh server in VirtualBox (host-only network)
- Windows 11 endpoint with Wazuh agent 4.9.2
- Sysmon 15.31 with the SwiftOnSecurity configuration

![Agent active](screenshots/fig0_agent_active.png)

## Results

| Test | Wazuh rule | Level | MITRE ATT&CK |
|---|---|---|---|
| New local user | 60109 | 8 | T1098 (T1136.001 also applies, my assessment) |
| Failed logons | 60122 | 5 | T1110.001 (my mapping) |
| Account lockout | 60115 | 9 | T1110.001 (my mapping) |
| Encoded PowerShell (`whoami`) | 92057 | 12 | T1059.001 |

The level 10 correlation rule 60204 did not appear in my test, probably because the failed logons came in two separate groups.

### 1. New user account
![New user alert](screenshots/fig1_new_user_alert.png)
![New user details](screenshots/fig2_new_user_details.png)

### 2. Password guessing and lockout
![Failed logons](screenshots/fig3_failed_logons.png)
![Account locked](screenshots/fig4_account_locked.png)

### 3. Encoded PowerShell command
![PowerShell alert](screenshots/fig5_powershell_alert.png)
![PowerShell details](screenshots/fig6_powershell_details.png)

## Troubleshooting
The first encoded command raised no alert. Sysmon had logged it, but the agent log showed no sign that the Sysmon channel was being read. After restarting the agent and repeating the test, rule 92057 fired.

## Recommendations
- Verify every new local account.
- Keep an account lockout policy and strong passwords.
- Review encoded PowerShell commands.
- Check the agent log to confirm each log source is being read.

## Cleanup
The test account was deleted after testing.

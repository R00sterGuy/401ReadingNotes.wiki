Alexander Echols

# Log Clearing: Clearing tracks.
Why it’s important.
Hackers tamper with logs for many reasons, as cyber security pros we need know what ways they tamper with logs and the reasons why they tamper with it.

1. Explain some specifics of why a hacker might want to clear log files to a family member. Do not use the example from the article.
A hacker would clear the logs to hide the fact that they have stolen data or installed some malware.
2. What are three methods by which you can clear logs in a Windows system?
We can use the clearlogs.exe file to clear security logs. The Meterpreter command ‘Meterpreter > clearev this will clear all security, application and system logs. Finally the Windows Event Viewer this is where we could see if the attacker has disabled auditing 
3. What are the four steps in the process of covering your tracks?
The 4 steps in the process of covering your tracks are;
* Disable Auditing
* Clearing logs
* Modifying logs
* Erasing Command History

## What I wanna know more about:
How do you clear the logs on a linux systems? 
Modifying logs - might need a text editor
Deleting Commands - if these are not cleared an investigator could use the history of entered bash commands on a linux system, these can be located at ~/.bash_histroy 
Alexander Echols
11 May 2019

# Amazons Amazing GuardDuty Guard
I can see the importance of understanding the Amazon GuardDuty, if we are attempting to monitor our network, doing so with guardDuty seems like it centralizes a large number of logs
1. some of the IoCs that GaurdDuty can detect are privilege escalation, communication w/ malicious IP addresses, discovery of unusual patterns of login events on our database, and use of exposed credentials.
1. some of the data sources used by guardDuty are lists of malicious IP addresses, machine lerning to id the unexpected activity within AWS environments
1. GuardDuty uses a suite of access behaviors to spot malicious activity, some are:
* User and Entity Behavior Analytics (UEBA): used to establish a baseline of normal behacior for users, roles, and entities w/in AWS
* Anomaly Detection: compares real-time activities against established baseline and behavior models
* Threat Intelligence integration: this will cross-references observed activities against known indicators of compromise (IoCs)

## Things I wanna know more about:
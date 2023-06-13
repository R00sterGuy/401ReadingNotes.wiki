# Mimikatz always passing the buck (creds)
This one is a good one to know as Mimikatz was originally created to help shore up security what ended up happening was that Mimikatz became one of the most widely used tools by threat actors to steal sign in credentials, this shows the usefulness of the tool for both nefarious actors and pen testers.
1. Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.
**Pass-the-hash**: Attackers pass the hash string that windows uses to store the password as a string to the target device to log in. no cracking needed.
**Pass-the-ticket**: newer windows store passwords in  construct called a ticket, Mimigatz can pass that ticket (usually a Kerberos ticket) to another computer/device and log in with that user’s ticket. 
**Overpass-the-hash(pass-the-key)**: similar to **Pass-the-hash**  but passes a unique key obtained from a DC to impersonate a user.
**Kerberoast golden tickets**: This is a **Pass-the-ticket** for a specific hidden account called KRBTGT. This account encrypts all of the other tickets, which provides attackers w/ non-expiriring domain admin creds.
**Kerberoast silver ticket**: a **pass-the-ticket** that takes adv of a windows feature that makes it easy to use services on the network. This will grant a user a TGS (ticket-granting server) ticket and since microsoft doesn’t always check a TGS after it’s issued one could easily slip past any safeguards
**Pass-the-cache**: This is a **pass-the-ticket** but for saved encrypted login data on Mac/UNIX/Linux systems
2. What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.
* Change admin privileges: Limiting admin privileges to only users who need them
* Change caching policy: turning off windows password caching 
* Turn off debugging privileges: Debugging settings can be exploited 
* Increase local security authority: additional LSA configuration items to help reduce the attack surface area
## Things I wanna know more!
What other tools used by actors was originally built to defend against threat actors?


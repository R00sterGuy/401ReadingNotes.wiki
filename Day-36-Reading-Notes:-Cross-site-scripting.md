# XSS with w3af, DVWA…. WHAT!!!!!
this is a big  deal to know, as most attackers will be utilizing cross site scripting to do remote attacks.
1. Explain how a cross-site scripting attack works in non-technical terms.
You go to google everyday, imagine one day a malicious actor was able to put some of their own code into googles. Now when you visit google.com that malicious actors code starts documenting what you search and steal your info.
2. What are the three types of XSS attacks?
* Reflected XSS: Malicious script comes from the current HTTP request.
* Stored XSS: comes from the website’s database.
* DOM-based XSS: vulnerability exists in client-side code rather than server side.
3. If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
* Impersonate or masquerading as the victim user
* Carry out any action that the user is able to perform
* Read any data that the use is able to access.
* Capture the user’s login credentials
* Perform virtual defacement of the website
* Inject trojan functionality into the website
4. What are some security controls that can be implemented to prevent XSS attacks?
* Filter input on arrival: 
* Encode Data on output:
* Use appropriate response headers:
* Content Security Policy:

## Things I wanna know more about.
Alexander Echols
22 April 2023
# PK What?
So PKIs are an important part of cybersecurity, we use them to protect traffic between your browser and the server you are accessing. That means we are going to be dealing with them daily and that is reason enough to learn about them.
1. The main components of a PKI are:<br>
**Certificate Authority**(CA) used to authenticate a users digital IDs, this could be individuals, computers, or any other entities involved.<br>
**Registration Authority** Handles authorization through digital certificates for special users or organizations.<br>
**Digital Certifications**
2. A PKI sorta works like a crossing guard, see a PKI will make sure the data traveling back and forth betwixt your browser and the web server is safe, if that data is not safe, the PKI will not let that data cross the street (or internet).
3. The main weakness of the PKI is that any certificate authority can sign a cert for any entity. If that CA is compromised it could be used to issue fraudulent or fake certs that could then be trusted by an unexpected victim. 

## Things I wanna know more about.
what is X.509? the standard machine-readable certificate format for certificate documents.
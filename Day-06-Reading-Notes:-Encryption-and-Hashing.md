Alexander Echols
23 April 2023

# Data File Encryption: I cant read that.
Understanding the CIA triad and how to secure each aspect of it is crucial to being an effective Cybersecurity professional. On top of that we will be using hashes and we should understand what their limits are and which ones are still considered secure. 

1. **Confidentiality:** act of restricitng access or knowledge of certain pieces of info to certain individuals. So I would limit the access to sensitive or secure files and data on the server by setting user accounts to have the appropriate permissions, role-based access controls would be implemented and I would set the files with sensitive information to be encrypted. <br>
**Integrity:** prevention of data from being tampered with, so I would implement file permissions to restrict write access, keep all the software involved up to date, and set up a data backup and recovery procedure. I would also set up and utilize secure file transfer protocols (I.E. FTPS, HTTPS, SFTP, WebDAVs, etc).<br> **Availability:** keeping data accessible when it is required. To be sure the data stays available I would set up a High Availability(HA) cluster redundancy and failover mechanism(I. E. secondary server that works the same or a server that can take over in the event of a fail) keep the server monitored with a similar powershell script we created in class, and ensure the disaster recovery and business continuity plans are in place to minimize downtime as much as possible in the event of a natural (or unnatural) disaster.
2. Converts a password into a large collection of letters and numbers to then store this password in a way that is unreadable
3. Encryption works both ways while hashing only works in one direction. One can use a key and decrypt an encrypted password while a hashed password can not be unhashed. 

Things I wanna know more!!!
How do I hash in different algorithms?
* use the following command on a windows machine, after the -Algorithm flag type out the hash algorithm you want
* Get-FileHash C:\path\to\file.iso -Algorithm SHA256
* for a mac
* md5 /path/to/file
* shasum /path/to/file for SHA-1
* shasum -a 256 /path/to/file for SHA-256
* In a Linux simialarly to mac you put the algrothim in the front of the file path
* md5sum /path/to/file
* sha1sum /path/to/file
* sha256sum /path/to/file <br>
what are SHA384, SHA512, MACTripleDES, & RIPEMD160 levels of hash used for?
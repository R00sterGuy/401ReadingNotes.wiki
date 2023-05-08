Alexander Echols
07 May 2023

# Capital One, Almost Capital None
As Cybersecurity professionals in training it would seem like a brilliant idea to study attack methods from previous attacks to understand how the enemy thinks.
1. The 3 commands used in the attack are:
    * Get Credentials - obtained security creds knows as ****-WAF-Role account (an IAM account)
    * List Buckets - used the accessed account to list the files and folds (or buckets)
    * Download Files - downloaded the files that were accessed and listed.
2. It was a misconfiguration on the Web Application Firewall (WAF) that allowed the attacker to access info about the EC2 instance and preform a Serverd-side Request Forgery. The rule basically made it so anyone with an IAM role could access the s3 buckets
3. Automate specific actions taken on S3 resources with CloudTrail, CloudWatch, or Lambda.
Clean up unused cloud resources leftover from prior development or production debugging efforts.

## Things I wanna know more
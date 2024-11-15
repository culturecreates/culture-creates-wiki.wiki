Steps:
1. Log-in to Lightsail https://lightsail.aws.amazon.com/ls/webapp/home/instances
2. Open an SSH session on the server `corporate-website-new`
3. Run the Bitnami HTTPS Configuration Tool with the command `$ sudo /opt/bitnami/bncert-tool`
4. Follow the instructions to configure the domains [www.culturecreates.com culturecreates.com]
5. Do not use redirection for culturecreates.com to www.culturecreates.com or vice versa
6. When prompted for an email use admin@culturecreates.com 
7. Test by visiting culturecreates.com and looking at the Let's Encrypt certificate




## Hosting Diagram using CloudFront and Route 53

**REMOVED 15-NOV-2024**: Gregory removed the CloudFront distribution. culturecreates.com A record points directly to the Lightsail instance. 
The CloudFront distribution can be added back if the Lightsail instance needs extra protection from malicious bots.

![](https://github.com/culturecreates/culture-creates-wiki/blob/main/Corpo%20Website%20Hosting%20Diagram.drawio.png)

[edit](https://app.diagrams.net/#Hculturecreates%2Fculture-creates-wiki%2Fmain%2FCorpo%20Website%20Hosting%20Diagram.drawio#%7B%22pageId%22%3A%2266U-YrVXCCfPf5cJQVHg%22%7D) 

Note: AWS SSL certificate for the corpo website using Cloudfront are listed in the AWS Certificate Manager for region N. Virginia. and has and ID 579194b9-b0d7-43e9-ae0d-231d90f6a4a7. These are renewed automatically by AWS. Only the SSL certificate running on Lightsail (Bitnami) instance are "Let's Encrypt" and are renewed using the automatic script bitnami/bncert-tool every 3 months. 
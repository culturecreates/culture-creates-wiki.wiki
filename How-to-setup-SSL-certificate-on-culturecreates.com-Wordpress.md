Steps:
1. Log-in to Lightsail https://lightsail.aws.amazon.com/ls/webapp/home/instances
2. Open an SSH session on the server wordpress-culture-creates-corpo-2
3. Run the Bitnami HTTPS Configuration Tool with the command `$ sudo /opt/bitnami/bncert-tool`
4. Follow the instructions to configure the domains [origin.culturecreates.com www.culturecreates.com culturecreates.com]
5. Do not use redirection for culturecreates.com to www.culturecreates.com or vice versa
6. When prompted for an email use admin@culturecreates.com 
7. Test by visiting culturecreates.com and looking at the Let's Encrypt certificate

## Hosting Diagram using CloudFront and Route 53

![](https://github.com/culturecreates/culture-creates-wiki/blob/main/Corpo%20Website%20Hosting%20Diagram.drawio.png)

[edit](https://app.diagrams.net/#Hculturecreates%2Fculture-creates-wiki%2Fmain%2FCorpo%20Website%20Hosting%20Diagram.drawio#%7B%22pageId%22%3A%2266U-YrVXCCfPf5cJQVHg%22%7D) 
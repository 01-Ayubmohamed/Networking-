# Networking Assignment — DevOps Learning,
This project demonstrates core networking concepts by deploying a web server in AWS and making it accessible via a custom domain using DNS routing.

---
### Objective,
Purchase a domain on Cloudflare, then launch an EC2 instance on AWS. Acces Ec2 instance using SSH and install NGINX. Finally inside your domain host create an A Record and assign it to your EC2.   

---
## What I Built
Registered a domain
Launched an EC2 instance (Amazon Linux 2 / Ubuntu)
Installed and configured NGINX
Created a DNS record pointing to the EC2 public IP

Website successfully loading through the domain 
Domain used: Ayubcoderco.org
EC2 Public IPv4: http://13.51.193.166/

---
## What I Learned
Concept | What I understand now 
|--------|----------------------|
IP Addressing | Uniquely identifies devices on a network
Nginx         |  A reverse proxy that delivers websites and forwards all request to your application 
EC2           |  A computing resources that allows yout to virtulise on the cloud without a need for physical hardware. 

DNS | Translates domain names into IP addresses
Ports | Allow communication to services (HTTP → port 80) 
Routing | How traffic moves across networks 
Firewalls / Security Groups | Control what traffic is allowed
---
## Screenshots 

### Nginx welcome page
![ngnix-screenshots](nginx-screenshots.png)


---

### Commands Used,
Install and run NGINX,
```bash
sudo yum install -y nginx        # (Amazon Linux)
sudo systemctl enable nginx
sudo systemctl start nginx
 


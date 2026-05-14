- This is how my demo is currently running at [[morpheus-md.cloud](https://morpheus-md.cloud/)](https://morpheus-md.cloud/)
- VPS stands for a Virtual Private Server, basically a server you rent.
- You would also need to buy a domain name if you want to use this method as running a server directly on an IP isn't ideal.

I am following [[this guide by Corey Schafer](https://github.com/CoreyMSchafer/FastAPI-18-Deployment-VPS/blob/main/vps_setup.txt)](https://github.com/CoreyMSchafer/FastAPI-18-Deployment-VPS/blob/main/vps_setup.txt) on how to setup a VPS for FastAPI apps but with some modifications of my own.

His app was running directly on the server (bare metal deployment) while we are going to be using Docker.

Even though I would love to say _I use Arch btw_ for my server, it isn't the industry standard for servers due to its rolling release nature. It would be a hassle to maintain needing to update the system regularly.

Also most guides like the one mentioned above use Ubuntu for running servers so it is easier to find resources to learn.

Hence we are sticking to Ubuntu.

At the time of writing this tutorial I am using Ubuntu 24.04 LTS.

Use the latest Ubuntu LTS release available when you are reading this tutorial and everything should work.

I bought my VPS from Hostinger mainly because of localized servers where I live but you can also look into other options such as:

- Linode
- DigitalOcean
- Hetzner
- Vultr
- AWS Lightsail

For my domain I also went with Hostinger as it came with a free domain for 1 year.

Use whatever provider you want such as Namecheap or others.

---

# Why Are We Using Docker?

I will give you my experience on first. I did try to run my app on bare metal first like Corey Schafer's tutorial. But the problem is that my project isn't just a FastAPI Project.

For the frontend we are using HTMX. 
Basically my project structure includes the following folders:
- `backend`
- `frontend`
- `template`

Now do notice my `backend` folder is where the python backend is. We do not have it in the root directory. This lead to file mismatches as I tried to use nginx and other things and it was a big mess.

This is exactly where Docker comes in. It's basically a container. Has all the dependencies and paths pre configured. Think of it as a Virtual Machine but way lighter. This solves the problem of paths and dependencies.

I do not have to depend on how I host it. I can make sure I can run the WebApp using docker on my system. And I need to use the same docker image for deployment.

I basically packaged in all the dependencies inside the docker image.

---

# Final Architecture

- Thus this is what we have finally

```mermaid
graph TD
    A[Browser] --> B["NGINX (HTTPS + Reverse Proxy)"]
    B --> C[Docker Container]
    C --> D[FastAPI App]
```

**NGINX** handles:
- HTTPS
- SSL certificates
- reverse proxying
- security headers
- domain routing

**FastAPI** handles:
- the web application itself
- HTMX endpoints
- PDF generation
- AI integration

**Docker** handles:
- packaging the runtime
- dependency management
- process isolation
- reproducible deployments

---

# 1. Creating The VPS

- Get a VPS from your provider.
- Use the lowest tier one to save money, Morpheus MD is a lightweight app.
- Choose a server location where you expect most of your users to exist.

Once created, your provider should give you:
- a public IP address
- a root password
- SSH access

---

# 2. Initial Login

Copy your VPS public IP from your provider dashboard.

From your Linux/macOS terminal:

```bash
ssh root@YOUR_IP_ADDRESS
```

We are currently logging in as the `root` user.

This is the first and last time we should be doing this.

The root user basically has unlimited power over the entire system.

---

# 3. Initial System Update

Now lets update Ubuntu.

```bash
apt update && apt upgrade -y
```

We do not use `sudo` here because:

- we are already logged in as root
- root already has admin permissions

You may be prompted about modified config files such as:

```text
/etc/ssh/sshd_config
```

Since this is a fresh install:

Accept the maintainer's version.

---

# 4. Creating A Non-Root User

We never want to daily-drive the server as the root user.

If someone compromises your account while you are root:

They basically own the server.

So lets create a normal user.

## Create User

```bash
adduser your_username
```

Enter a strong password when prompted.

This becomes your user's password.

## Give User `sudo` Privileges

```bash
usermod -aG sudo your_username
```

This allows your user to perform admin actions when needed.

## Verify User Permissions

```bash
groups your_username
```

You should see something similar to:

```text
your_username : your_username sudo
```

# 5. Setting Up SSH Keys

Passwords are weak compared to SSH keys.

We are going to:

- generate an SSH key locally
- add it to the server
- disable password login entirely

This massively improves security.

---

## Generate SSH Key On Your LOCAL Machine

Do NOT run this on the VPS.

Run this on your laptop/desktop.

```bash
ssh-keygen -t ed25519 -C "YourName - DeviceName"
```

Example:

```bash
ssh-keygen -t ed25519 -C "Bhaswar - Desktop"
```

You can press Enter for the default save location.

You should also use a strong passphrase.

---

## Copy SSH Key To VPS

Still on your local machine:

```bash
ssh-copy-id your_username@YOUR_IP_ADDRESS
```

Enter your VPS password when prompted.

---

## Test SSH Login

```bash
ssh your_username@YOUR_IP_ADDRESS
```

If successful:

You should be able to login without entering the VPS password.

You may still be asked for your SSH key passphrase.

That is normal.

---

# 6. Hardening SSH

Now lets disable insecure SSH features.

Edit SSH configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Find and modify these values:

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
PermitEmptyPasswords no
KbdInteractiveAuthentication no
```

Save and exit.

---

## Restart SSH

```bash
sudo systemctl restart ssh
```

IMPORTANT:

Before closing your current terminal:

Open a NEW terminal and test SSH login again.

```bash
ssh your_username@YOUR_IP_ADDRESS
```

If this works:

You are safe.

---

# 7. Configuring Firewall (UFW)

Ubuntu ships with UFW which is a beginner-friendly firewall.

We are going to:

- block most incoming traffic
- only allow what we actually need

---

## Install UFW

```bash
sudo apt install ufw -y
```

---

## Configure Default Rules

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

---

## Allow Required Ports

Allow SSH:

```bash
sudo ufw allow ssh
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

---

## Enable Firewall

```bash
sudo ufw enable
```

Verify:

```bash
sudo ufw status verbose
```

---

# 8. Installing Fail2Ban

Fail2Ban protects against brute force login attacks.

Install:

```bash
sudo apt install fail2ban -y
```

Enable:

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

Verify:

```bash
sudo systemctl status fail2ban
```

---

# 9. Installing NGINX

NGINX is our reverse proxy.

It will:
- handle HTTPS
- manage SSL certificates
- proxy traffic into our Docker container

---

## Install NGINX

```bash
sudo apt install nginx -y
```

---

## Enable NGINX

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

Verify:

```bash
systemctl status nginx
```

---

## Test NGINX

Visit your server IP in the browser:

```text
http://YOUR_IP_ADDRESS
```

You should see the default NGINX welcome page.

---

# 10. Pointing Your Domain To The VPS

In your domain provider dashboard:

Create two A records.
Delete any older records you have had.

---

## Root Domain

```text
Type: A
Host: @
Value: YOUR_SERVER_IP
```

---

## WWW Subdomain

```text
Type: A
Host: www
Value: YOUR_SERVER_IP
```

DNS propagation can take a while.

Usually:
- 5 minutes
- to a few hours (48 hours even if you're unlucky)

For me it took less than a minute. Ask which lottery tickets to buy if you meet me😎.

---

## Verify DNS

```bash
dig yourdomain.com +short
```

You should see your VPS IP.

---

# 11. Installing SSL Certificates (Let's Encrypt)

HTTPS is mandatory nowadays.

We are going to use:

- Certbot
- Let's Encrypt

which are free.

---

## Install Certbot

```bash
sudo apt install snapd -y

sudo snap install core
sudo snap refresh core

sudo snap install --classic certbot

sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

---

## Generate SSL Certificate

Replace with your actual domain:

```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

Follow the prompts.

If successful:

Your site now supports HTTPS.

---

# 12. Installing Docker

Now comes the important part.

We are NOT going to:
- install Python manually
- install `uv` manually
- install `pandoc` manually
- setup virtual environments manually

Docker handles all of this for us.

---

## Install Docker

```bash
sudo apt update
sudo apt install docker.io docker-compose -y
```

---

## Enable Docker

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Verify:

```bash
docker --version
docker-compose --version
```

You should see something like:

```text
Docker version 29.x.x
```

---

## Allow Current User To Use Docker

Without this we would need `sudo` every time.

```bash
sudo usermod -aG docker $USER
```

IMPORTANT:
Logout completely:

```bash
exit
```

Then SSH back into the VPS.
Verify:

```bash
docker ps
```

without `sudo`.

---

# 13. Cloning Morpheus MD

We are going to keep the project inside:

```text
/var/www/morpheus_md
```

---

## Create Project Directory

```bash
cd /var/www

sudo mkdir morpheus_md
sudo chown -R $USER:$USER /var/www/morpheus_md
```

---

## Clone Repository

```bash
cd /var/www/morpheus_md

git clone https://github.com/YOUR_USERNAME/morpheus_md.git .
```

The trailing `.` means:

Clone directly into the current folder.

---

# 14. Configuring Environment Variables

Create the environment file:
```bash
nano backend/.env
```
- Go to [[Google AI Studio](https://aistudio.google.com/)](https://aistudio.google.com/) and get your free API key
- Add your Gemini API key:
```env
GOOGLE_API_KEY=your_actual_key_here
```

Save and exit.

---

# 15. Docker Compose

The repository already ships with a `docker-compose.yml` file

This file defines:

- the Docker image
- ports
- environment variables
- restart behavior

---

# 17. Pulling The Docker Image

Now lets pull the prebuilt Docker image.

```bash
docker-compose pull
```

This downloads the latest image from GitHub Container Registry.

---

# 18. Starting The Container

```bash
docker-compose up -d
```

The `-d` means:

Detached mode.

The container runs in the background.

---

## Verify Container Is Running

```bash
docker ps
```

You should see something like:

```text
0.0.0.0:8000->8000/tcp
```

This means:

- Docker container is running
- FastAPI is running inside the container
- port 8000 is exposed correctly

---

# 19. Testing The Container Directly

Before involving NGINX:
Lets verify the app itself works.

```bash
curl http://127.0.0.1:8000
```

You should receive HTML output.
If this works:
The Docker deployment is functioning correctly. Yay🎉

---

# 20. Configuring NGINX Reverse Proxy

Edit your NGINX site config:
```bash
sudo nano /etc/nginx/sites-available/yourdomain.com
```

Replace everything with:
```nginx
# Redirect www HTTPS -> non-www HTTPS
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name www.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    return 301 https://yourdomain.com$request_uri;
}

# Redirect HTTP -> HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name yourdomain.com www.yourdomain.com;

    return 301 https://yourdomain.com$request_uri;
}

# Main HTTPS Server
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;

    # Reverse Proxy To Docker Container
    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_connect_timeout 120s;
        proxy_send_timeout 120s;
        proxy_read_timeout 120s;
    }

    client_max_body_size 10M;
}
```

---

## Test NGINX Configuration

```bash
sudo nginx -t
```

If successful:

```bash
sudo systemctl reload nginx
```

---

# 21. Final Test

Visit:

```text
https://yourdomain.com
```

Verify:

- homepage loads
- CSS loads
- HTMX works
- PDF generation works
- AI formatting works

If all of these work:

Congratulations. You have your very own Website hosting Morpheus MD to share with all your users.

---

# Updating Morpheus MD

This is the nice part about Docker.
We no longer need:
- `uv` sync
- Python dependency debugging
- manual rebuilds on the VPS

After pushing a new Docker image:

```bash
cd /var/www/morpheus_md

docker-compose pull

docker-compose up -d
```

Done.

That is your deployment workflow now.

---

# Useful Commands

- View Running Containers
```bash
docker ps
```

- View Logs
```bash
docker-compose logs
```

- View live logs:
```bash
docker-compose logs -f
```

- Restart Containers
```bash
docker-compose restart
```

- Stop Containers
```bash
docker-compose down
```

-  Pull Latest Images
```bash
docker-compose pull
```

- Recreate Containers
```bash
docker-compose up -d
```
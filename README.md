# HNG DevOps Stage 0 — Linux Server Setup & Nginx Configuration

**HNG Username:** Vamesvic
**Track:** DevOps
**Stage:** 0

---

## 🌐 Live URLs

- **Website:** https://vamesvic-hng.mooo.com
- **API:** https://vamesvic-hng.mooo.com/api

---

## 📋 What I Did

### 1. Server Setup
- Provisioned an AWS EC2 instance (Amazon Linux 2)
- Created non-root user hngdevops with sudo privileges
- Configured passwordless sudo for /usr/sbin/sshd and /usr/sbin/ufw
- Disabled root SSH login
- Disabled password-based SSH authentication

### 2. Firewall Configuration
- Installed and configured UFW
- Allowed only ports 22 (SSH), 80 (HTTP) and 443 (HTTPS)
- Blocked all other ports

### 3. Nginx Configuration
- Installed Nginx
- Configured / to serve static HTML page with HNG username
- Configured /api to return JSON response with correct Content-Type

### 4. SSL Certificate
- Obtained valid SSL certificate from Let's Encrypt using Certbot
- Configured HTTP to HTTPS redirect with 301

---

## 🔧 Commands Used

### Create hngdevops user:
```bash
sudo useradd -m -s /bin/bash hngdevops
sudo usermod -aG wheel hngdevops
sudo bash -c 'echo "hngdevops ALL=(root) NOPASSWD:/usr/sbin/sshd,/usr/sbin/ufw" >> /etc/sudoers'
```

### Configure UFW:
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw --force enable
```

### Install Nginx:
```bash
sudo amazon-linux-extras install nginx1 -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

### Get SSL Certificate:
```bash
sudo certbot --nginx -d vamesvic-hng.mooo.com \
  --non-interactive --agree-tos \
  --email victoroluwaseyi2018@gmail.com \
  --redirect
```

---

## Requirements Checklist

| Requirement | Status |
|-------------|--------|
| hngdevops user created | Done |
| Passwordless sudo for sshd and ufw | Done |
| Root SSH login disabled | Done |
| Password SSH disabled | Done |
| UFW active ports 22 80 443 only | Done |
| Nginx serving HTML at / | Done |
| Nginx serving JSON at /api | Done |
| SSL certificate from Lets Encrypt | Done |
| HTTP redirects to HTTPS with 301 | Done |
| username Vamesvic in JSON | Done |

---

## Author

**Victor Oluwaseyi Akindiose**
Cloud Engineer | Lagos, Nigeria
- Portfolio: https://vames1.github.io
- GitHub: https://github.com/vames1

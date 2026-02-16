# 🚀 Docker Based Production & Staging Setup (Apache Reverse Proxy + SSL)

This project demonstrates how to run **Production and Staging environments** using:

* Docker
* Docker Compose
* Apache Reverse Proxy
* Let's Encrypt SSL
* Separate ports for prod & stag

---

# 📁 Project Structure

```
abhi16feb26/
│
├── prod_test_app/
│   └── index.html
│
├── stag_test_app/
│   └── (cloned project files)
│
├── Dockerfile
├── docker-compose.prod.yml
└── docker-compose.stag.yml
```

---

# 🐳 Dockerfile

```Dockerfile
FROM ubuntu:latest

RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean

EXPOSE 80

CMD ["apache2ctl", "-D", "FOREGROUND"]
```

---

# 🟢 Production Docker Compose

File: `docker-compose.prod.yml`

```yaml
version: "3.8"

services:
  prod_test_app:
    build: .
    container_name: prod_test_app
    ports:
      - "8081:80"
    volumes:
      - ./prod_test_app:/var/www/html
    environment:
      - ENV=production
```

Run Production:

```bash
docker-compose -f docker-compose.prod.yml up -d --build
```

---

# 🟡 Staging Docker Compose

File: `docker-compose.stag.yml`

```yaml
version: "3.8"

services:
  stag_test_app:
    build: .
    container_name: stag_test_app
    ports:
      - "8082:80"
    volumes:
      - ./stag_test_app:/var/www/html
    environment:
      - ENV=staging
```

Run Staging:

```bash
docker-compose -f docker-compose.stag.yml up -d --build
```

---

# 🌐 Direct Container Access

```
http://SERVER-IP:8081  → Production
http://SERVER-IP:8082  → Staging
```

Example:

```
http://167.86.88.33:8081
http://167.86.88.33:8082
```

---

# 🔐 Apache Reverse Proxy Configuration

## Enable Required Modules

```bash
a2enmod ssl
a2enmod proxy
a2enmod proxy_http
systemctl restart apache2
```

---

# 🔵 Production Domain Config

## HTTP → HTTPS Redirect

```apache
<VirtualHost *:80>
    ServerName prod.soft84ya.shop
    Redirect permanent / https://prod.soft84ya.shop/
</VirtualHost>
```

## HTTPS Reverse Proxy

```apache
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName prod.soft84ya.shop

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/prod.soft84ya.shop/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/prod.soft84ya.shop/privkey.pem
    Include /etc/letsencrypt/options-ssl-apache.conf

    ProxyPreserveHost On
    ProxyPass / http://localhost:8081/ nocanon
    ProxyPassReverse / http://localhost:8081/

</VirtualHost>
</IfModule>
```

---

# 🟡 Staging Domain Config

## HTTP → HTTPS Redirect

```apache
<VirtualHost *:80>
    ServerName stag.soft84ya.shop
    Redirect permanent / https://stag.soft84ya.shop/
</VirtualHost>
```

## HTTPS Reverse Proxy

```apache
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName stag.soft84ya.shop

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/stag.soft84ya.shop/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/stag.soft84ya.shop/privkey.pem
    Include /etc/letsencrypt/options-ssl-apache.conf

    ProxyPreserveHost On
    ProxyPass / http://localhost:8082/ nocanon
    ProxyPassReverse / http://localhost:8082/

</VirtualHost>
</IfModule>
```

---

# 🔐 SSL Certificate (Let's Encrypt)

Install certificate using Certbot:

```bash
apt install certbot python3-certbot-apache -y
certbot --apache -d prod.soft84ya.shop
certbot --apache -d stag.soft84ya.shop
```

---

# 🧪 Verification Commands

Check containers:

```bash
docker ps
```

Check Apache config:

```bash
apachectl configtest
```

Restart Apache:

```bash
systemctl restart apache2
```

---

# ✅ Final Architecture

```
Internet
   ↓
Apache (80 → 443 redirect)
   ↓
SSL VirtualHost
   ↓
Reverse Proxy
   ↓
Docker Container
```

---

# 🎯 Result

* Production → https://prod.soft84ya.shop
* Staging → https://stag.soft84ya.shop
* Separate containers
* Separate ports
* Separate volumes
* SSL enabled
* Reverse proxy configured

---

# 👨‍💻 Author

Abhishek Chaurasia
DevOps & Backend Learning Project

---

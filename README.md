# Secure-Nextcloud Deployment on Raspberry Pi Using Apache and VPN
This project demonstrates the deployment of a self-hosted Nextcloud server on a Raspberry Pi using a traditional Linux stack without Docker. The setup uses Apache, MariaDB, and PHP, and is designed with security-first principles in mind.

A professional, minimal, and secure guide to self‑hosting **Nextcloud on a Raspberry Pi** using **Apache, PHP, and MariaDB**, with access restricted **only through a VPN (Tailscale)**.

This setup avoids Docker entirely to keep things transparent, debuggable, and production‑like — ideal for learning Linux administration and self‑hosting fundamentals.

---

## Architecture Overview
<img width="307" height="436" alt="image" src="https://github.com/user-attachments/assets/54b65f77-6bca-469a-9d20-0a416c8b1837" />


**Key idea:** Nextcloud is **never exposed directly** to the public internet. Access is only possible after authenticating into the VPN.

---

## Hardware & OS

* Raspberry Pi 5
* External storage (USB SSD / HDD recommended)
* Raspberry Pi OS (64‑bit)

```bash
sudo apt update && sudo apt upgrade -y
```

---

## Step 1: Install Required Packages

### Apache

```bash
sudo apt install apache2 -y
sudo systemctl enable apache2
```

### MariaDB

```bash
sudo apt install mariadb-server -y
sudo mysql_secure_installation
```

### PHP & Extensions

```bash
sudo apt install php php-cli php-fpm php-mysql php-gd php-curl \
php-zip php-xml php-mbstring php-bz2 php-intl php-imagick -y
```

---

## Step 2: Database Setup for Nextcloud

```bash
sudo mariadb
```

```sql
CREATE DATABASE nextcloud;
CREATE USER 'nextclouduser'@'localhost' IDENTIFIED BY 'STRONG_PASSWORD';
GRANT ALL PRIVILEGES ON nextcloud.* TO 'nextclouduser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## Step 3: Download & Install Nextcloud

```bash
cd /var/www/
sudo wget https://download.nextcloud.com/server/releases/latest.tar.bz2
sudo tar -xvf latest.tar.bz2
sudo chown -R www-data:www-data nextcloud
sudo chmod -R 750 nextcloud
```

---

## Step 4: Apache Configuration

### Enable Required Modules

```bash
sudo a2enmod rewrite headers env dir mime ssl
sudo systemctl restart apache2
```

### Virtual Host

```bash
sudo nano /etc/apache2/sites-available/nextcloud.conf
```

```apache
<VirtualHost *:80>
    ServerName raspberrypi
    DocumentRoot /var/www/nextcloud

    <Directory /var/www/nextcloud/>
        Require all granted
        AllowOverride All
        Options FollowSymLinks MultiViews
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/nextcloud_error.log
    CustomLog ${APACHE_LOG_DIR}/nextcloud_access.log combined
</VirtualHost>
```

```bash
sudo a2ensite nextcloud.conf
sudo a2dissite 000-default.conf
sudo systemctl reload apache2
```

---

## Step 5: Initial Web Setup

Access **only from inside the VPN**:

```
http://<tailscale-ip>
```

* Create admin account
* Use database credentials created earlier
* Data directory can be moved to external drive (recommended)

---

## Step 6: VPN‑Only Access (Tailscale)

### Install Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

### Verify Access

```bash
ip a | grep tailscale
```

Use the **100.x.x.x** address to access Nextcloud.

---

## Step 7: Lock Down Public Access

### Firewall (UFW)

```bash
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow from 100.64.0.0/10
sudo ufw enable
```

No router port‑forwarding required.

---

## Why VPN Instead of Port Forwarding

* No exposed attack surface
* No TLS cert headaches
* No brute‑force attempts
* Zero‑trust access model

Only authenticated devices can even *see* the service.

---

Ensure correct ownership:

```bash
sudo chown -R www-data:www-data /var/www/nextcloud
```

---

## Optional Hardening

* Fail2Ban
* Security headers
* Cron jobs via systemd
* Automated backups

---

## Final Notes

This setup mirrors real‑world Linux hosting:

* No containers
* Full control
* Easy debugging
* Secure by design

Perfect for learning, homelabs, and private cloud storage.

---

## License

MIT

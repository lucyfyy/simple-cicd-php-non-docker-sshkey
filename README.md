
# Dokumentasi CI/CD tanpa Docker

Sebuah dokumentasi CI/CD tanpa containerized aplikasi. Menggunakan apache2 saja.
## Preparation

Instalasi gitlab-runner, contoh [klik akuuu](https://github.com/lucyfyy/simple-cicd-php?tab=readme-ov-file#preparation).

Pembuatan user ssh deployment.
```
sudo adduser deploy
sudo usermod -aG www-data deploy
```
Tambahkan sudo ke user deploy ```sudo nano /etc/sudoers.d/deploy``` masukkan baris dibawah ini.
```
deploy ALL=(ALL) NOPASSWD: /bin/chown, /bin/chmod, /usr/bin/rsync, /bin/systemctl restart apache2
```
Instalasi apache2
```
sudo apt update
sudo apt install apache2 php libapache2-mod-php -y
```
Buat konfigurasi apache2 di ```/etc/apache2/sites-available/``` contoh file ```myphp.conf``` paling simpel.
```
<VirtualHost *:80>
    ServerAdmin admin@domain.com
    DocumentRoot /var/www/html
    ServerName _

    <Directory /var/www/html>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
Reference: [Apache Config](https://gist.github.com/ankurk91/afee4bcd575261c5c549)

Enable apache2 service
```
sudo systemctl enable apache2
sudo systemctl start apache2
sudo systemctl status apache2
```
## Setup CI/CD
Buat variable terlebih dahulu pada **Settings > CI/CD > Variables**.

Klik **add variable**.

Pilih variable visibility:

| Visibility | Log Pipeline | Settings |
| :-------- | :------- | :------------ |
| `visible` | Terlihat | Terlihat |
| `masked` | Hidden | Terlihat |
| `masked and hidden` | Hidden | Hidden |

***note** untuk `masked and hidden` minimal 8 huruf

Tambahkan **Key** dan **Value variable** sesuai dengan kebutuhan.

Buat ```gitlab-ci.yml```. Contoh:
```
stages:
  - test
  - deploy

test:
  stage: test
  tags: ["vm-lokal"]
  script:
    - echo "🔍 Cek index.php berisi 'oke' dan 'halo'..."
    - |
      if grep -qi "oke" src/index.php && grep -qi "halo" src/index.php; then
        echo "✅ Test PASS"
      else
        echo "❌ Test FAIL"
        exit 1
      fi
  only:
    - main

deploy:
  stage: deploy
  tags: ["vm-lokal"]
  before_script:
    - apt-get update -y
    - apt-get install -y sshpass rsync openssh-client
    - mkdir -p ~/.ssh
    - chmod 700 ~/.ssh
    - ssh-keyscan -H "$SERVER_IP" >> ~/.ssh/known_hosts

  script:
    - sshpass -p "$SSH_PASSWORD" rsync -avz --delete ./src/ $SERVER_USER@$SERVER_IP:/tmp/deploy_tmp/

    - sshpass -p "$SSH_PASSWORD" ssh $SERVER_USER@$SERVER_IP "sudo rsync -avz --delete /tmp/deploy_tmp/ /var/www/html/ && sudo chown -R www-data:www-data /var/www/html/"

    - sshpass -p "$SSH_PASSWORD" ssh $SERVER_USER@$SERVER_IP "sudo systemctl restart apache2"

  only:
    - main
```

SELESAI


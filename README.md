# 🚀 TP — Déploiement et Automatisation d’une Application Node.js sur un VPS

Projet pratique portant sur le déploiement complet d’une application **Node.js / Express** sur un serveur Linux Ubuntu avec mise en place d’un pipeline CI/CD, d’un reverse proxy Nginx et des outils de supervision.

---

# 📚 Objectifs du TP

Ce TP a pour objectif de :

- Préparer une application Node.js pour la production
- Déployer l’application sur un VPS Ubuntu
- Configurer un reverse proxy avec Nginx
- Automatiser le déploiement avec GitHub Actions
- Sécuriser le serveur
- Superviser l’application avec PM2
- Réaliser des tests de charge
- Mettre en place une procédure de rollback

---

# 🛠️ Technologies et outils utilisés

- Node.js
- Express.js
- Ubuntu Server
- Git & GitHub
- PM2
- Nginx
- GitHub Actions
- UFW
- Fail2Ban
- ApacheBench (ab)
- Let’s Encrypt
- SSH

---

# 📁 Structure du projet

```bash
project/
├── src/
├── public/
├── ecosystem.config.js
├── .env
├── package.json
├── server.js
├── rollback.sh
└── .github/
    └── workflows/
        └── deploy.yml
```

---

# 1️⃣ Préparation de l’environnement local

## 1.1 Mise en place de l’application Node.js

Création d’une application Express avec configuration des variables d’environnement.

### Installation des dépendances

```bash
npm init -y
npm install express dotenv
```

### Structure minimale

```bash
src/
└── server.js
```

### Exemple de serveur Express

```js
require("dotenv").config();

const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.send("Application Node.js opérationnelle");
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Serveur démarré sur le port ${PORT}`);
});
```

---

## 1.2 Configuration PM2

Installation de PM2 :

```bash
npm install -g pm2
```

Création du fichier `ecosystem.config.js` :

```js
module.exports = {
  apps: [
    {
      name: "node-app",
      script: "./src/server.js",
      instances: "max",
      exec_mode: "cluster",
      watch: false,
      max_memory_restart: "300M"
    }
  ]
};
```

---

## 1.3 Initialisation Git et GitHub

```bash
git init
git add .
git commit -m "Initial commit"
```

Création du dépôt distant :

```bash
git remote add origin <url-du-repo>
git push -u origin main
```

---

# 2️⃣ Sélection et configuration du VPS

## 2.1 Création du serveur virtuel

Création d’un VPS Ubuntu sur :

- DigitalOcean
- Vultr
- OVH
- AWS EC2

Configuration recommandée :

- Ubuntu 22.04
- 1 vCPU
- 1 Go RAM minimum

---

## 2.2 Configuration SSH

Connexion au serveur :

```bash
ssh root@IP_SERVEUR
```

Création d’un utilisateur :

```bash
adduser deploy
usermod -aG sudo deploy
```

Copie de la clé SSH :

```bash
ssh-copy-id deploy@IP_SERVEUR
```

---

# 3️⃣ Installation des outils serveur

## 3.1 Mise à jour du système

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 3.2 Installation de Node.js

```bash
sudo apt install nodejs npm build-essential -y
```

Vérification :

```bash
node -v
npm -v
```

---

## 3.3 Installation des outils de supervision

```bash
sudo npm install -g pm2
sudo apt install htop ufw fail2ban -y
```

---

## 3.4 Configuration du pare-feu

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable
```

---

# 4️⃣ Préparation du déploiement

## 4.1 Création du dossier de l’application

```bash
sudo mkdir -p /var/www/node-app
sudo chown -R deploy:deploy /var/www/node-app
```

---

## 4.2 Configuration GitHub SSH

Génération de la clé SSH :

```bash
ssh-keygen -t rsa -b 4096
```

Ajout de la clé publique dans GitHub :

```bash
cat ~/.ssh/id_rsa.pub
```

Clonage du projet :

```bash
git clone <url-du-repo>
```

---

## 4.3 Premier déploiement manuel

```bash
npm install
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

---

# 5️⃣ Configuration du reverse proxy Nginx

## 5.1 Installation de Nginx

```bash
sudo apt install nginx -y
```

---

## 5.2 Configuration du proxy

Création du fichier :

```bash
sudo nano /etc/nginx/sites-available/node-app
```

Configuration :

```nginx
server {
    listen 80;

    server_name domaine.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';

        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Activation du site :

```bash
sudo ln -s /etc/nginx/sites-available/node-app /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## 5.3 HTTPS avec Let’s Encrypt

Installation :

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Génération du certificat :

```bash
sudo certbot --nginx -d domaine.com
```

---

# 6️⃣ Automatisation CI/CD avec GitHub Actions

## 6.1 Ajout des secrets GitHub

Ajouter dans GitHub :

- HOST
- USERNAME
- SSH_KEY

---

## 6.2 Workflow GitHub Actions

Fichier :

```bash
.github/workflows/deploy.yml
```

Contenu :

```yml
name: Deploy Node App

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Deploy to VPS
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.HOST }}
          username: ${{ secrets.USERNAME }}
          key: ${{ secrets.SSH_KEY }}

          script: |
            cd /var/www/node-app
            git pull origin main
            npm install
            pm2 restart ecosystem.config.js
```

---

# 7️⃣ Surveillance et maintenance

## 7.1 Gestion des logs PM2

Afficher les logs :

```bash
pm2 logs
```

Rotation automatique :

```bash
pm2 install pm2-logrotate
```

---

## 7.2 Protection SSH avec Fail2Ban

Activation :

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

Vérification :

```bash
sudo fail2ban-client status
```

---

## 7.3 Sauvegarde automatique

Script de sauvegarde :

```bash
#!/bin/bash

tar -czf backup.tar.gz /var/www/node-app
```

Ajout dans cron :

```bash
crontab -e
```

Exemple :

```bash
0 2 * * * /home/deploy/backup.sh
```

---

# 8️⃣ Tests de charge et optimisation

## 8.1 Installation ApacheBench

```bash
sudo apt install apache2-utils -y
```

---

## 8.2 Test de charge

```bash
ab -n 1000 -c 100 http://IP_SERVEUR/
```

- `-n` : nombre total de requêtes
- `-c` : nombre de connexions simultanées

---

## 8.3 Optimisation PM2

Mode cluster :

```bash
pm2 start ecosystem.config.js -i max
```

Redémarrage automatique :

```js
max_memory_restart: "300M"
```

---

# 9️⃣ Procédure de rollback

## 9.1 Script rollback

Fichier `rollback.sh` :

```bash
#!/bin/bash

cd /var/www/node-app

git reset --hard HEAD~1

npm install

pm2 restart ecosystem.config.js
```

Rendre exécutable :

```bash
chmod +x rollback.sh
```

---

## 9.2 Test du rollback

```bash
./rollback.sh
```

Validation :

- Vérification du fonctionnement
- Vérification des logs PM2
- Vérification du service Nginx

---

# ✅ Vérifications finales

- Application accessible via HTTP/HTTPS
- PM2 opérationnel
- Reverse proxy Nginx fonctionnel
- Déploiement automatique GitHub Actions validé
- Pare-feu configuré
- Serveur sécurisé

---

# 📈 Bonnes pratiques et améliorations

## Possibilités d’amélioration

- Mise en place de Docker
- Utilisation de Kubernetes
- Monitoring avec Grafana et Prometheus
- Base de données distante
- CDN pour les fichiers statiques
- Déploiement multi-serveurs
- Sauvegarde distante automatisée

---

# 🎯 Conclusion

Ce TP a permis de mettre en œuvre un processus complet de déploiement d’une application Node.js sur un serveur Linux avec :

- configuration serveur,
- sécurité,
- supervision,
- automatisation CI/CD,
- optimisation des performances.

Cette architecture constitue une base solide pour les projets web modernes en production.

---

# Demonstration 



# 👨‍💻 Réalisation

AIT HMAD OUSSAMA 

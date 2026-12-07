# 🔐 Infrastructure SSO & MFA avec Keycloak et OAuth2-Proxy

## 📖 Description
Ce projet met en œuvre une solution d'authentification centralisée pour une PME, conçue pour remplacer les mots de passe locaux vulnérables par un système sécurisé et standardisé. Il repose sur **Keycloak** (fournisseur d'identité), **OAuth2-Proxy** (reverse proxy d'authentification), **PostgreSQL** (base de données) et **Nginx** (application cible), le tout orchestré avec **Docker Compose**.

L'objectif est de répondre aux exigences de sécurité suivantes :
- **Single Sign-On (SSO)** via OpenID Connect (OIDC).
- **Authentification Multi-Facteurs (MFA)** obligatoire avec TOTP.
- **Politique de mots de passe stricts** (12 caractères minimum, anti-force brute).
- **Verrouillage temporaire** après 5 échecs de connexion.
- **Journalisation** centralisée des événements de sécurité.

## 🏗️ Architecture
- **Fournisseur d'identité** : Keycloak 24.0 (realm `pme`, client `app-pme`).
- **Base de données** : PostgreSQL 15.
- **Reverse Proxy d'authentification** : OAuth2-Proxy v7.6.0 (port 4180).
- **Application cible** : Nginx (port 80 interne).
- **Orchestration** : Docker & Docker Compose.
- **Réseau** : Isolation des conteneurs via un réseau Docker bridge.

*(Insérer ici ton schéma d'architecture en image)*

## 🚀 Fonctionnalités clés
- ✅ **SSO** : Une seule connexion pour accéder aux applications protégées.
- ✅ **MFA** : Validation du second facteur (TOTP) obligatoire à chaque connexion.
- ✅ **Sécurité des mots de passe** : Interdiction des mots de passe faibles (12 car. min., non-username, non-email).
- ✅ **Anti-force brute** : Verrouillage du compte après 5 tentatives infructueuses.
- ✅ **Journalisation** : Événements de sécurité consultables dans les logs Keycloak.
- ✅ **Moindre exposition** : Seul le proxy (4180) et Keycloak (8080) sont exposés. Nginx reste interne.

## 🛠️ Installation et Lancement

### Prérequis
- Docker et Docker Compose installés.
- Un fichier `.env` à la racine du projet (voir `.env.example`).

### Étapes
1. Cloner le dépôt :
   ```bash
   git clone https://github.com/mahabenkhalifa/sso-keycloak-oauth2-proxy.git
   cd sso-keycloak-oauth2-proxy

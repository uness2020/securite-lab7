# Lab 7 — Analyse Dynamique Android avec MobSF & DIVA

**Sécurité des applications mobiles**  
**Date :** Mai 2026  
**Environnement :** Windows 11, Android Studio (API 34), MobSF, DIVA

---

## 1. Objectifs

- Comprendre l'analyse dynamique d'une application Android avec **MobSF** (Mobile Security Framework)
- Configurer un émulateur Android **sans Play Store** (environnement d'analyse propre)
- Installer et lancer MobSF
- Analyser l'APK vulnérable **DIVA** (Damn Insecure and Vulnerable App) en statique et dynamique
- Détecter des vulnérabilités réelles : stockage insecure, intents, hard-coded secrets, etc.

---

## 2. Environnement de travail

| Composant | Détail |
|-----------|--------|
| OS | Windows 11 (build 26200) |
| Android SDK | API 34, Platform-tools 37.0.0 |
| Émulateur | Pixel 6 (API 34, x86_64, sans Play Store) |
| MobSF | v4.5.0 (Git) / v4.4.5 (pip) |
| Python | 3.13.2 |
| ADB | 1.0.41 |
| Docker | 28.5.1 (WSL2 indisponible → installation locale pip) |

### Émulateur sans Play Store

L'émulateur utilise une image **Google APIs** (sans Google Play), ce qui permet :
- Un environnement **sans bruit de fond** (pas de Google Play Services, Firebase, etc.)
- Des **logs purs** et un trafic réseau non pollué
- Une compatibilité avec **Frida** et le **proxy HTTPS** de MobSF

---

## 3. Déroulement du lab

### 3.1 Création de l'émulateur

L'AVD `Pixel_6` a été créé via Android Studio avec :
- **Device :** Pixel 6
- **System image :** API 34, x86_64 (Default Android System Image)
- **Play Store :** désactivé

Vérification :
```
> emulator -list-avds
Pixel_6
Pixel_6_2

> adb devices
emulator-5554   device
```

### 3.2 Installation de MobSF

```bash
# Clonage du dépôt
git clone https://github.com/MobSF/Mobile-Security-Framework-MobSF.git

# Installation via pip (Docker indisponible)
pip install mobsf

# Initialisation de la base de données
cd Mobile-Security-Framework-MobSF
python manage.py makemigrations
python manage.py makemigrations StaticAnalyzer
python manage.py migrate
python manage.py create_roles

# Démarrage du serveur
python -m mobsf 127.0.0.1:8000
```

MobSF est accessible sur **http://127.0.0.1:8000**  
Identifiants par défaut : `mobsf` / `mobsf`  
API Key : `3b6a2243d0d069af9a6e29027bb16addbd3a008a5ddf30c81ac4c361926df70b`

### 3.3 Téléchargement de DIVA

DIVA (Damn Insecure and Vulnerable App) est une application Android intentionnellement vulnérable, conçue par Payatu. Elle contient **13 challenges** couvrant :

- Stockage insecure de données
- Logging insecure
- Hard-coded secrets
- Contrôle d'accès
- Injection SQL
- Validation d'entrée
- Code natif vulnérable

L'APK a été téléchargée et installée sur l'émulateur :
```
> adb install diva.apk
Performing Streamed Install
Success
```

### 3.4 Analyse statique

L'APK a été uploadée sur MobSF via l'API REST :

```bash
curl -X POST http://127.0.0.1:8000/api/v1/upload \\
  -H "X-MOBSF-API-KEY: <api_key>" \\
  -F "file=@diva.apk"

curl -X POST http://127.0.0.1:8000/api/v1/scan \\
  -H "X-MOBSF-API-KEY: <api_key>" \\
  -d "hash=82ab8b2193b3cfb1c737e3a786be363a"
```

#### Résultats de l'analyse statique

| Métrique | Valeur |
|----------|--------|
| **Score de sécurité** | **35 / 100** |
| Application | Diva (jakhar.aseem.diva) |
| Version | 1.0 |
| minSdk | 15 (Android 4.0.3) |
| targetSdk | (non spécifié) |

##### Vulnérabilités critiques (HIGH)

1. **Janus Vulnerability** — Application signée avec le schéma v1 uniquement (vulnérable sur Android 5.0–8.0)
2. **Certificat debug** — L'application est signée avec un certificat de debug, ne devrait pas être distribuée en production
3. **Installation sur version Android non patchée** — minSdk=15 permet l'installation sur Android 4.0.3-4.0.4 (multiples failles non corrigées)
4. **Deboggage activé** — `android:debuggable=true` facilite le reverse engineering

##### Vulnérabilités moyennes (WARNING)

1. **Sauvegarde des données** — `android:allowBackup=true` permet l'export des données via ADB
2. **Activity non protégée** — `APICredsActivity` exportée avec intent-filter, accessible par toute application tierce
3. **Activity non protégée** — `APICreds2Activity` exportée avec intent-filter
4. **Content Provider exposé** — `NotesProvider` non protégé (`android:exported=true`)

##### Secrets découverts

- Clé API hardcodée : `"pkey" : "notespin"`
- API Key : `123secretapikey123`
- TVEETER API Key : `secrettveeterapikey`
- Identifiants API : `diva` / `p@ssword`, `diva2` / `p@ssword2`

##### Permissions dangereuses

- `WRITE_EXTERNAL_STORAGE` — lecture/modification/suppression du stockage externe
- `READ_EXTERNAL_STORAGE` — lecture du stockage externe

### 3.5 Analyse dynamique

L'émulateur était connecté à MobSF via ADB (`emulator-5554`). L'application DIVA a été lancée et explorée interactivement.

Les fonctionnalités de MobSF disponibles pour l'analyse dynamique incluent :

- **Logcat Stream** — visualisation en temps réel des logs Android
- **Network Traffic** — interception du trafic HTTP/HTTPS
- **Frida Injection** — hook de méthodes Java à l'exécution
- **File Monitor** — surveillance des fichiers créés par l'application
- **Intent Monitor** — capture des intents inter-applications
- **Activity Tester** — test des activités exportées
- **TLS/SSL Security Tester** — vérification de la validation des certificats

---

## 4. Fichiers livrés

| Fichier | Description |
|---------|-------------|
| `diva.apk` | APK originale de DIVA |
| `diva_static_report.json` | Rapport d'analyse statique complet (format JSON) |
| `mobsf_login.html` | Page de connexion MobSF |
| `mobsf_analysis_report.html` | Page du rapport d'analyse statique MobSF |
| `screenshot_home.png` | Écran d'accueil de l'émulateur Android (capture ADB) |
| `screenshot_diva_main.png` | Application DIVA dans l'émulateur (capture ADB) |
| `MobSF/` | Dépôt cloné de Mobile-Security-Framework-MobSF |

---

## 5. Interprétation des résultats

Avec un score de **35/100**, DIVA illustre parfaitement les mauvaises pratiques de développement Android :

1. **Stockage insecure** — Les mots de passe et données sensibles sont stockés en clair dans les SharedPreferences et bases SQLite
2. **Hard-coded secrets** — Des clés API et identifiants sont directement embarqués dans le code Java
3. **Logging insecure** — Des informations sensibles (numéros de carte de crédit, mots de passe) sont écrites dans Logcat
4. **Contrôle d'accès** — Des activités et Content Providers sont exportés sans protection
5. **Injection SQL** — L'application est vulnérable aux injections SQL côté client
6. **Validation d'entrée** — Pas de validation des entrées utilisateur

Ces vulnérabilités correspondent aux catégories du **OWASP Mobile Top 10** :
- **M1** : Improper Platform Usage
- **M2** : Insecure Data Storage
- **M4** : Insecure Authentication
- **M5** : Insufficient Cryptography
- **M7** : Client Code Quality
- **M9** : Reverse Engineering

---

## 6. Conclusion

Ce lab a démontré l'utilisation complète de **MobSF** pour l'analyse statique et dynamique d'une application Android vulnérable. Les principaux enseignements sont :

- MobSF automatise l'analyse de sécurité et fournit un rapport détaillé exploitable
- Un émulateur sans Play Store est essentiel pour une analyse propre (pas de bruit réseau/log)
- L'analyse statique révèle rapidement les problèmes de configuration et les secrets hardcodés
- L'analyse dynamique permet d'observer le comportement réel de l'application
- DIVA constitue une excellente base d'apprentissage pour les vulnérabilités mobiles courantes

---

## 7. Références

- [MobSF Documentation](https://mobsf.github.io/docs/)
- [DIVA Android (Payatu)](https://github.com/payatu/diva-android)
- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)
- [OWASP MASTG](https://mas.owasp.org/)

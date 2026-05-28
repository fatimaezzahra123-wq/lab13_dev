# 🗺️ Lab 13 — Application de Localisation avec OpenStreetMap
## 📱 Aperçu

Application Android qui suit la position GPS de l'utilisateur en temps réel, envoie les coordonnées à un serveur backend PHP/MySQL, et les affiche sur une carte OpenStreetMap interactive.

---

## 🎬 Vidéo de démonstration

[![Demo Video](https://img.youtube.com/vi/hRoMYFmxk_Q/0.jpg)](https://youtu.be/hRoMYFmxk_Q?si=wNmZe7Gl4jTgAiiM)

▶️ [Voir la démonstration complète](https://youtu.be/hRoMYFmxk_Q?si=wNmZe7Gl4jTgAiiM)

---

## ✨ Fonctionnalités

- 📍 Suivi de la position GPS en temps réel
- 📡 Envoi automatique des coordonnées au serveur via HTTP POST
- 🗺️ Affichage des positions sur une carte OpenStreetMap
- 📌 Marqueurs personnalisés pour chaque position enregistrée
- 🔐 Gestion des permissions Android au runtime
- 💾 Stockage des données dans une base MySQL

---

## 🛠️ Technologies utilisées

| Technologie | Rôle |
|---|---|
| Java | Langage principal Android |
| OSMDroid | Carte OpenStreetMap |
| Volley | Requêtes HTTP |
| PHP + PDO | Backend API |
| MySQL | Base de données |
| XAMPP | Serveur local |

---

## 📁 Structure du projet

```
MapApplication/
├── app/src/main/
│   ├── java/com/example/mapapplication/
│   │   ├── MainActivity.java        # Suivi GPS + envoi des données
│   │   └── GoogleMapActivity.java   # Carte OSM + affichage des marqueurs
│   ├── res/
│   │   ├── layout/
│   │   │   ├── activity_main.xml
│   │   │   └── activity_google_map.xml
│   │   ├── drawable/
│   │   │   └── marker.png
│   │   └── xml/
│   │       └── network_security_config.xml
│   └── AndroidManifest.xml
└── backend/
    ├── createPosition.php           # Enregistre une position
    └── getPosition.php              # Récupère toutes les positions
```

---

## ⚙️ Installation

### Prérequis
- Android Studio
- XAMPP (Apache + MySQL)
- Émulateur Android (API 24+)

### 1. Cloner le projet
```bash
git clone https://github.com/TON_USERNAME/Lab13-MapApplication.git
```

### 2. Backend
1. Démarrer XAMPP (Apache + MySQL)
2. Copier le dossier `backend/` dans `C:\xampp\htdocs\map_project\`
3. Créer la base de données `map_project` dans phpMyAdmin
4. Exécuter ce SQL :
```sql
CREATE TABLE `positions` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `latitude` double NOT NULL,
  `longitude` double NOT NULL,
  `date` datetime NOT NULL,
  `imei` varchar(50) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### 3. Application Android
1. Ouvrir le projet dans Android Studio
2. Synchroniser Gradle
3. Lancer sur un émulateur ou appareil physique

---

## 🔑 Permissions requises

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
```

---

## 📡 API Endpoints

| Endpoint | Méthode | Description |
|---|---|---|
| `/map_project/createPosition.php` | POST | Enregistre une position GPS |
| `/map_project/getPosition.php` | POST | Récupère toutes les positions |

---

## 👥 Auteur : FATIMAEZZAHRA ENNASSIRI

Réalisé dans le cadre du cours de Programmation Mobile Android 

# TP 21 : Architecture Micro-services avec WebClient

Ce compte-rendu détaille la mise en place d'une architecture micro-services comprenant un serveur Eureka, un service Client et un service Voiture, communiquant via WebClient.

## 1. Démarrage du Serveur Eureka (Port 8761)

Le serveur Eureka permet l'enregistrement et la découverte des micro-services.
Une fois démarré, le tableau de bord est accessible.

![Démarrage Eureka](screens/2026-01-01_11h32_56.png)

![Dashboard Eureka Vide](screens/2026-01-01_11h35_05.png)

## 2. Service Client (Port 8081)

Ce service gère les entités `Client`. Il s'enregistre auprès du serveur Eureka.

![Démarrage Service Client](screens/2026-01-01_11h40_40.png)

Le service est visible dans le dashboard Eureka :
![Dashboard Eureka avec Service Client](screens/2026-01-01_11h41_41.png)

### Test de l'API Client
Création et récupération des clients via REST :

![Test API Client](screens/2026-01-01_12h01_35.png)
![Résultat Base de Données](screens/2026-01-01_12h03_23.png)

## 3. Service Voiture (Port 8082) & WebClient

Ce service gère les entités `Car` et communique avec le `SERVICE-CLIENT` via `WebClient` pour enrichir les données.

![Démarrage Service Car](screens/2026-01-01_12h29_39.png)

Les deux services sont maintenant enregistrés :
![Dashboard Eureka Complet](screens/2026-01-01_12h30_49.png)

## 4. Tests End-to-End

Vérification de la communication inter-services. Le service Voiture récupère les informations du Client associé.

![Test Récupération Client](screens/2026-01-01_12h31_40.png)

![Création Voiture](screens/2026-01-01_12h32_38.png)

Résultat final : Voiture avec données du Client enrichies.
![Test Final Enrichissement](screens/2026-01-01_12h33_39.png)
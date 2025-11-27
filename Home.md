# Troubleshooting DNS

***
* Auteur : Lambert Théo
* Date : 23/11/25
* Usage des IAG : Utilisation pour mise en page.
* Situation : 2


## 1. Bug Report

- **Contexte** : Bug rencontré sur GNS3 avec des machines Ubuntu.  
- **Démarrage du labo** :  
  - Lancer GNS3 avec le fichier fourni.  
  - Démarrer les appareils.  
  - Sur le serveur DHCP : `dhcpd -d`  
  - Sur le serveur Resolver : `named -g`  
  - Sur le serveur SOA (DNS) : `named -g`  

- **Tests sur le client "direction"** :  
  - Ping des adresses IP des appareils → fonctionne.  
  - Ping vers 8.8.8.8 → fonctionne.  
  - Ping vers `www.woodytoys.lab` → **échoue**, bug détecté.

---

## 2. Collecte des symptômes

- **Test avec nslookup** :  

<img width="497" height="118" alt="Capture d'écran nslookup" src="https://github.com/user-attachments/assets/ca5ac095-3dc5-4718-b416-12dcd909f7b9" />

- L'erreur **NXDOMAIN** signifie que le nom de domaine n'existe pas ; le serveur DNS n’a pas trouvé d’enregistrement correspondant.  

- **Analyse du trafic avec Wireshark** :  

<img width="1852" height="610" alt="Capture d'écran Wireshark" src="https://github.com/user-attachments/assets/910dcf45-1e7c-4642-ba7c-15d64b9740aa" />

- Observations :  
  - Le résolveur reçoit bien la requête venant du poste **direction (192.168.0.11)**.  
  - L’IP n’étant pas dans son cache, le résolveur interroge le SOA local pour `mail.woodytoys.lab`.  
  - Le SOA répond **Port unreachable**.  
  - Ensuite, le résolveur contacte un DNS externe, qui ne connaît pas l’IP → le client reçoit **NXDOMAIN**.

---

## 3. Identification et description du problème

- **Constat** : le résolveur ne peut pas communiquer correctement avec le SOA.  

- **Raisonnement** :  
  - Le ping vers le SOA fonctionne → problème **pas réseau/IP**.  
  - Le résolveur envoie et reçoit bien des frames → problème **pas résolveur**.  
  - Wireshark montre **Port unreachable** → problème sur le serveur SOA.  

- **Analyse du fichier `named.conf` du SOA (/etc/bind/named.conf)** :  

<img width="812" height="531" alt="Capture d'écran named.conf" src="https://github.com/user-attachments/assets/4e9a9b99-70fc-4fe4-833d-a0468db9471c" />

- Observations :  
  - `listen-on` limité à `127.0.0.1` → le SOA **n’écoute que sur localhost**, bloque donc les requêtes du résolveur.  
  - `allow-query` autorise les demandes, mais n’a aucun effet si `listen-on` bloque la connexion.  

## 4. Proposition de solution

Le problème vient de la restriction `listen-on` limité à `127.0.0.1`.  
Pour que le résolveur puisse interroger le SOA sur le réseau interne, il faut modifier `/etc/bind/named.conf` sur le serveur SOA pour inclure son IP interne (`192.168.0.3`).

<img width="802" height="561" alt="Configuration listen-on corrigée" src="https://github.com/user-attachments/assets/866007b8-f0f8-42e3-b453-f27f1efac0dd" />

Après cette modification, on remarque que la résolution DNS fonctionne correctement depuis le résolveur ou le client.  
Le test avec `nslookup mail.woodytoys.lab` renvoie désormais l’adresse IP attendue, confirmant que le bug est résolu.

<img width="449" height="148" alt="image" src="https://github.com/user-attachments/assets/d9eba65f-524a-4cf1-8086-4cddb4becaea" />


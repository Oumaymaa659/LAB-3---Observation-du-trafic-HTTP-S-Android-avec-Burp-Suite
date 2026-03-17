# LAB 3 — Analyse du trafic HTTP/HTTPS sur Android à l'aide de Burp Suite

## Introduction

Ce laboratoire a pour but d'explorer et d'analyser les communications HTTP et HTTPS générées par un émulateur Android. L'outil principal utilisé est **Burp Suite Community Edition**, qui agit comme un proxy d'interception afin de capturer, visualiser et inspecter les requêtes réseau émises par l'appareil virtuel.

- **Environnement** : Émulateur Android (Mobexler / VirtualBox)
- **Finalité** : Comprendre le fonctionnement du trafic HTTP/HTTPS et identifier les éléments clés des requêtes
- **Périmètre** : Sites et services autorisés uniquement

---

## 1. Initialisation de Burp Suite

La première étape consiste à démarrer Burp Suite et à ouvrir un nouveau projet en mémoire (projet temporaire). Cela permet de travailler sans sauvegarder de fichiers sur le disque.

- Ouvrir **Burp Suite Community Edition** et sélectionner **Temporary project in memory**
- Accéder à l'onglet **Proxy** puis s'assurer que l'option **Intercept is off** est bien désactivée
- **Raison** : il est important de ne pas intercepter le trafic tant que le proxy n'est pas correctement configuré sur l'émulateur

**Captures :**

![Création du projet temporaire](screenshots/01_burp_projet_temporaire.png)

![Vérification Intercept is off](screenshots/02_intercept_off.png)

---

## 2. Validation du Proxy Listener

Avant de rediriger le trafic de l'émulateur, il faut vérifier que le listener du proxy est bien actif et écoute sur le bon port.

- Se rendre dans **Proxy → Settings → Proxy listeners**
- Confirmer que le listener est coché (Running) et que l'interface est configurée correctement
- Modifier le listener si nécessaire : aller dans **Edit** et sélectionner **All interfaces** au lieu de *Loopback only*, afin que l'émulateur puisse s'y connecter
- Le port utilisé dans cet exemple est **8080**

**Captures :**

![Proxy listeners actif](screenshots/03_proxy_listeners.png)

![Configuration du binding - All interfaces](screenshots/04_edit_proxy_listener.png)

![Listener configuré sur *:8080](screenshots/05_proxy_all_interfaces.png)

---

## 3. Identification de l'adresse IP de la machine hôte

Pour que l'émulateur Android puisse communiquer avec Burp Suite, il faut connaître l'adresse IP de la machine hôte sur le réseau local.

- Exécuter la commande `ip a` (ou `ipconfig` sur Windows) pour obtenir l'adresse IPv4
- Dans cet exemple, l'adresse IP identifiée est **192.168.1.196** sur l'interface `enp0s17`

**Capture :**

![Résultat de la commande ip a](screenshots/06_ip_machine_hote.png)

---

## 4. Paramétrage du proxy sur l'émulateur Android

L'émulateur doit être configuré pour rediriger tout son trafic HTTP vers le proxy Burp Suite.

- Aller dans **Paramètres Wi-Fi** → sélectionner le réseau connecté → **Options avancées**
- Changer le proxy en **Manual**
- Renseigner les champs suivants :
  - **Proxy hostname** : `192.168.1.196` (adresse IP de la machine hôte)
  - **Proxy port** : `8080` (port du listener Burp)

**Capture :**

![Configuration proxy Wi-Fi Android](screenshots/07_proxy_android_config.png)

---

## 5. Validation de la capture du trafic

Une fois le proxy configuré, il est possible de vérifier que Burp Suite intercepte bien le trafic en naviguant sur des sites depuis l'émulateur.

- Ouvrir le navigateur de l'émulateur et visiter des pages web (ex. : google.com, speedtest.net, example.com)
- Revenir dans Burp Suite et consulter l'onglet **HTTP history** sous **Proxy**
- On peut observer les requêtes capturées avec les colonnes : **Host**, **Method**, **URL**, **Status code**, **Length**, **MIME type**

**Captures :**

![Historique de navigation dans l'émulateur](screenshots/08_historique_navigateur.png)

![HTTP History dans Burp Suite](screenshots/09_http_history_burp.png)

---

## 6. Examen détaillé d'une requête

En sélectionnant une requête dans l'historique, il est possible d'analyser son contenu en détail.

- L'onglet **Raw** affiche la requête brute : méthode HTTP, chemin, en-têtes (headers), cookies
- L'onglet **Inspector** présente les informations de manière structurée : attributs de la requête, headers de requête et de réponse
- **Éléments à surveiller** : présence de données sensibles, tokens dans l'URL, cookies non sécurisés

**Capture :**

![Analyse détaillée d'une requête HTTP](screenshots/10_analyse_requete.png)

---

## 7. Interception active des requêtes (démonstration)

Cette étape optionnelle permet de voir en temps réel les requêtes transitant par le proxy.

- Activer l'interception via le bouton **Intercept on** dans l'onglet **Proxy → Intercept**
- Rafraîchir une page dans l'émulateur : la requête apparaît en attente dans Burp Suite
- On peut alors l'analyser, la modifier ou la transférer avec **Forward**
- Penser à **désactiver l'interception** après la démonstration pour ne pas bloquer le trafic

**Captures :**

![Intercept activé](screenshots/11_intercept_on.png)

![Requêtes interceptées en attente](screenshots/12_requetes_interceptees.png)

---

## 8. Configuration HTTPS — Installation du certificat CA

Pour analyser le trafic HTTPS (chiffré), il est nécessaire d'installer le certificat d'autorité de certification (CA) de Burp Suite sur l'émulateur.

- Sur l'émulateur, aller dans **Paramètres → Sécurité → Chiffrement et identifiants** (Encryption & credentials)
- Sélectionner **Installer un certificat** → **Certificat CA**
- Importer le certificat exporté depuis Burp Suite

> ⚠️ **Attention** : Ne jamais installer ce certificat sur un appareil personnel. L'utiliser uniquement dans le cadre du laboratoire et le supprimer une fois terminé.

**Captures :**

![Paramètres de sécurité - Encryption & credentials](screenshots/13_securite_chiffrement.png)

![Stockage des identifiants et certificats](screenshots/14_credentials_stockage.png)

![Installation du certificat CA](screenshots/15_installer_certificat.png)

---

## 9. Recommandations de sécurité

À l'issue de ce laboratoire, voici les bonnes pratiques à retenir :

- **Réduire l'exposition des données** côté client en évitant d'envoyer des informations superflues
- **Protéger les tokens** : ne jamais les transmettre via l'URL, préférer les headers d'autorisation
- **Sécuriser les cookies** avec les attributs `Secure`, `HttpOnly` et `SameSite`
- **Privilégier HTTPS** pour toutes les communications sensibles
- **Documenter** systématiquement les observations et conserver les captures d'écran pertinentes

---

## 10. Nettoyage post-laboratoire

Après avoir terminé le laboratoire, il est essentiel de remettre l'environnement dans son état initial :

- Remettre le proxy Wi-Fi de l'émulateur à **None** (pas de proxy)
- Supprimer le certificat CA de Burp installé sur l'émulateur
- Fermer Burp Suite et ne conserver que les captures et notes nécessaires au rapport

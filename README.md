House of Fury Event Bot Manager

Gestionnaire de bot en Python permettant d'automatiser l'envoi de rappels Discord pour les événements de clan dans Diablo Immortal (Raids, Shadow War, ROE).
L'application utilise des webhooks Discord et un scheduler interne pour notifier automatiquement les membres avant les événements importants.

Conçu initialement pour le clan House of Fury, mais facilement adaptable à n'importe quelle communauté utilisant Discord.

Features:
Rappels automatiques Raids
Notifications Shadow War
Rappel Rite of Exile (ROE) du dimanche
Interface graphique simple avec Tkinter
Activation / désactivation des événements via cases à cocher
Système de logs intégré
Protection contre les envois multiples
Fonctionne localement sans serveur externe

Installation:
Installer Python (3.9 ou plus recommandé)
Installer les dépendances
pip install requests pytz
Cloner le projet
git clone https://github.com/ton-utilisateur/house-of-fury-event-bot.git
Lancer le programme
python hof_bot_manager_v3.py

Usage:
Ouvrir l'application
Activer les événements désirés :
Raids
Shadow War
ROE Sunday
Laisser le bot tourner en arrière-plan
Les rappels seront envoyés automatiquement sur Discord via les webhooks configurés dans le script.

Roadmap:
Messages d'événements personnalisables
Icônes et alertes sonores
Support System Tray
Fichier de configuration externe
Version .exe Windows
Support multi-clans
Interface améliorée

Contributing
Les pull requests sont les bienvenues.
N'hésitez pas à proposer des améliorations, corrections ou nouvelles fonctionnalités.

License
MIT

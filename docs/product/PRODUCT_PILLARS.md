# Inkyra — Product Pillars

> **The Community & Gaming Bot**

## 1. Introduction

Inkyra repose sur six piliers fonctionnels complémentaires.

Chaque pilier représente un domaine indépendant du produit, avec ses propres fonctionnalités et objectifs.

Cette organisation doit permettre de développer Inkyra progressivement, sans créer un ensemble de commandes désorganisées.

Les six piliers sont :

1. Core & Administration
2. Moderation & Security
3. Community
4. Gaming
5. Automation & Customization
6. Analytics

---

## 2. Core & Administration

### Objectif

Fournir les outils fondamentaux nécessaires à la gestion et à l'administration d'un serveur Discord.

Ce pilier constitue la base technique et fonctionnelle d'Inkyra.

### Modules

**Server Management**
- Configuration générale du serveur.
- Paramètres propres à chaque serveur.
- Gestion des modules activés.
- Configuration des rôles et canaux utilisés par Inkyra.

**Permissions & Access Control**
- Vérification des permissions Discord.
- Gestion des accès aux commandes.
- Permissions spécifiques aux modules.
- Gestion des rôles administratifs et du staff.

**Command Management**
- Organisation des commandes slash.
- Gestion des commandes accessibles aux membres.
- Messages d'aide et documentation des commandes.

**System Administration**
- Informations sur l'état du bot.
- Informations sur la version.
- État des services internes.
- Gestion des erreurs et des journaux.

### Évolution attendue

Inkyra devra permettre une configuration complète depuis Discord et depuis le dashboard web, avec des règles identiques côté backend.

---

## 3. Moderation & Security

### Objectif

Protéger les serveurs et faciliter le travail des équipes de modération.

Ce pilier doit proposer des outils fiables, configurables et adaptés à différentes tailles de communautés.

### Modules

**Moderation**
- Warn, timeout, kick et ban.
- Unban et historique des sanctions.
- Motifs et durées configurables.
- Historique des actions de modération.

**Auto Moderation**
- Détection du spam.
- Limitation du flood.
- Détection de comportements répétitifs.
- Filtres de mots et de liens configurables.
- Règles automatiques et sanctions progressives.

**Security**
- Protection contre les abus.
- Détection d'activités suspectes.
- Protection contre les raids.
- Alertes aux équipes de modération.

**Reports**
- Signalement d'un membre ou d'un contenu.
- Transmission aux modérateurs.
- Suivi du traitement des signalements.
- Historique des décisions.

**Moderation Logs**
- Journal des sanctions.
- Historique des actions du staff.
- Configuration des canaux de logs.
- Consultation depuis le dashboard.

### Évolution attendue

La modération devra progressivement devenir un système centralisé, avec règles personnalisables, historique consultable et outils de suivi.

---

## 4. Community

### Objectif

Améliorer l'accueil, la communication et l'engagement des membres.

Ce pilier doit permettre aux communautés de créer une expérience cohérente dès l'arrivée d'un nouveau membre.

### Modules

**Welcome & Goodbye**
- Messages de bienvenue.
- Messages de départ.
- Personnalisation des messages.
- Attribution automatique de rôles.

**Roles**
- Rôles automatiques.
- Sélection de rôles par boutons ou menus.
- Messages de sélection personnalisables.
- Gestion des rôles proposés aux membres.

**Tickets & Support**
- Ouverture de tickets.
- Gestion des demandes.
- Ajout et retrait de participants.
- Fermeture et archivage.
- Transcriptions.
- Catégories et permissions configurables.

**Suggestions**
- Création de suggestions.
- Votes communautaires.
- Statuts : en attente, acceptée, refusée ou en cours.
- Historique des suggestions.

**Announcements & Notifications**
- Messages d'annonce.
- Notifications configurables.
- Alertes liées aux événements communautaires.

### Évolution attendue

Les outils communautaires devront être configurables sans intervention technique, notamment depuis le dashboard.

---

## 5. Gaming

### Objectif

Faire d'Inkyra un bot communautaire particulièrement intéressant pour les serveurs gaming.

Ce pilier constitue le principal différenciateur du produit.

Il doit favoriser la participation, la progression et la compétition entre membres.

### Modules

**XP & Progression**
- Attribution d'XP.
- Niveaux et expérience.
- Classements.
- Prestige.
- Récompenses de progression.
- Paramètres XP personnalisables.

**Achievements**
- Succès et objectifs.
- Déblocages automatiques.
- Récompenses associées.
- Historique des succès.

**Virtual Economy**
- Portefeuille et banque.
- Récompenses quotidiennes.
- Activités rémunérées virtuellement.
- Transferts entre membres.
- Boutique et inventaire.
- Gestion de l'économie par serveur.

**Mini-Games**
- Jeux interactifs.
- Blackjack.
- Pile ou face.
- Dés.
- Machines à sous.
- Historique des parties et statistiques.

**Events & Competitions**
- Événements communautaires.
- Défis temporaires.
- Classements saisonniers.
- Compétitions entre membres ou équipes.
- Récompenses événementielles.

**Gaming Statistics**
- Statistiques individuelles.
- Statistiques communautaires.
- Progression dans le temps.
- Classements par activité.

### Évolution attendue

Le système gaming devra évoluer au-delà de l'XP et des mini-jeux actuels, vers une expérience de progression plus complète et personnalisable.

---

## 6. Automation & Customization

### Objectif

Permettre à chaque serveur d'adapter Inkyra à son organisation et à ses besoins.

Ce pilier doit éviter d'imposer un fonctionnement unique à toutes les communautés.

### Modules

**Custom Commands**
- Création de commandes personnalisées.
- Réponses configurables.
- Variables dynamiques.
- Restrictions par rôle ou permission.

**Automation Rules**
- Déclencheurs basés sur des événements Discord.
- Actions automatiques.
- Conditions configurables.
- Chaînes d'actions simples.

**Message Customization**
- Personnalisation des embeds.
- Messages de bienvenue et d'annonce.
- Modèles de messages réutilisables.

**Module Configuration**
- Activation et désactivation des modules.
- Paramètres individuels.
- Configuration par serveur.
- Valeurs par défaut raisonnables.

### Évolution attendue

L'objectif est de proposer une personnalisation accessible, sans obliger les administrateurs à connaître la programmation.

---

## 7. Analytics

### Objectif

Donner aux administrateurs une meilleure compréhension de l'activité de leur serveur et de l'utilisation d'Inkyra.

Les données doivent aider à prendre des décisions et à améliorer la gestion de la communauté.

### Modules

**Server Analytics**
- Activité générale.
- Évolution du nombre de membres.
- Participation communautaire.
- Activité par période.

**Member Analytics**
- Progression XP.
- Participation.
- Classements.
- Historique des récompenses et succès.

**Moderation Analytics**
- Nombre de sanctions.
- Évolution des signalements.
- Activité de modération.
- Historique des interventions.

**Gaming Analytics**
- Utilisation des mini-jeux.
- Progression des joueurs.
- Économie virtuelle.
- Classements et événements.

**Bot Analytics**
- Commandes les plus utilisées.
- Utilisation des modules.
- Erreurs et disponibilité.
- Activité globale du bot.

### Évolution attendue

Les statistiques devront être consultables depuis le dashboard, avec des périodes de référence et des indicateurs compréhensibles.

---

## 8. Relations entre les piliers

Les six piliers ne doivent pas fonctionner comme des fonctionnalités isolées.

Exemples :

- Un membre rejoint le serveur : Community attribue son rôle, Core applique la configuration et Gaming peut déclencher un achievement.
- Un membre atteint un niveau : Gaming calcule sa progression, Automation peut déclencher une action et Analytics enregistre l'événement.
- Un membre ouvre un ticket : Community gère la demande, Core applique les permissions et Analytics suit l'activité.
- Une sanction est appliquée : Moderation enregistre l'action et Analytics actualise les indicateurs.

Les interactions doivent passer par des règles métier cohérentes et des événements internes plutôt que par des dépendances directes entre toutes les fonctionnalités.

---

## 9. Priorités produit

Tous les modules ne doivent pas être développés simultanément.

Les priorités générales sont :

1. Fiabiliser les fonctionnalités déjà présentes.
2. Compléter les outils essentiels de gestion et de modération.
3. Développer les fonctionnalités communautaires manquantes.
4. Construire une expérience gaming plus riche.
5. Introduire progressivement l'automatisation avancée.
6. Développer les statistiques et outils d'analyse.

La roadmap produit définira l'ordre de livraison et les dépendances entre ces modules.

---

## 10. Évolution du document

Ce document constitue la référence fonctionnelle des six piliers d'Inkyra.

Les fonctionnalités détaillées seront inventoriées dans `FEATURE_CATALOG.md`, puis organisées dans `PRODUCT_ROADMAP.md`.

Les éléments décrits ici représentent des objectifs produit et ne signifient pas qu'ils sont déjà implémentés.
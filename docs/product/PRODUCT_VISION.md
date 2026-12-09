# Inkyra — Product Vision

> **The Community & Gaming Bot**

## 1. Présentation

Inkyra est un bot Discord polyvalent conçu pour accompagner les communautés dans leur gestion quotidienne, leur animation et leur développement.

Son objectif est de réunir dans un seul outil les fonctionnalités essentielles à l'administration d'un serveur Discord, tout en proposant une expérience gaming plus poussée que celle d'un bot communautaire classique.

Inkyra ne doit pas être uniquement un bot de modération ou un bot de divertissement. Il doit devenir un véritable outil de gestion et d'animation communautaire.

## 2. Positionnement

Inkyra adopte un positionnement hybride :

- **Community** : administration, modération, automatisation et animation des communautés.
- **Gaming** : progression des membres, expérience, classements, économie virtuelle, mini-jeux et événements.

La polyvalence constitue sa base, tandis que les fonctionnalités gaming représentent son principal élément différenciateur.

## 3. Public cible

Inkyra s'adresse principalement à :

- Les administrateurs et propriétaires de serveurs Discord.
- Les équipes de modération et de gestion communautaire.
- Les communautés gaming.
- Les guildes, clans et groupes de joueurs.
- Les communautés souhaitant développer l'activité et l'engagement de leurs membres.

Le produit doit rester accessible aux petites communautés tout en pouvant évoluer pour répondre aux besoins de serveurs plus importants.

## 4. Problématique

Les administrateurs utilisent souvent plusieurs bots pour couvrir leurs besoins :

- Un bot pour la modération.
- Un bot pour les tickets.
- Un bot pour les rôles.
- Un bot pour les niveaux et les classements.
- Un bot pour les mini-jeux et l'économie.
- Un bot pour les statistiques.

Cette multiplication entraîne une configuration dispersée, des expériences différentes et une gestion plus complexe.

Inkyra cherche à centraliser ces fonctionnalités dans un environnement cohérent et configurable.

## 5. Les six piliers du produit

### 5.1 Core & Administration

Les outils fondamentaux pour gérer un serveur Discord.

Objectifs :
- Configuration du serveur.
- Gestion des permissions.
- Commandes administratives.
- Journaux et historique.
- Gestion des paramètres propres à chaque serveur.

### 5.2 Moderation & Security

Les outils permettant de protéger les communautés.

Objectifs :
- Avertissements et sanctions.
- Modération automatique.
- Anti-spam et anti-abus.
- Journalisation des actions.
- Gestion des signalements.

### 5.3 Community

Les fonctionnalités destinées à améliorer l'accueil et les interactions entre membres.

Objectifs :
- Messages de bienvenue.
- Rôles automatiques et interactifs.
- Tickets de support.
- Suggestions communautaires.
- Notifications et annonces.

### 5.4 Gaming

Le domaine différenciateur d'Inkyra.

Objectifs :
- XP et progression des membres.
- Niveaux et prestige.
- Classements.
- Économie virtuelle.
- Inventaire et boutique.
- Mini-jeux.
- Succès et achievements.
- Événements et compétitions.

### 5.5 Automation & Customization

Des outils permettant à chaque serveur d'adapter Inkyra à son fonctionnement.

Objectifs :
- Commandes personnalisées.
- Automatisations configurables.
- Messages personnalisables.
- Paramètres propres à chaque serveur.
- Activation ou désactivation des modules.

### 5.6 Analytics

Des outils pour comprendre l'activité et l'évolution d'une communauté.

Objectifs :
- Statistiques d'activité.
- Utilisation des fonctionnalités.
- Progression des membres.
- Historique des événements.
- Indicateurs de modération et de gestion.

## 6. Vision du dashboard

Le dashboard web doit devenir le centre de contrôle d'Inkyra.

Il permettra aux administrateurs de configurer et de piloter leur serveur sans dépendre exclusivement des commandes Discord.

À terme, il devra proposer :
- Une vue d'ensemble du serveur.
- La configuration des différents modules.
- La gestion des tickets et de la modération.
- Le suivi de la progression et de l'économie.
- La gestion des fonctionnalités communautaires.
- Des statistiques et historiques.
- Une interface adaptée aux permissions Discord de chaque utilisateur.

Le dashboard utilisera une API fournie par le backend Go. Il ne devra jamais accéder directement à la base SQLite.

## 7. Principes de développement du produit

Inkyra doit évoluer selon les principes suivants :

1. **Modularité** — chaque domaine fonctionnel doit pouvoir évoluer indépendamment.
2. **Personnalisation** — chaque serveur doit pouvoir adapter le bot à ses besoins.
3. **Cohérence** — les commandes Discord et le dashboard doivent partager les mêmes règles métier.
4. **Accessibilité** — les fonctionnalités essentielles doivent rester simples à configurer.
5. **Fiabilité** — la stabilité et la sécurité passent avant l'accumulation de fonctionnalités.
6. **Évolutivité** — l'architecture doit permettre d'ajouter progressivement de nouveaux modules.
7. **Expérience communautaire** — chaque fonctionnalité doit apporter une valeur concrète aux administrateurs ou aux membres.

## 8. Ambition à long terme

À long terme, Inkyra ambitionne de devenir une solution complète pour les communautés Discord, combinant administration, modération, animation, gaming et analyse.

Le produit devra proposer une expérience unifiée, une configuration flexible et des fonctionnalités suffisamment riches pour constituer une alternative crédible aux bots spécialisés.

**Inkyra doit permettre aux communautés de gérer leur serveur, d'engager leurs membres et de construire leur propre expérience.**
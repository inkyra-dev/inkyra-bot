# ROADMAP DE CORRECTION — INKYRA BOT

> **Document lié :** [AUDIT.md](AUDIT.md)  
> **Date de création :** 6 décembre 2026  
> **Objectif :** stabiliser le bot sans réécriture globale, puis préparer une exploitation multi-serveurs.

## Principes

1. Ne pas réécrire les packages qui fonctionnent sans raison démontrée.
2. Corriger un domaine à la fois, avec tests avant/après.
3. Ne pas commencer le dashboard ou la monétisation avant la stabilisation du cœur du bot.
4. Toute correction de concurrence doit être accompagnée d'un test concurrent.
5. Conserver SQLite pour la première version tant que les limites de charge ne justifient pas PostgreSQL.
6. Chaque phase se termine par un build, les tests, `go vet` et une revue du diff.

## Vue d'ensemble

| Phase | Objectif                                 | Priorité      | Dépendance |
| ----- | ---------------------------------------- | ------------- | ---------- |
| R0    | Installer la base de tests et la CI      | P0            | Aucune     |
| R1    | Sécuriser les tickets                    | P0            | R0         |
| R2    | Fiabiliser portefeuille et économie      | P0            | R0         |
| R3    | Fiabiliser Blackjack et mini-jeux        | P0/P1         | R2         |
| R4    | Fiabiliser XP, achievements et anti-spam | P1            | R0         |
| R5    | Terminer le multi-serveurs               | P1            | R1, R4     |
| R6    | Stabiliser la musique                    | P1            | R0         |
| R7    | Durcir SQLite, Docker et exploitation    | P2            | R0–R6      |
| R8    | Préparer la commercialisation            | Pré-lancement | R1–R7      |

---

## R0 — Socle qualité : tests et intégration continue

**But :** pouvoir corriger le bot sans introduire de régressions invisibles.

- [ ] Ajouter des tests unitaires aux fonctions pures (XP calculator, jeux, formatage, règles de cooldown).
- [ ] Ajouter des tests repository avec une base SQLite temporaire.
- [ ] Créer des fixtures/helpers de test pour initialiser la DB et les managers.
- [ ] Ajouter des tests pour les permissions (fonctions d'autorisation séparées des appels Discord).
- [ ] Créer un workflow GitHub Actions.
- [ ] CI : `gofmt`, `go test ./...`, `go vet ./...`, build sans CGO.
- [ ] Ajouter un job Linux CGO/Docker pour valider la compilation audio.
- [ ] Ajouter une étape `go test -race ./...` lorsque les tests de concurrence existent.

**Critères de sortie :**

- la CI passe sur chaque pull request ;
- les packages critiques possèdent des tests ;
- les erreurs de tests bloquent la fusion.

## R1 — Sécurité et cohérence des tickets

**But :** empêcher un membre non autorisé de modifier ou fermer un ticket.

- [ ] Définir les règles métier : propriétaire, staff, administrateur.
- [ ] Ajouter une fonction centrale d'autorisation des tickets.
- [ ] Vérifier les droits dans `Manager.AddUser`, `Manager.RemoveUser` et `Manager.Close`.
- [ ] Vérifier le `GuildID` et le propriétaire du ticket.
- [ ] Protéger `/adduser`, `/removeuser`, `/close` et le bouton de fermeture.
- [ ] Ajouter un index unique partiel garantissant un seul ticket ouvert par utilisateur et serveur.
- [ ] Rendre l'ouverture robuste aux échecs Discord/SQLite (compensation si création du salon puis échec DB).
- [ ] Rendre la fermeture idempotente et traiter l'échec de suppression du salon.
- [ ] Corriger le bouton transcript : une seule réponse Discord et une vraie action, ou suppression du bouton.
- [ ] Gérer les erreurs de génération de transcript et documenter sa limite de 100 messages.

**Critères de sortie :**

- un membre extérieur au ticket ne peut pas le modifier ;
- un propriétaire ne peut pas retirer le staff ;
- seul le propriétaire ou le staff autorisé peut fermer ;
- deux ouvertures simultanées ne créent pas deux tickets.

## R2 — Économie : transactions et invariants

**But :** garantir que l'argent ne soit ni créé ni perdu à cause d'opérations simultanées ou d'erreurs partielles.

- [ ] Implémenter une opération atomique Daily (cooldown + streak + crédit).
- [ ] Implémenter une opération atomique Work (cooldown + crédit).
- [ ] Remplacer `RemoveFromWallet` par un débit conditionnel atomique.
- [ ] Corriger `AdminRemove` pour ne pas réécrire un solde bancaire obsolète.
- [ ] Vérifier les invariants de dépôt, retrait et transfert.
- [ ] Rendre l'achat atomique avec contrôle conditionnel du stock et du solde.
- [ ] Vérifier les opérations de vente et l'inventaire sous concurrence.
- [ ] Vérifier et traiter toutes les erreurs de crédit/remboursement dans les jeux.
- [ ] Définir une limite maximale de solde et de mise pour éviter les dépassements numériques.
- [ ] Étudier un ledger des transactions (mouvement, motif, utilisateur, serveur, date, référence idempotente).

**Tests obligatoires :**

- 20 requêtes Daily simultanées : une seule récompense ;
- 20 requêtes Work simultanées : une seule récompense ;
- plusieurs mises concurrentes avec un solde limité : aucun solde négatif ;
- achats concurrents d'un dernier item : une seule vente ;
- transferts et dépôts concurrents : conservation des montants.

**Critères de sortie :**

- aucune opération ne peut contourner le cooldown ;
- aucun solde négatif ni stock négatif ;
- toute erreur de règlement est détectée et journalisée.

## R3 — Jeux et Blackjack

**But :** empêcher les doubles parties, les doubles règlements et les états incohérents.

- [ ] Remplacer le couple `HasActive` + `Start` par une création atomique de session.
- [ ] Ne plus remplacer une session existante avec `INSERT OR REPLACE`.
- [ ] Faire échouer proprement le démarrage si la persistance DB échoue.
- [ ] Protéger les opérations Hit/Stand par un verrou détenu pendant toute la transition.
- [ ] Vérifier que seule la personne propriétaire de la session peut agir.
- [ ] Vérifier le message et le canal associés à la session avant d'accepter un bouton.
- [ ] Garantir un seul règlement de partie (idempotence).
- [ ] Nettoyer les sessions orphelines après redémarrage.
- [ ] Vérifier les calculs de paiement et les limites numériques des mises.
- [ ] Ajouter des tests de règles de cartes, blackjack naturel, bust, égalité et payout.

**Critères de sortie :**

- une seule session active par utilisateur et serveur ;
- deux clics simultanés ne peuvent pas régler deux fois la partie ;
- une partie ne peut pas être contrôlée depuis un contexte non autorisé.

## R4 — XP, achievements et anti-spam

- [ ] Regrouper cooldown XP et attribution XP dans une opération cohérente.
- [ ] Rendre la mise à jour du niveau cohérente avec le total XP.
- [ ] Rendre le prestige atomique et non répétable simultanément.
- [ ] Récupérer atomiquement les compteurs de statistiques et tester les seuils achievements.
- [ ] Remplacer la fenêtre fixe anti-spam par une fenêtre glissante ou un rate limiter.
- [ ] Ajouter expiration/nettoyage des entrées utilisateurs.
- [ ] Définir la politique de récidive et les limites de timeout.
- [ ] Tester les cas de rafale et de messages répartis autour de la frontière temporelle.

**Critères de sortie :**

- pas de cooldown consommé sans attribution XP ;
- pas de double prestige ;
- les achievements de seuil ne sont pas perdus sous concurrence ;
- les structures anti-spam ne grossissent pas indéfiniment.

## R5 — Architecture réellement multi-serveurs

**But :** chaque communauté possède ses propres commandes et réglages.

- [ ] Retirer l'obligation fonctionnelle d'un unique `GUILD_ID`.
- [ ] Choisir l'enregistrement global des commandes ou un enregistrement par guild.
- [ ] Centraliser la lecture de configuration par `GuildID`.
- [ ] Migrer catégorie ticket, rôle staff et canal de logs vers `guild_settings`.
- [ ] Adapter le gestionnaire de tickets à la configuration du serveur courant.
- [ ] Adapter les logs de modération au canal du serveur courant.
- [ ] Vérifier les rôles, auto-rôles, canaux level-up, cooldowns et mises maximales.
- [ ] Ajouter des tests d'isolation : les données et réglages du serveur A ne doivent jamais affecter B.
- [ ] Documenter une procédure d'installation et de configuration par serveur.

**Critères de sortie :**

- le bot fonctionne sur au moins deux guilds de test ;
- aucune configuration spécifique serveur n'est globale par erreur ;
- les données XP, économie, tickets et rôles sont isolées.

## R6 — Musique

- [ ] Vérifier que skip/stop/pause/resume/leave exigent le même canal vocal que le bot.
- [ ] Définir les permissions de contrôle musical.
- [ ] Sécuriser les accès concurrents à la connexion vocale.
- [ ] Revoir les canaux de synchronisation Skip/Stop et les goroutines de lecture.
- [ ] Ajouter un timeout au processus yt-dlp.
- [ ] Limiter taille de requête, protocoles et destinations acceptés.
- [ ] Gérer proprement les erreurs de connexion, de lecture et de déconnexion.
- [ ] Tester le build et la lecture réelle sous Linux/Docker avec CGO et libopus.
- [ ] Décider si le module musique est inclus dans la version commerciale initiale.

**Critères de sortie :**

- seul un utilisateur autorisé dans le canal vocal peut contrôler la lecture ;
- aucune goroutine ne reste bloquée lors des arrêts ;
- yt-dlp ne peut pas tourner indéfiniment ;
- lecture Linux testée en conditions réelles.

## R7 — Base, Docker et exploitation

- [ ] Définir les limites du pool SQLite et un timeout d'attente adapté.
- [ ] Versionner et fiabiliser les migrations.
- [ ] Tester migration depuis une DB existante et restauration d'une sauvegarde.
- [ ] Définir une sauvegarde automatisée et une rétention.
- [ ] Exécuter le conteneur avec un utilisateur non-root.
- [ ] Ajouter HEALTHCHECK basé sur `/health` ou `/ready`.
- [ ] Réduire les permissions et les paquets de l'image finale.
- [ ] Figer la version de yt-dlp et prévoir sa mise à jour.
- [ ] Limiter les ressources CPU/mémoire du conteneur.
- [ ] Restreindre l'exposition du serveur de healthcheck.
- [ ] Harmoniser la version Go minimale annoncée et celle du module.
- [ ] Ajouter des logs structurés et des alertes utiles pour erreurs DB/Discord.

**Critères de sortie :**

- déploiement Docker reproductible ;
- exécution non-root ;
- sauvegarde et restauration documentées et testées ;
- santé du service observable.

## R8 — Préparation commerciale

- [ ] Clarifier la propriété du code, l'origine des contributions et les droits de commercialisation.
- [ ] Vérifier les licences de toutes les dépendances.
- [ ] Ajouter une licence au dépôt uniquement après décision explicite.
- [ ] Vérifier les conditions Discord Developer / Developer Policy / monétisation applicables au modèle retenu.
- [ ] Réexaminer les jeux avec mises virtuelles et leur conformité aux règles de Discord et aux marchés visés.
- [ ] Définir Free/Premium après validation des coûts d'hébergement et du support.
- [ ] Définir la séparation des fonctionnalités par plan.
- [ ] Préparer une politique de confidentialité et une politique de conservation des données.
- [ ] Préparer un processus de support, signalement et incidents.
- [ ] Faire un pilote avec quelques serveurs gaming avant lancement public.

**Critères de sortie :**

- droits et dépendances clarifiés ;
- conformité de la plateforme vérifiée ;
- modèle économique testé sur un petit groupe ;
- procédures de support et de sauvegarde disponibles.

---

## Ordre de travail recommandé

1. **R0** — tests et CI ;
2. **R1** — permissions et fiabilité des tickets ;
3. **R2** — portefeuille et économie ;
4. **R3** — Blackjack et jeux ;
5. **R4** — XP, achievements et anti-spam ;
6. **R5** — multi-serveurs ;
7. **R6** — musique ;
8. **R7** — exploitation ;
9. **R8** — commercialisation.

Les phases R1 et R2 sont les premières corrections fonctionnelles. R0 doit commencer avant elles, même avec seulement quelques tests initiaux.

## Suivi des corrections

À chaque correction :

- référencer l'identifiant AUD concerné dans le commit ;
- ajouter ou mettre à jour les tests ;
- cocher la tâche uniquement après validation ;
- noter les éventuelles décisions de conception dans le PR ou le changelog ;
- mettre à jour `AUDIT.md` quand un constat est corrigé et vérifié.

**Règle :** un constat n'est pas considéré comme corrigé parce que le code a été modifié. Il est corrigé lorsque le test associé passe et que le comportement a été vérifié.

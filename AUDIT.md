# AUDIT TECHNIQUE — INKYRA BOT

> **Date :** 6 décembre 2026  
> **Version déclarée :** 1.0.3  
> **Branche examinée :** `main`  
> **Référence de l'arbre Git :** `e00efda83f32d2bde86bf1594aeaa9fff826ec99`  
> **Méthode :** revue statique du dépôt et résultats de commandes locales communiqués par le propriétaire.

## 1. Objet et limites

Cet audit prépare la stabilisation d'Inkyra Bot en vue d'une exploitation multi-serveurs et d'une éventuelle commercialisation.

Il ne constitue pas un audit de sécurité certifié ni un test d'intrusion. Les constats proviennent de la lecture du code. Aucun test de concurrence, test Discord réel, test de charge, build Docker ou déploiement Linux n'a été exécuté pendant cette revue.

### Vérifications locales communiquées

| Vérification                               | Résultat                                                                |
| ------------------------------------------ | ----------------------------------------------------------------------- |
| `go version`                               | Go 1.26.3 windows/amd64                                                 |
| `go test ./...`                            | Termine sans erreur, mais tous les packages indiquent `[no test files]` |
| `go vet ./...`                             | Termine sans sortie ni erreur signalée                                  |
| `CGO_ENABLED=1 go build -o bot.exe ./cmd/` | Échec sous Windows : compilateur C `gcc` absent du PATH                 |
| `CGO_ENABLED=0 go build -o bot.exe ./cmd/` | Réussite, selon le retour du propriétaire                               |

Le build sans CGO utilise le stub audio de `internal/music/audio_nocgo.go` : il valide la compilation Windows, mais pas la lecture musicale. La compilation Linux/Docker avec CGO reste à valider.

## 2. Synthèse

| Domaine                     | État                                                       | Priorité dominante |
| --------------------------- | ---------------------------------------------------------- | ------------------ |
| Tickets et permissions      | Contrôles d'autorisation insuffisants                      | P0                 |
| Économie et portefeuille    | Opérations concurrentes non atomiques                      | P0                 |
| Blackjack et mini-jeux      | Risques de concurrence et de règlement incomplet           | P0/P1              |
| Multi-serveurs              | Configuration partiellement globale                        | P1                 |
| XP et achievements          | Opérations non atomiques                                   | P1/P2              |
| Anti-spam                   | Fenêtre approximative et mémoire non nettoyée              | P1                 |
| Musique                     | Contrôles ouverts à tous, gestion de processus à renforcer | P1                 |
| Base de données             | Migrations et concurrence SQLite à durcir                  | P2                 |
| Docker / exploitation       | Durcissement et validation manquants                       | P2                 |
| Tests / CI                  | Aucun test automatisé ni workflow CI repéré                | P0 transversal     |
| Licence / commercialisation | Droits et conditions à clarifier                           | Pré-lancement      |

**P0** = à traiter avant ouverture publique ou commerciale.  
**P1** = important avant exploitation multi-serveurs stable.  
**P2** = amélioration de robustesse et de maintenance.  
**À vérifier** = risque plausible à reproduire avant de conclure à une vulnérabilité.

## 3. Constats détaillés

### AUD-001 — Autorisations manquantes sur les commandes de gestion des tickets

- **Priorité : P0**
- **État : confirmé par lecture statique**
- **Fichiers :** `internal/commands/ticket_cmd.go`, `internal/tickets/manager.go`

Les handlers `cmdAddUser` et `cmdRemoveUser` appellent directement le gestionnaire. Les méthodes correspondantes vérifient seulement que le salon correspond à un ticket ouvert. Elles ne reçoivent ni l'identifiant de l'appelant ni ses permissions.

**Impact :** un membre pouvant utiliser la commande dans un ticket peut ajouter une personne ou retirer l'accès d'un membre sans contrôle applicatif. Cela peut exposer le contenu du ticket ou en perturber l'accès.

**Correction :**

- définir les règles : propriétaire du ticket et staff ;
- réserver l'ajout/retrait au staff, ou autoriser l'ajout au propriétaire si c'est le comportement voulu ;
- protéger les méthodes du gestionnaire, pas seulement les handlers ;
- vérifier que le ticket appartient au serveur de l'interaction.

### AUD-002 — Fermeture de ticket sans contrôle d'autorisation

- **Priorité : P0**
- **État : confirmé par lecture statique**
- **Fichiers :** `internal/commands/ticket_cmd.go`, `internal/tickets/manager.go`

`cmdClose` et le bouton `close_ticket` appellent `Manager.Close`. La méthode reçoit `closedByID` pour les logs, mais ne vérifie pas si cette personne est le propriétaire ou un membre du staff.

**Impact :** toute personne pouvant invoquer la commande ou le bouton dans le salon peut potentiellement fermer le ticket.

**Correction :** appliquer une règle d'accès cohérente (propriétaire ou staff), avec vérification serveur dans le gestionnaire.

### AUD-003 — Ouverture concurrente de tickets

- **Priorité : P1**
- **État : risque confirmé par structure du code, reproduction nécessaire**
- **Fichiers :** `internal/tickets/manager.go`, `internal/database/migrations.go`, `internal/database/tickets_repo.go`

`Open` vérifie l'existence d'un ticket ouvert, crée ensuite un salon Discord puis insère l'enregistrement en base. La table impose l'unicité de `channel_id`, mais pas une unicité conditionnelle de `(guild_id, user_id)` pour les tickets ouverts.

**Impact :** deux demandes simultanées peuvent passer le contrôle initial et créer plusieurs tickets pour un même utilisateur.

**Correction :** ajouter une garantie d'unicité en base (index unique partiel sur les tickets ouverts, si compatible avec la stratégie de migration), gérer proprement le conflit et supprimer le salon Discord créé en trop.

### AUD-004 — Transcript incomplet et bouton de transcription non fonctionnel

- **Priorité : P2**
- **État : confirmé**
- **Fichiers :** `internal/commands/ticket_cmd.go`, `internal/tickets/transcript.go`, `internal/tickets/manager.go`

Le handler `transcriptTicketComponent` envoie deux réponses à la même interaction et indique finalement d'utiliser `/close`. Une interaction Discord ne peut recevoir qu'une réponse initiale : la seconde tentative est invalide. La génération lors de la fermeture ne récupère que les 100 derniers messages et l'erreur de génération est ignorée.

**Impact :** bouton trompeur, transcript absent en cas d'erreur, historique partiel et pièces jointes non représentées.

**Correction :** choisir un vrai comportement (générer un transcript à la demande ou retirer le bouton), répondre une seule fois, gérer les erreurs et documenter les limites de rétention.

### AUD-005 — Daily et Work ne sont pas atomiques

- **Priorité : P0**
- **État : confirmé par lecture statique**
- **Fichiers :** `internal/economy/manager.go`, `internal/repositories/economy_repo.go`

`Daily` et `Work` lisent le compte, contrôlent le cooldown, créditent le portefeuille, puis enregistrent séparément le cooldown. Deux requêtes simultanées peuvent lire le même ancien état et obtenir chacune une récompense. Si l'écriture du cooldown échoue après le crédit, la récompense est tout de même accordée.

**Correction :** faire le contrôle conditionnel du cooldown, la mise à jour du timestamp/streak et le crédit dans une seule transaction. Une seule requête doit pouvoir obtenir la récompense.

### AUD-006 — Débit de portefeuille vulnérable aux courses concurrentes

- **Priorité : P0**
- **État : confirmé par lecture statique**
- **Fichiers :** `internal/repositories/economy_repo.go`, `internal/games/manager.go`, `internal/commands/games_cmd.go`

`RemoveFromWallet` lit le solde, vérifie qu'il est suffisant, puis exécute un UPDATE séparé sans condition `wallet >= amount`. Deux mises simultanées peuvent toutes deux passer la vérification avant d'être débitées.

**Impact :** solde potentiellement négatif ou incohérent lors de plusieurs opérations simultanées.

**Correction :** effectuer un UPDATE conditionnel (`wallet >= amount`) et vérifier `RowsAffected`, ou utiliser une transaction correctement verrouillée. Valider aussi les montants à la frontière du repository.

### AUD-007 — Les erreurs de crédit des jeux sont ignorées

- **Priorité : P1**
- **État : confirmé**
- **Fichiers :** `internal/commands/games_cmd.go`, `internal/games/manager.go`

Les handlers coinflip, dice, slots et blackjack ne vérifient pas systématiquement les erreurs renvoyées par `Credit` ou `Refund`. Une mise peut être débitée, puis le crédit du gain échouer sans signalement ni mécanisme de reprise.

**Correction :** traiter le débit et le règlement d'une partie comme une opération cohérente, vérifier chaque erreur et prévoir un mécanisme de règlement/idempotence. Ajouter un journal des mouvements (ledger) avant une exploitation publique.

### AUD-008 — Sessions Blackjack non protégées contre les interactions concurrentes

- **Priorité : P0**
- **État : risque fort confirmé par lecture statique, reproduction race à effectuer**
- **Fichiers :** `internal/games/blackjack.go`, `internal/repositories/bj_repo.go`, `internal/commands/games_cmd.go`

Plusieurs problèmes se cumulent :

- `HasActive` et `Start` sont deux opérations séparées : deux commandes simultanées peuvent démarrer deux parties ;
- `BJManager.Start` remplace la session présente dans la map ;
- `BJRepo.Open` utilise `INSERT OR REPLACE`, ce qui remplace une session persistée ;
- l'erreur de `repo.Open` est seulement journalisée, sans annuler le démarrage ;
- `Get` retourne un pointeur vers la session après avoir libéré le verrou ; `Hit` et `Stand` modifient ensuite cet objet sans verrou partagé ;
- deux clics simultanés peuvent manipuler ou régler la même partie.

**Correction :** encapsuler les transitions de session dans le manager, rendre le démarrage atomique, verrouiller chaque partie pendant Hit/Stand/settlement et garantir qu'une partie ne soit réglée qu'une fois.

### AUD-009 — Stock de boutique et opérations économiques à durcir

- **Priorité : P1**
- **État : risque à reproduire**
- **Fichier :** `internal/repositories/items_repo.go`

`Buy` lit le stock, puis le décrémente dans une instruction séparée qui ne contient pas de condition `stock > 0` et ne vérifie pas le nombre de lignes modifiées. Il faut garantir qu'un stock limité ne passe jamais sous zéro lors d'achats concurrents.

`Sell` et `Buy` utilisent des transactions, ce qui est positif, mais les invariants de solde, stock et inventaire doivent être vérifiés par des tests concurrents.

**Correction :** utiliser des mises à jour conditionnelles, vérifier `RowsAffected`, ajouter des contraintes SQL et tester les achats/ventes simultanés.

### AUD-010 — Administration économique : lecture/modification/écriture non atomique

- **Priorité : P1**
- **État : confirmé par lecture statique**
- **Fichiers :** `internal/economy/manager.go`, `internal/repositories/economy_repo.go`

`AdminRemove` lit le compte, calcule un nouveau portefeuille puis appelle `AdminSet`, qui réécrit aussi le solde bancaire lu précédemment. Une opération concurrente peut être écrasée par cette valeur périmée.

**Correction :** effectuer le retrait par UPDATE atomique ciblant uniquement le portefeuille, dans une transaction si nécessaire.

### AUD-011 — Configuration multi-serveurs incomplète

- **Priorité : P1 — blocage commercial**
- **État : confirmé**
- **Fichiers :** `internal/config/config.go`, `internal/commands/handler.go`, `internal/tickets/manager.go`, `internal/moderation/modlog.go`, `internal/database/settings_repo.go`

`GUILD_ID` est obligatoire dans la configuration et les commandes sont enregistrées avec cet identifiant, donc uniquement pour un serveur. En parallèle, la base contient des champs `guild_settings`, mais le gestionnaire de tickets et le logger sont initialisés avec des valeurs globales de `config.Config`.

**Impact :** la séparation des données métier existe déjà dans plusieurs repositories, mais les commandes et certaines configurations ne sont pas réellement multi-serveurs.

**Correction :** enregistrer les commandes globalement (ou sur chaque serveur géré), utiliser `GuildID` pour charger toute configuration de serveur et supprimer progressivement les paramètres serveur globaux. Prévoir une migration des variables d'environnement existantes.

### AUD-012 — Anti-spam : fenêtre fixe et map non nettoyée

- **Priorité : P1**
- **État : confirmé**
- **Fichier :** `internal/moderation/antispam.go`

Les compteurs sont réinitialisés ensemble toutes les cinq secondes. Ce n'est pas une fenêtre glissante par utilisateur : un spam qui chevauche deux réinitialisations peut être sous-compté. La map `warned` conserve les utilisateurs pendant toute la durée de vie du processus.

**Impact :** détection imprécise et croissance mémoire au fil des utilisateurs rencontrés. Le comportement « premier avertissement uniquement » reste permanent jusqu'au redémarrage.

**Correction :** utiliser un compteur à timestamps ou un rate limiter par utilisateur, avec expiration et nettoyage. Définir une politique claire pour les récidives.

### AUD-013 — Contrôle des rôles et validation des rôles configurés

- **Priorité : P2**
- **État : amélioration recommandée**
- **Fichiers :** `internal/moderation/autoroles.go`, `internal/commands/moderation_cmd.go`

Les commandes de configuration vérifient l'administrateur, ce qui est positif. En revanche, la configuration ne valide pas en amont que les rôles sont attribuables (hiérarchie du bot, rôle géré, rôle @everyone, cohérence du serveur). L'échec est laissé à l'API Discord lors de l'attribution.

**Correction :** vérifier le rôle, sa hiérarchie et les permissions du bot lors de la configuration, puis retourner une erreur explicite.

### AUD-014 — Commandes de contrôle musical accessibles sans contrôle de canal vocal

- **Priorité : P1**
- **État : confirmé par lecture statique**
- **Fichier :** `internal/commands/music_cmd.go`

Seule la commande `/play` vérifie que l'utilisateur est dans un salon vocal. Les commandes `/skip`, `/stop`, `/pause`, `/resume` et `/leave` ne vérifient pas que l'appelant partage le salon vocal du bot.

**Impact :** n'importe quel membre du serveur peut perturber ou arrêter la musique d'un autre groupe.

**Correction :** vérifier que l'appelant est dans le même canal vocal que le bot. Définir aussi une règle de permissions pour les actions sensibles.

### AUD-015 — Cycle de vie du lecteur audio à tester et renforcer

- **Priorité : P1**
- **État : risques à reproduire**
- **Fichiers :** `internal/music/manager.go`, `internal/music/player.go`, `internal/music/audio_cgo.go`, `internal/music/audio_nocgo.go`

Le lecteur partage la connexion vocale entre la boucle de lecture, les commandes et les opérations de déconnexion. Il faut vérifier les accès concurrents à `p.vc`, les connexions simultanées, et les chemins Skip/Stop/Disconnect. Le code de lecture lance une goroutine et utilise un canal `done` non bufferisé : les chemins d'arrêt doivent être testés pour éviter blocages et goroutines orphelines.

**Correction :** encapsuler la connexion et les transitions sous un verrou cohérent, définir une stratégie d'annulation et tester les chemins de fin/skip/stop sous le race detector.

### AUD-016 — Entrée yt-dlp : durée, validation et destinations réseau

- **Priorité : P1 à vérifier**
- **État : risque à analyser, pas de SSRF démontrée**
- **Fichiers :** `internal/music/ytdlp.go`, `internal/commands/music_cmd.go`

La commande externe est lancée avec `exec.Command` et non via un shell, ce qui réduit le risque d'injection shell. En revanche, la requête utilisateur peut être fournie comme URL et le processus n'a pas de délai maximal explicite.

**Risques :** processus bloqué ou coûteux ; accès à des destinations réseau non souhaitées selon les protocoles/URLs acceptés par yt-dlp.

**Correction :** imposer un timeout via contexte, limiter la taille de requête, restreindre les protocoles et hôtes acceptés, et contrôler les ressources du processus. Tester les URL locales/privées en environnement isolé avant de qualifier le risque SSRF.

### AUD-017 — XP : cooldown consommé avant attribution et mise à jour de niveau séparée

- **Priorité : P1**
- **État : confirmé par lecture statique**
- **Fichiers :** `internal/xp/manager.go`, `internal/repositories/xp_repo.go`

`CheckAndSetCooldown` effectue une mise à jour SQL conditionnelle atomique : c'est une bonne base. Mais le cooldown est enregistré avant l'ajout d'XP. Si `AddXP` échoue, l'utilisateur perd son attribution pendant 60 secondes. Le total XP et le niveau stocké sont également mis à jour dans deux opérations distinctes.

**Correction :** regrouper cooldown et attribution dans une transaction ; mettre à jour le total et le niveau de manière cohérente. Ajouter des tests de concurrence.

### AUD-018 — Prestige potentiellement répétable en concurrence

- **Priorité : P1**
- **État : risque confirmé par lecture statique**
- **Fichiers :** `internal/xp/manager.go`, `internal/repositories/xp_repo.go`

Le niveau est lu et vérifié avant l'appel à `Prestige`, puis l'UPDATE incrémente le prestige sans condition sur le niveau maximal. Deux commandes simultanées peuvent passer le contrôle avant que le niveau soit remis à zéro.

**Correction :** rendre la vérification du niveau et la remise à zéro atomiques, avec condition SQL et contrôle de `RowsAffected`.

### AUD-019 — Compteurs de statistiques et achievements à seuil

- **Priorité : P2**
- **État : risque de course**
- **Fichiers :** `internal/repositories/stats_repo.go`, `internal/xp/manager.go`

Les repositories incrémentent le compteur puis effectuent un SELECT séparé pour récupérer sa valeur. Sous concurrence, le SELECT peut renvoyer une valeur plus récente que celle de l'incrément courant. Les achievements déclenchés uniquement sur égalité exacte (100, 500, 1000 messages, etc.) peuvent alors être manqués.

**Correction :** récupérer la valeur atomiquement avec `RETURNING` si la version SQLite embarquée le permet, ou utiliser une transaction.

### AUD-020 — Base SQLite : gestion de charge, migrations et sauvegardes

- **Priorité : P2**
- **État : amélioration recommandée / validation d'exploitation nécessaire**
- **Fichiers :** `internal/database/database.go`, `internal/database/migrations.go`

La base utilise WAL et active les clés étrangères dans la chaîne de connexion, ce qui est positif. Aucun réglage explicite de `busy_timeout` ni de limites du pool `database/sql` n'est visible. Les migrations successives et ajouts de colonnes ne sont pas regroupés dans une transaction globale.

**Risques :** erreurs `database is locked` sous charge, migration partiellement appliquée si une étape échoue. La stratégie de sauvegarde/restauration n'est pas documentée dans les fichiers examinés.

**Correction :** définir une politique de connexions et de timeout adaptée à SQLite, rendre les migrations transactionnelles autant que possible, versionner les migrations et documenter des sauvegardes cohérentes/restaurations testées.

### AUD-021 — Docker : exécution root et durcissement incomplet

- **Priorité : P2**
- **État : confirmé pour l'absence de USER dans le Dockerfile**
- **Fichiers :** `Dockerfile`, `docker-compose.yml`

L'image finale ne définit pas d'utilisateur non privilégié. Aucun HEALTHCHECK Docker n'est défini, bien que l'application expose `/health` et `/ready`. La dépendance yt-dlp est installée sans version explicitement figée.

**Correction :** créer un utilisateur dédié, limiter les droits sur `/app/data`, ajouter un healthcheck, figer les dépendances d'exécution et définir des limites de ressources et une politique de mise à jour.

### AUD-022 — Health endpoints exposés sans authentification

- **Priorité : P2**
- **État : confirmé**
- **Fichier :** `cmd/main.go`

Le serveur HTTP écoute sur toutes les interfaces via `:%d`. `/health` retourne notamment uptime, nombre de serveurs et version, sans authentification. Cela peut être acceptable derrière un reverse proxy ou un réseau privé, mais ne devrait pas être exposé publiquement sans réflexion.

**Correction :** limiter l'écoute au réseau nécessaire ou filtrer l'accès au niveau réseau/proxy ; réduire les informations retournées publiquement. Vérifier également les méthodes HTTP acceptées.

### AUD-023 — Absence de tests automatisés et de CI repérée

- **Priorité : P0 transversal**
- **État : confirmé sur l'arbre examiné et les sorties locales**
- **Périmètre :** dépôt complet

Aucun fichier `*_test.go` ni workflow GitHub Actions n'apparaît dans l'arbre examiné. `go test ./...` termine mais tous les packages indiquent `[no test files]`.

**Impact :** aucune protection contre les régressions lors des corrections de permissions, économie, concurrence ou multi-serveurs.

**Correction :** ajouter des tests unitaires/repository, tests d'intégration SQLite, tests concurrents et une CI exécutant formatage, tests, vet et build.

### AUD-024 — Incohérence de version Go documentée

- **Priorité : P2**
- **État : à confirmer sur le README courant**
- **Fichiers :** `go.mod`, `README.md`

Le module déclare `go 1.26.1`, tandis que la documentation précédemment examinée annonçait Go 1.22+. Cette compatibilité doit être vérifiée et harmonisée : ne pas annoncer une version minimale inférieure à celle réellement requise par le code et les dépendances.

### AUD-025 — Licence et droits de commercialisation non clarifiés

- **Priorité : pré-lancement**
- **État : aucun fichier LICENSE repéré dans l'arbre**
- **Périmètre :** racine du dépôt et dépendances

Aucun fichier de licence n'est présent à la racine de l'arbre examiné. L'absence de licence ne signifie pas que le code est librement réutilisable : les droits restent à clarifier. Il faut confirmer la titularité du code, les contributions éventuelles et les licences des dépendances avant commercialisation.

**Correction :** documenter la provenance du code et les droits, puis choisir une licence adaptée si une licence open source est souhaitée. Vérifier les conditions des plateformes et services utilisés.

## 4. Points positifs observés

- Séparation en packages Go relativement claire (commands, managers, repositories, database, events).
- Requêtes SQL paramétrées : pas de concaténation visible des entrées utilisateur dans les requêtes examinées, hors noms de colonnes fixes des migrations.
- Les données XP, économie, inventaire et achievements sont généralement indexées logiquement par `guild_id` et `user_id`.
- Les opérations de transfert, dépôt, retrait, achat et vente utilisent déjà des transactions dans plusieurs repositories.
- `XPRepo.CheckAndSetCooldown` utilise une mise à jour conditionnelle atomique.
- Les commandes administratives vérifient l'autorisation administrateur via `isAdmin`.
- `exec.Command` est utilisé sans shell pour yt-dlp.
- Le mode `!cgo` permet de compiler une version sans audio sur Windows.
- Docker sépare l'étape de build et l'image d'exécution, et conserve les données SQLite dans un volume nommé.

Ces points doivent être préservés pendant les corrections.

## 5. Hors périmètre / validations nécessaires

Avant la mise en production, compléter par :

- tests Discord réels avec un serveur de test et plusieurs rôles ;
- tests de concurrence avec `go test -race ./...` sur les composants adaptés ;
- tests de restauration d'une sauvegarde SQLite ;
- build et exécution Docker Linux avec CGO, ffmpeg et libopus ;
- vérification des permissions et intents dans le Developer Portal Discord ;
- revue des limites et règles Discord applicables aux commandes, jeux simulant des mises et options de monétisation ;
- revue des licences et versions de toutes les dépendances.

## 6. Références de code principales

- [Commandes tickets](internal/commands/ticket_cmd.go)
- [Gestionnaire tickets](internal/tickets/manager.go)
- [Repository tickets](internal/database/tickets_repo.go)
- [Gestion économie](internal/economy/manager.go)
- [Repository économie](internal/repositories/economy_repo.go)
- [Repository boutique](internal/repositories/items_repo.go)
- [Jeux et Blackjack](internal/games/blackjack.go)
- [Commandes jeux](internal/commands/games_cmd.go)
- [XP manager](internal/xp/manager.go)
- [XP repository](internal/repositories/xp_repo.go)
- [Anti-spam](internal/moderation/antispam.go)
- [Gestion musicale](internal/music/player.go)
- [Entrée yt-dlp](internal/music/ytdlp.go)
- [Configuration](internal/config/config.go)
- [Enregistrement commandes](internal/commands/handler.go)
- [Base et migrations](internal/database/database.go)

---

**Statut global :** base de code exploitable pour poursuivre le développement, mais pas encore prête à être proposée publiquement comme service multi-serveurs sans correction des problèmes P0 et mise en place d'une suite de tests.

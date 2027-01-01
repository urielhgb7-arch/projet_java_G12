# Cahier des Charges Fonctionnel et Technique (CDC)

**Projet** : Application de gestion de contenu multimédia (Groupe 12)
**Formation** : L2 Informatique, module Java avancé
**Dépôt** : `projet_java_G12` (`https://github.com/urielhgb7-arch/projet_java_G12`)
**Version** : 2.1 (Architecture Modulaire, Diagrammes UML complets, `F1` à `F14`, `RG1` à `RG21` et inscription en ligne SMTP TLS sécurisée)
**Date** : 2027-01-01
**Statut** : Référence technique consolidée (prête pour implémentation et soutenance)
**Documents liés** : [ENONCE_MCD_DICTIONNAIRE.md](./ENONCE_MCD_DICTIONNAIRE.md), [README.md](../README.md), [CONTRIBUTING.md](../CONTRIBUTING.md), [.gitignore](../.gitignore)

---

## 1. Contexte, objectifs et acteurs

### 1.1 Contexte et objectif
Les fichiers multimédias (images, vidéos, audios, documents) sont souvent répartis entre plusieurs dossiers et appareils. Le projet vise à développer une application de bureau **Java** (interface **Swing** habillée avec **FlatLaf**) adossée à **PostgreSQL** et à un stockage local relatif, permettant de centraliser, organiser, partager de manière ciblée, évaluer, rechercher et consulter ces contenus tout en isolant chaque fonctionnalité dans un module indépendant résilient aux pannes (`RG20`).

### 1.2 Acteurs du système

| Acteur | Valeur `role_user` | Droits fonctionnels |
|---|---|---|
| **Membre** | `MEMBRE` | Gère son profil (`F1`), ses médias (`F3`, `F5`, `F9`, `F13`, `F14`), ses playlists (`F6`), ses favoris (`F8`), ses évaluations (`F12`), son historique personnel (`F11`), ses recherches (`F7`) et les statistiques sur les médias actifs auxquels il a accès (`F10`). |
| **Administrateur** | `ADMIN` | Dispose des droits d'un membre, gère en plus les comptes et rôles (`F2`), les catégories (`F4`), l'ensemble des médias (actifs et en corbeille), et peut modérer tout commentaire (`F12`). Conformément à `RG6` et `RG16`, il n'accède ni aux playlists ni à l'historique personnel d'autrui. |

### 1.3 Périmètre exclu (hors sujet)
- Aucun serveur web distant, API REST, application mobile ou synchronisation cloud.
- Aucun stockage de fichiers binaires (`BYTEA` / `BLOB`) dans PostgreSQL.
- Aucun lecteur vidéo/audio embarqué lourd (ouverture déléguée à l'application système).
- Aucune suppression autonome de son propre compte dans `F1` (seul `ADMIN` supprime un compte via `F2`).
- Aucun partage collaboratif de playlists (`RG6`) ni consultation de l'historique d'un autre compte (`RG16`).

---

## 2. Périmètre fonctionnel (`F1` à `F14`) et lots d'équipe

Les fonctionnalités `F1` à `F14` sont strictement identiques à [ENONCE_MCD_DICTIONNAIRE.md](./ENONCE_MCD_DICTIONNAIRE.md).

| N° | Module | Package vertical | Fonctionnalités | Acteur | Obligatoire (`app.properties`) | Lot |
|---|---|---|---|---|---|---|
| **F1** | Comptes | `modules.auth` | S'inscrire en ligne (vérification e-mail OTP SMTP TLS), se connecter, se déconnecter, modifier son profil, réinitialiser son mot de passe | Tous | Oui (`isRequired = true`) | Lot A |
| **F2** | Utilisateurs | `modules.adminusers` | Consulter et supprimer des comptes, attribuer un rôle | Administrateur | Non (`module.adminusers.enabled`) | Lot A |
| **F3** | Médias | `modules.media` | Ajouter, consulter, modifier, supprimer un média, choisir sa visibilité (public ou privé) | Tous | Oui (`isRequired = true`) | Lot B |
| **F4** | Catégories | `modules.categories` | Créer, modifier, supprimer une catégorie | Administrateur | Non (`module.categories.enabled`) | Lot C |
| **F5** | Tags | `modules.tags` | Associer ou retirer des mots-clés sur un média | Tous | Non (`module.tags.enabled`) | Lot C |
| **F6** | Playlists | `modules.playlist` | Créer une playlist, y ajouter, retirer et ordonner des médias | Tous | Non (`module.playlist.enabled`) | Lot D |
| **F7** | Recherche | `modules.search` | Chercher et filtrer par titre, type, catégorie, tag ou date | Tous | Non (`module.search.enabled`) | Lot D |
| **F8** | Favoris | `modules.favorites` | Marquer ou retirer un média consultable en favori et consulter ses favoris | Tous | Non (`module.favorites.enabled`) | Lot D |
| **F9** | Partage ciblé | `modules.sharing` | Accorder ou révoquer l'accès en lecture à un média privé pour un membre désigné | Tous | Non (`module.sharing.enabled`) | Lot A |
| **F10** | Statistiques | `modules.stats` | Consulter les indicateurs (répartition par type et catégorie, volume occupé, médias les plus consultés et mieux notés) | Tous | Non (`module.stats.enabled`) | Lot C |
| **F11** | Historique | `modules.history` | Enregistrer automatiquement les consultations de médias, afficher et vider son historique | Tous | Non (`module.history.enabled`) | Lot D |
| **F12** | Évaluations | `modules.reviews` | Attribuer, modifier ou supprimer une note (1 à 5) et un commentaire sur un média consultable | Tous | Non (`module.reviews.enabled`) | Lot C |
| **F13** | Corbeille | `modules.trash` | Placer un média à la corbeille, le restaurer ou le supprimer définitivement | Tous | Non (`module.trash.enabled`) | Lot B |
| **F14** | Import assisté | `modules.smartimport` | Importer un fichier par glisser-déposer avec pré-remplissage automatique des métadonnées détectables | Tous | Non (`module.smartimport.enabled`) | Lot B |

### Répartition Git cible (4 étudiants, alignée sur `CONTRIBUTING.md`)
Un socle commun (`core/` + `pom.xml` + `sql/01_schema.sql`) est fusionné en premier, puis chaque étudiant développe son lot sans toucher aux autres packages `modules.*` :
- **Lot A** : `modules.auth` (`F1`), `modules.adminusers` (`F2`), `modules.sharing` (`F9`)
- **Lot B** : `modules.media` (`F3`), `modules.smartimport` (`F14`), `modules.trash` (`F13`)
- **Lot C** : `modules.categories` (`F4`), `modules.tags` (`F5`), `modules.reviews` (`F12`), `modules.stats` (`F10`)
- **Lot D** : `modules.playlist` (`F6`), `modules.favorites` (`F8`), `modules.history` (`F11`), `modules.search` (`F7`)

---

## 3. Matrice de traçabilité des règles de gestion (`RG1` à `RG21`)

| RG | Énoncé exact | Application SQL (PostgreSQL) | Application Java (`core` / `modules.*`) | Vérification clé |
|---|---|---|---|---|
| **RG1** | Chaque utilisateur a un seul rôle et une adresse e-mail unique. | `role_user NOT NULL DEFAULT 'MEMBRE' CHECK (role_user IN ('ADMIN', 'MEMBRE'))`, `UNIQUE (email_user)` + index unique `LOWER(email_user)`. | Normalisation e-mail en minuscules, rôle forcé à `MEMBRE` à l'inscription (`F1`), traduction `SQLSTATE 23505`. | Doublon insensible à la casse refusé. |
| **RG2** | Un média est ajouté par un seul utilisateur. | `media.id_user INTEGER NOT NULL` (FK `utilisateur`). | `id_user` imposé depuis `SessionContext` à la création, immuable ensuite. | Insertion sans `id_user` impossible. |
| **RG3** | Un média est d'un seul type : image, vidéo, audio ou document. | Table `media` + 4 tables filles PK=FK `id_media`. Triggers `BEFORE` d'exclusivité (`X`) et `CONSTRAINT TRIGGER DEFERRABLE INITIALLY DEFERRED` de totalité (`T`). | Transaction JDBC atomique insérant dans `media` puis dans exactement 1 table fille. Hiérarchie `Media` + 4 sous-classes. | 0 ou 2 sous-types rejetés au `COMMIT` (`23514`). |
| **RG4** | Un média appartient à une et une seule catégorie. | `media.id_cat INTEGER NOT NULL` (FK `categorie`). | Sélection obligatoire d'une catégorie existante à l'ajout (`F3`, `F14`) et modification. | `id_cat = NULL` rejeté. |
| **RG5** | Un média peut porter zéro ou plusieurs tags. | Table `etiqueter(id_media, id_tag)` PK composite, FK `ON DELETE CASCADE`. | `modules.tags` contrôle le droit de modification (`RG10`) et l'unicité de `libelle_tag`. | Aucun doublon `(id_media, id_tag)`. |
| **RG6** | Une playlist appartient à un seul utilisateur, qui seul y a accès. | `playlist.id_user INTEGER NOT NULL` (FK `utilisateur`). | Filtre `AND p.id_user = ?` sur toutes les requêtes de `modules.playlist`, y compris pour `ADMIN`. | Un `ADMIN` ne lit ni ne modifie la playlist d'autrui. |
| **RG7** | Une playlist contient zéro ou plusieurs médias, dans un ordre défini. | `contenir.position INTEGER NOT NULL CHECK (position >= 1)` + `UNIQUE (id_playlist, position) DEFERRABLE INITIALLY DEFERRED`. | Réordonnancement atomique en transaction JDBC, lecture `ORDER BY c.position ASC`, `MAX(position) + 1` calculé sur toutes les lignes de la playlist (y compris masquées). | Inversion de positions sans collision temporaire. |
| **RG8** | Un média apparaît au maximum une fois dans une même playlist. | `PRIMARY KEY (id_playlist, id_media)` sur `contenir`. | Contrôle préalable + capture `SQLSTATE 23505`. | Double ajout bloqué. |
| **RG9** | Le propriétaire choisit la visibilité de son média : public ou privé (`PRIVE` par défaut). Un média public actif est consultable par tous les utilisateurs connectés ; un média privé actif est consultable par son propriétaire, l'administrateur et les membres bénéficiaires d'un partage ciblé. | `visibilite_media VARCHAR(10) NOT NULL DEFAULT 'PRIVE' CHECK (IN ('PUBLIC', 'PRIVE'))`, `date_suppression TIMESTAMPTZ NULL`, table `partager`. | Prédicat SQL canonique de visibilité active appliqué dans `media`, `search`, `playlist`, `favorites`, `stats`, `reviews` et `history`. | Un média `PRIVE` actif partagé devient lisible uniquement par le bénéficiaire désigné, en lecture seule. |
| **RG10** | Un membre ne modifie, ne partage, ne place à la corbeille et ne supprime que ses propres médias (l'administrateur dispose de ces droits sur tous les médias et peut modérer tout commentaire). | Vérification `AND (id_user = ? OR ? = 'ADMIN')` dans `UPDATE`/`DELETE` sur `media`. Dans `evaluer`, un membre supprime/modifie uniquement sa ligne ; `ADMIN` peut supprimer toute ligne (`DELETE`). | Contrôles RBAC côté `service` avant chaque écriture dans `media`, `tags`, `sharing`, `trash`, `reviews`. | Un membre bénéficiaire d'un partage `F9` ne peut ni modifier ni supprimer ni repartager le média. |
| **RG11** | Un utilisateur ne peut ajouter à ses playlists ou à ses favoris que les médias actifs qu'il a le droit de consulter. Un média devenu inaccessible ou placé à la corbeille n'y est plus affiché. | Prédicat SQL canonique `m.date_suppression IS NULL AND (PUBLIC OR proprietaire OR ADMIN OR partage)` dans les lectures de `contenir` et `favoriser`. | Vérification d'accès avant ajout dans `modules.playlist` et `modules.favorites`. Les lignes existantes sont conservées en base pour préserver l'intégrité en cas de restauration ou repartage. | Média passé `PRIVE`, partage révoqué ou mis en corbeille : immédiatement masqué des playlists et favoris tiers. |
| **RG12** | Une catégorie qui contient des médias (actifs ou dans la corbeille) ne peut pas être supprimée. | `FOREIGN KEY (id_cat) REFERENCES categorie(id_cat) ON DELETE RESTRICT` sur `media` (couvre actifs et corbeille). | Capture `SQLSTATE 23503` dans `modules.categories` avec message explicite indiquant que des médias (actifs ou en corbeille) utilisent la catégorie. | Suppression impossible tant qu'un média en corbeille référence encore la catégorie. |
| **RG13** | La suppression d'un compte entraîne celle de ses médias, playlists, favoris, partages, évaluations et historiques de consultation. | `ON DELETE CASCADE` sur `media.id_user`, `playlist.id_user`, `partager.id_user`, `favoriser.id_user`, `consulter.id_user`, `evaluer.id_user` (et cascades depuis `media` vers sous-types, `etiqueter`, `contenir`, `partager`, `favoriser`, `consulter`, `evaluer`). | `modules.adminusers` relève les `chemin_media` (`FOR UPDATE`), supprime le compte, `commit()`, puis purge les fichiers disque via `StorageManager.deleteAllBestEffort`. Bloque la suppression du dernier `ADMIN`. | Aucun orphelin SQL ; les fichiers ne sont jamais supprimés en cas de rollback. |
| **RG14** | Le propriétaire d'un média privé peut accorder ou révoquer à tout moment un partage ciblé en lecture seule vers un autre utilisateur existant (hors lui-même), au maximum une fois par couple `(utilisateur, média)`. | Table `partager(id_user, id_media, date_partage)` PK `(id_user, id_media)` + trigger `BEFORE INSERT OR UPDATE` interdisant `NEW.id_user = media.id_user` (`SQLSTATE 23514`). | `modules.sharing` vérifie propriété (ou `ADMIN`), `date_suppression IS NULL`, `visibilite_media = 'PRIVE'`, destinataire existant différent du propriétaire. | Auto-partage et doublon rejetés en Java et en SQL. |
| **RG15** | Un utilisateur peut marquer un média consultable en favori au maximum une fois. | Table `favoriser(id_user, id_media, date_favori)` PK `(id_user, id_media)`. | `modules.favorites` vérifie le prédicat de visibilité active avant `INSERT` et capture `23505`. | Double favori impossible. |
| **RG16** | Chaque ouverture d'un média par un utilisateur met à jour son historique personnel de consultation (`date_consult` et compteur `nb_consult`). L'historique d'un utilisateur n'est visible que par lui-même. | Table `consulter(id_user, id_media, date_consult, nb_consult)` PK `(id_user, id_media)`, `CHECK (nb_consult > 0)`. Upsert atomique `INSERT ... ON CONFLICT DO UPDATE`. | `modules.media` publie `MediaOpenedEvent` sur `AppEventBus`. `modules.history` écoute l'événement en isolation. Toutes les lectures/vidages filtrent strictement `id_user = currentUser` (y compris pour `ADMIN`). | Un bug ou une désactivation de `modules.history` ne bloque jamais l'ouverture du média (`RG20`). |
| **RG17** | Un utilisateur peut déposer au maximum une évaluation (`note_eval` entière de 1 à 5 et `commentaire_eval` facultatif) par média actif qu'il a le droit de consulter. | Table `evaluer(id_user, id_media, note_eval, commentaire_eval, date_eval)` PK `(id_user, id_media)`, `CHECK (note_eval BETWEEN 1 AND 5)`, `VARCHAR(500)`. | `modules.reviews` vérifie accès au média actif avant `INSERT`/mise à jour, autorise le propriétaire à modifier/supprimer son évaluation et `ADMIN` à supprimer tout commentaire (modération). | Note `0` ou `6`, commentaire `> 500` car. ou doublon refusés. |
| **RG18** | La mise à la corbeille d'un média est une suppression logique réversible (`date_suppression` renseignée) : un média en corbeille est exclu des recherches, playlists, favoris, partages et statistiques courantes jusqu'à sa restauration ou sa suppression physique définitive. | `media.date_suppression TIMESTAMPTZ NULL`, index partiels `idx_media_actifs` et `idx_media_corbeille`. | `modules.trash` gère mise en corbeille (`SET date_suppression = CURRENT_TIMESTAMP`), restauration (`SET date_suppression = NULL`) et suppression définitive (`DELETE` + purge disque post-commit). Toutes les requêtes actives filtrent `m.date_suppression IS NULL`. | Restauration ramène le média avec ses tags, playlists, favoris, partages et évaluations intacts. |
| **RG19** | Lors d'un import assisté (glisser-déposer ou sélecteur), les métadonnées détectées automatiquement (titre initial, extension, taille, dimensions d'image, nombre de pages PDF) restent modifiables manuellement en cas de format non reconnu. | Mêmes contraintes `media` + tables filles (`ck_image_*`, `ck_document_nb_pages`). | `modules.smartimport` extrait les métadonnées via `ImageIO` et `PdfBoxMetadataExtractor` (dans un `try/catch` isolé) et pré-remplit un formulaire éditable. | Un PDF chiffré ou corrompu affiche un avertissement discret et laisse l'utilisateur saisir `nb_pages` manuellement. |
| **RG20** | L'application est découpée en modules fonctionnels isolés autour d'un noyau commun : toute erreur d'exécution ou désactivation d'un module est confinée à son panneau sans interrompre les autres modules. | Schéma partagé strictement propriétaire par module (chaque module n'écrit que dans ses tables dédiées). | Interface `FeatureModule`, `ModuleRegistry`, `FeatureFlags` (`app.properties`), Error Boundary Swing `SafeModulePanel` (sync + `SwingWorker`), `AppEventBus` isolant chaque abonné par `try/catch`, zéro import `modules.X -> modules.Y`. | Désactiver `module.stats.enabled=false` ou lever une exception dans `favorites` laisse `MainFrame` et tous les autres onglets opérationnels. |
| **RG21** | Tout compte créé en ligne doit valider son adresse e-mail par un code OTP à usage unique (6 chiffres `SecureRandom`, transmis par SMTP TLS, stocké en SHA-256, expirant après 15 min, max 5 tentatives et 1 envoi par minute) avant d'ouvrir une session. La connexion applique un mot de passe fort, un verrouillage de 15 min après 5 échecs consécutifs et des messages anti-énumération. | Colonnes `email_verifie BOOLEAN`, `echecs_connexion INTEGER`, `verrouille_jusqua TIMESTAMPTZ` sur `utilisateur` + table `verification_compte` (`code_hash CHAR(64)`, `type_verif`, `date_expiration`, `nb_tentatives CHECK (0..5)`, `utilise`, `date_envoi`, FK `ON DELETE CASCADE`). | `OtpService` (`SecureRandom`, SHA-256, `MessageDigest.isEqual`), `EmailSender` (`angus-mail` en `STARTTLS`/`SMTPS` avec vérification d'identité TLS), `PasswordPolicy` (10+ car., maj/min/chiffre/spécial), verrouillage temporaire dans `AuthService`. | Un compte non vérifié ne peut pas se connecter ; un code expiré, déjà utilisé ou dépassant 5 essais est invalidé ; aucun code ni mot de passe en clair en base ou en log. |

---

## 4. Modèle de données et dictionnaire de données

### 4.1 Synthèse du modèle (16 tables PostgreSQL)
Le dictionnaire exhaustif (`Code | Désignation | Type | Taille | Contrainte | Exemple | Appartient à`) et le MCD Merise complet figurent dans [ENONCE_MCD_DICTIONNAIRE.md](./ENONCE_MCD_DICTIONNAIRE.md). Les 16 tables physiques sont :
1. **Entités principales (6)** : `utilisateur` (avec `email_verifie`, `echecs_connexion`, `verrouille_jusqua`), `verification_compte` (OTP SHA-256 `RG21`), `categorie`, `tag`, `media` (avec `date_suppression`), `playlist`.
2. **Sous-types `XT` de `media` (4)** : `image`, `video`, `audio`, `document`.
3. **Associations `N,N` (6)** : `etiqueter`, `contenir`, `partager`, `favoriser`, `consulter`, `evaluer`.

### 4.2 Diagramme MLD relationnel PostgreSQL (`erDiagram`)

```mermaid
erDiagram
    UTILISATEUR {
        integer id_user PK
        varchar nom_user
        varchar email_user UK
        varchar mdp_user
        varchar role_user
        boolean email_verifie
        integer echecs_connexion
        timestamptz verrouille_jusqua
    }

    VERIFICATION_COMPTE {
        integer id_verif PK
        char code_hash
        varchar type_verif
        timestamptz date_expiration
        smallint nb_tentatives
        boolean utilise
        timestamptz date_envoi
        integer id_user FK
    }

    CATEGORIE {
        integer id_cat PK
        varchar nom_cat UK
    }

    TAG {
        integer id_tag PK
        varchar libelle_tag UK
    }

    MEDIA {
        integer id_media PK
        varchar titre_media
        text desc_media
        varchar chemin_media UK
        varchar format_media
        bigint taille_media
        timestamptz date_ajout
        varchar visibilite_media
        timestamptz date_suppression
        integer id_user FK
        integer id_cat FK
    }

    IMAGE {
        integer id_media PK, FK
        integer largeur_img
        integer hauteur_img
    }

    VIDEO {
        integer id_media PK, FK
        integer duree_video
        varchar resolution_video
    }

    AUDIO {
        integer id_media PK, FK
        integer duree_audio
        varchar artiste_audio
    }

    DOCUMENT {
        integer id_media PK, FK
        integer nb_pages
    }

    ETIQUETER {
        integer id_media PK, FK
        integer id_tag PK, FK
    }

    PLAYLIST {
        integer id_playlist PK
        varchar nom_playlist
        date date_creation
        integer id_user FK
    }

    CONTENIR {
        integer id_playlist PK, FK
        integer id_media PK, FK
        integer position
    }

    PARTAGER {
        integer id_user PK, FK
        integer id_media PK, FK
        timestamptz date_partage
    }

    FAVORISER {
        integer id_user PK, FK
        integer id_media PK, FK
        timestamptz date_favori
    }

    CONSULTER {
        integer id_user PK, FK
        integer id_media PK, FK
        timestamptz date_consult
        integer nb_consult
    }

    EVALUER {
        integer id_user PK, FK
        integer id_media PK, FK
        smallint note_eval
        varchar commentaire_eval
        timestamptz date_eval
    }

    UTILISATEUR ||--o{ VERIFICATION_COMPTE : "VERIFIER (CASCADE)"
    UTILISATEUR ||--o{ MEDIA : "AJOUTER (CASCADE)"
    CATEGORIE ||--o{ MEDIA : "CLASSER (RESTRICT)"
    MEDIA ||--o| IMAGE : "sous-type XT"
    MEDIA ||--o| VIDEO : "sous-type XT"
    MEDIA ||--o| AUDIO : "sous-type XT"
    MEDIA ||--o| DOCUMENT : "sous-type XT"
    MEDIA ||--o{ ETIQUETER : "ETIQUETER"
    TAG ||--o{ ETIQUETER : "ETIQUETER"
    UTILISATEUR ||--o{ PLAYLIST : "CREER (CASCADE)"
    PLAYLIST ||--o{ CONTENIR : "CONTENIR"
    MEDIA ||--o{ CONTENIR : "CONTENIR"
    UTILISATEUR ||--o{ PARTAGER : "PARTAGER (CASCADE)"
    MEDIA ||--o{ PARTAGER : "PARTAGER (CASCADE)"
    UTILISATEUR ||--o{ FAVORISER : "FAVORISER (CASCADE)"
    MEDIA ||--o{ FAVORISER : "FAVORISER (CASCADE)"
    UTILISATEUR ||--o{ CONSULTER : "CONSULTER (CASCADE)"
    MEDIA ||--o{ CONSULTER : "CONSULTER (CASCADE)"
    UTILISATEUR ||--o{ EVALUER : "EVALUER (CASCADE)"
    MEDIA ||--o{ EVALUER : "EVALUER (CASCADE)"
```

### 4.3 Propriété des tables par module (`RG20`)
Chaque module détient l'écriture exclusive sur ses tables afin d'éviter les couplages cachés :

| Module | Tables en écriture exclusive | Tables lues (jointures `SELECT` uniquement) |
|---|---|---|
| `modules.auth` | `utilisateur` (inscription, profil, verrouillage), `verification_compte` (OTP `RG21`) | `utilisateur`, `verification_compte` |
| `modules.adminusers` | `utilisateur` (rôle, suppression cascade `RG13`) | `utilisateur`, `media` (collecte `chemin_media` avant delete) |
| `modules.media` | `media`, `image`, `video`, `audio`, `document` (création, MAJ, visibilité) | `categorie`, `partager`, `tag`, `etiqueter` |
| `modules.smartimport` | Délègue la création atomique via le port `core.contract.MediaWritePort` | `categorie` |
| `modules.trash` | `media` (`date_suppression` et `DELETE` définitif) | `media` (+ 4 sous-types) |
| `modules.categories` | `categorie` | `categorie`, `media` (comptage pour message `RG12`) |
| `modules.tags` | `tag`, `etiqueter` | `tag`, `etiqueter`, `media` |
| `modules.playlist` | `playlist`, `contenir` | `playlist`, `contenir`, `media`, `partager` |
| `modules.search` | Aucune (lecture seule) | `media` (+ 4 sous-types), `categorie`, `etiqueter`, `tag`, `partager` |
| `modules.favorites` | `favoriser` | `favoriser`, `media`, `partager` |
| `modules.sharing` | `partager` | `partager`, `media`, `utilisateur` |
| `modules.history` | `consulter` | `consulter`, `media`, `partager` |
| `modules.reviews` | `evaluer` | `evaluer`, `media`, `utilisateur`, `partager` |
| `modules.stats` | Aucune (lecture seule) | `media` (+ 4 sous-types), `categorie`, `consulter`, `evaluer`, `partager` |

---

## 5. Script DDL PostgreSQL 14+ de référence et requêtes critiques

### 5.1 Script DDL complet (16 tables + triggers XT + anti-auto-partage + OTP)
Ce script sera versionné dans `sql/01_schema.sql` au Lot 0.

```sql
-- =============================================================================
-- Schema PostgreSQL 14+ : Application de gestion de contenu multimedia (Groupe 12)
-- Version 2.1 : 16 tables (F1..F14, RG1..RG21), fidele au MCD et au dictionnaire.
-- =============================================================================

BEGIN;

-- 1. UTILISATEUR (inclut securite d'authentification RG21)
CREATE TABLE utilisateur (
    id_user           INTEGER      GENERATED ALWAYS AS IDENTITY,
    nom_user          VARCHAR(100) NOT NULL,
    email_user        VARCHAR(255) NOT NULL,
    mdp_user          VARCHAR(100) NOT NULL,
    role_user         VARCHAR(10)  NOT NULL DEFAULT 'MEMBRE',
    email_verifie     BOOLEAN      NOT NULL DEFAULT FALSE,
    echecs_connexion  INTEGER      NOT NULL DEFAULT 0,
    verrouille_jusqua TIMESTAMPTZ,
    CONSTRAINT pk_utilisateur PRIMARY KEY (id_user),
    CONSTRAINT uq_utilisateur_email UNIQUE (email_user),
    CONSTRAINT ck_utilisateur_nom_non_vide CHECK (BTRIM(nom_user) <> ''),
    CONSTRAINT ck_utilisateur_email_format CHECK (POSITION('@' IN email_user) > 1),
    CONSTRAINT ck_utilisateur_mdp_non_vide CHECK (BTRIM(mdp_user) <> ''),
    CONSTRAINT ck_utilisateur_role CHECK (role_user IN ('ADMIN', 'MEMBRE')),
    CONSTRAINT ck_utilisateur_echecs_positif CHECK (echecs_connexion >= 0)
);

CREATE UNIQUE INDEX uq_utilisateur_email_lower
    ON utilisateur (LOWER(email_user));

-- 1b. VERIFICATION_COMPTE (OTP SHA-256 pour inscription en ligne et reset MDP, RG21)
CREATE TABLE verification_compte (
    id_verif        INTEGER     GENERATED ALWAYS AS IDENTITY,
    id_user         INTEGER     NOT NULL,
    code_hash       CHAR(64)    NOT NULL,
    type_verif      VARCHAR(16) NOT NULL,
    date_expiration TIMESTAMPTZ NOT NULL,
    nb_tentatives   SMALLINT    NOT NULL DEFAULT 0,
    utilise         BOOLEAN     NOT NULL DEFAULT FALSE,
    date_envoi      TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT pk_verification_compte PRIMARY KEY (id_verif),
    CONSTRAINT fk_verif_utilisateur FOREIGN KEY (id_user)
        REFERENCES utilisateur (id_user)
        ON DELETE CASCADE,
    CONSTRAINT ck_verif_code_hash_hex CHECK (code_hash ~ '^[0-9a-f]{64}$'),
    CONSTRAINT ck_verif_type CHECK (type_verif IN ('INSCRIPTION', 'RESET_MDP')),
    CONSTRAINT ck_verif_tentatives CHECK (nb_tentatives BETWEEN 0 AND 5)
);

CREATE INDEX idx_verif_user_type_exp
    ON verification_compte (id_user, type_verif, date_expiration DESC)
    WHERE utilise = FALSE;

-- 2. CATEGORIE
CREATE TABLE categorie (
    id_cat  INTEGER GENERATED ALWAYS AS IDENTITY,
    nom_cat VARCHAR(100) NOT NULL,
    CONSTRAINT pk_categorie PRIMARY KEY (id_cat),
    CONSTRAINT uq_categorie_nom UNIQUE (nom_cat),
    CONSTRAINT ck_categorie_nom_non_vide CHECK (BTRIM(nom_cat) <> '')
);

CREATE UNIQUE INDEX uq_categorie_nom_lower
    ON categorie (LOWER(nom_cat));

-- 3. TAG
CREATE TABLE tag (
    id_tag      INTEGER GENERATED ALWAYS AS IDENTITY,
    libelle_tag VARCHAR(60) NOT NULL,
    CONSTRAINT pk_tag PRIMARY KEY (id_tag),
    CONSTRAINT uq_tag_libelle UNIQUE (libelle_tag),
    CONSTRAINT ck_tag_libelle_non_vide CHECK (BTRIM(libelle_tag) <> '')
);

CREATE UNIQUE INDEX uq_tag_libelle_lower
    ON tag (LOWER(libelle_tag));

-- 4. MEDIA (table mere XT + suppression logique corbeille F13/RG18)
CREATE TABLE media (
    id_media         INTEGER GENERATED ALWAYS AS IDENTITY,
    titre_media      VARCHAR(200) NOT NULL,
    desc_media       TEXT,
    chemin_media     VARCHAR(500) NOT NULL,
    format_media     VARCHAR(20)  NOT NULL,
    taille_media     BIGINT       NOT NULL,
    date_ajout       TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    visibilite_media VARCHAR(10)  NOT NULL DEFAULT 'PRIVE',
    date_suppression TIMESTAMPTZ,
    id_user          INTEGER      NOT NULL,
    id_cat           INTEGER      NOT NULL,
    CONSTRAINT pk_media PRIMARY KEY (id_media),
    CONSTRAINT uq_media_chemin UNIQUE (chemin_media),
    CONSTRAINT ck_media_titre_non_vide CHECK (BTRIM(titre_media) <> ''),
    CONSTRAINT ck_media_chemin_non_vide CHECK (BTRIM(chemin_media) <> ''),
    CONSTRAINT ck_media_format_non_vide CHECK (BTRIM(format_media) <> ''),
    CONSTRAINT ck_media_taille_positive CHECK (taille_media > 0),
    CONSTRAINT ck_media_visibilite CHECK (visibilite_media IN ('PUBLIC', 'PRIVE')),
    -- RG2 et RG13
    CONSTRAINT fk_media_utilisateur FOREIGN KEY (id_user)
        REFERENCES utilisateur (id_user)
        ON DELETE CASCADE,
    -- RG4 et RG12 (couvre medias actifs et medias en corbeille)
    CONSTRAINT fk_media_categorie FOREIGN KEY (id_cat)
        REFERENCES categorie (id_cat)
        ON DELETE RESTRICT
);

CREATE INDEX idx_media_user ON media (id_user);
CREATE INDEX idx_media_cat ON media (id_cat);
CREATE INDEX idx_media_visibilite ON media (visibilite_media);
CREATE INDEX idx_media_date_ajout ON media (date_ajout);
CREATE INDEX idx_media_actifs ON media (date_ajout DESC) WHERE date_suppression IS NULL;
CREATE INDEX idx_media_corbeille ON media (id_user, date_suppression DESC) WHERE date_suppression IS NOT NULL;

-- 5. Tables filles (heritage XT, PK = FK ON DELETE CASCADE)
CREATE TABLE image (
    id_media    INTEGER NOT NULL,
    largeur_img INTEGER NOT NULL,
    hauteur_img INTEGER NOT NULL,
    CONSTRAINT pk_image PRIMARY KEY (id_media),
    CONSTRAINT fk_image_media FOREIGN KEY (id_media)
        REFERENCES media (id_media)
        ON DELETE CASCADE,
    CONSTRAINT ck_image_largeur CHECK (largeur_img > 0),
    CONSTRAINT ck_image_hauteur CHECK (hauteur_img > 0)
);

CREATE TABLE video (
    id_media         INTEGER     NOT NULL,
    duree_video      INTEGER     NOT NULL,
    resolution_video VARCHAR(30) NOT NULL,
    CONSTRAINT pk_video PRIMARY KEY (id_media),
    CONSTRAINT fk_video_media FOREIGN KEY (id_media)
        REFERENCES media (id_media)
        ON DELETE CASCADE,
    CONSTRAINT ck_video_duree CHECK (duree_video >= 0),
    CONSTRAINT ck_video_resolution_non_vide CHECK (BTRIM(resolution_video) <> '')
);

CREATE TABLE audio (
    id_media      INTEGER      NOT NULL,
    duree_audio   INTEGER      NOT NULL,
    artiste_audio VARCHAR(150),
    CONSTRAINT pk_audio PRIMARY KEY (id_media),
    CONSTRAINT fk_audio_media FOREIGN KEY (id_media)
        REFERENCES media (id_media)
        ON DELETE CASCADE,
    CONSTRAINT ck_audio_duree CHECK (duree_audio >= 0)
);

CREATE TABLE document (
    id_media INTEGER NOT NULL,
    nb_pages INTEGER NOT NULL,
    CONSTRAINT pk_document PRIMARY KEY (id_media),
    CONSTRAINT fk_document_media FOREIGN KEY (id_media)
        REFERENCES media (id_media)
        ON DELETE CASCADE,
    CONSTRAINT ck_document_nb_pages CHECK (nb_pages > 0)
);

-- 6. ETIQUETER (RG5)
CREATE TABLE etiqueter (
    id_media INTEGER NOT NULL,
    id_tag   INTEGER NOT NULL,
    CONSTRAINT pk_etiqueter PRIMARY KEY (id_media, id_tag),
    CONSTRAINT fk_etiqueter_media FOREIGN KEY (id_media)
        REFERENCES media (id_media)
        ON DELETE CASCADE,
    CONSTRAINT fk_etiqueter_tag FOREIGN KEY (id_tag)
        REFERENCES tag (id_tag)
        ON DELETE CASCADE
);

CREATE INDEX idx_etiqueter_tag ON etiqueter (id_tag);

-- 7. PLAYLIST (RG6 et RG13)
CREATE TABLE playlist (
    id_playlist   INTEGER      GENERATED ALWAYS AS IDENTITY,
    nom_playlist  VARCHAR(150) NOT NULL,
    date_creation DATE         NOT NULL DEFAULT CURRENT_DATE,
    id_user       INTEGER      NOT NULL,
    CONSTRAINT pk_playlist PRIMARY KEY (id_playlist),
    CONSTRAINT ck_playlist_nom_non_vide CHECK (BTRIM(nom_playlist) <> ''),
    CONSTRAINT fk_playlist_utilisateur FOREIGN KEY (id_user)
        REFERENCES utilisateur (id_user)
        ON DELETE CASCADE
);

CREATE INDEX idx_playlist_user ON playlist (id_user);

-- 8. CONTENIR (RG7 et RG8)
CREATE TABLE contenir (
    id_playlist INTEGER NOT NULL,
    id_media    INTEGER NOT NULL,
    position    INTEGER NOT NULL,
    CONSTRAINT pk_contenir PRIMARY KEY (id_playlist, id_media),
    CONSTRAINT fk_contenir_playlist FOREIGN KEY (id_playlist)
        REFERENCES playlist (id_playlist)
        ON DELETE CASCADE,
    CONSTRAINT fk_contenir_media FOREIGN KEY (id_media)
        REFERENCES media (id_media)
        ON DELETE CASCADE,
    CONSTRAINT ck_contenir_position_positive CHECK (position >= 1),
    CONSTRAINT uq_contenir_playlist_position UNIQUE (id_playlist, position)
        DEFERRABLE INITIALLY DEFERRED
);

CREATE INDEX idx_contenir_media ON contenir (id_media);

-- 9. PARTAGER (F9, RG9, RG13, RG14)
CREATE TABLE partager (
    id_user      INTEGER     NOT NULL,
    id_media     INTEGER     NOT NULL,
    date_partage TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT pk_partager PRIMARY KEY (id_user, id_media),
    CONSTRAINT fk_partager_utilisateur FOREIGN KEY (id_user)
        REFERENCES utilisateur (id_user)
        ON DELETE CASCADE,
    CONSTRAINT fk_partager_media FOREIGN KEY (id_media)
        REFERENCES media (id_media)
        ON DELETE CASCADE
);

CREATE INDEX idx_partager_media ON partager (id_media);

-- 10. FAVORISER (F8, RG11, RG13, RG15)
CREATE TABLE favoriser (
    id_user     INTEGER     NOT NULL,
    id_media    INTEGER     NOT NULL,
    date_favori TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT pk_favoriser PRIMARY KEY (id_user, id_media),
    CONSTRAINT fk_favoriser_utilisateur FOREIGN KEY (id_user)
        REFERENCES utilisateur (id_user)
        ON DELETE CASCADE,
    CONSTRAINT fk_favoriser_media FOREIGN KEY (id_media)
        REFERENCES media (id_media)
        ON DELETE CASCADE
);

CREATE INDEX idx_favoriser_media ON favoriser (id_media);

-- 11. CONSULTER (F11, RG13, RG16)
CREATE TABLE consulter (
    id_user      INTEGER     NOT NULL,
    id_media     INTEGER     NOT NULL,
    date_consult TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    nb_consult   INTEGER     NOT NULL DEFAULT 1,
    CONSTRAINT pk_consulter PRIMARY KEY (id_user, id_media),
    CONSTRAINT fk_consulter_utilisateur FOREIGN KEY (id_user)
        REFERENCES utilisateur (id_user)
        ON DELETE CASCADE,
    CONSTRAINT fk_consulter_media FOREIGN KEY (id_media)
        REFERENCES media (id_media)
        ON DELETE CASCADE,
    CONSTRAINT ck_consulter_nb_positif CHECK (nb_consult > 0)
);

CREATE INDEX idx_consulter_user_date ON consulter (id_user, date_consult DESC);
CREATE INDEX idx_consulter_media ON consulter (id_media);

-- 12. EVALUER (F12, RG10, RG13, RG17)
CREATE TABLE evaluer (
    id_user          INTEGER      NOT NULL,
    id_media         INTEGER      NOT NULL,
    note_eval        SMALLINT     NOT NULL,
    commentaire_eval VARCHAR(500),
    date_eval        TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT pk_evaluer PRIMARY KEY (id_user, id_media),
    CONSTRAINT fk_evaluer_utilisateur FOREIGN KEY (id_user)
        REFERENCES utilisateur (id_user)
        ON DELETE CASCADE,
    CONSTRAINT fk_evaluer_media FOREIGN KEY (id_media)
        REFERENCES media (id_media)
        ON DELETE CASCADE,
    CONSTRAINT ck_evaluer_note CHECK (note_eval BETWEEN 1 AND 5)
);

CREATE INDEX idx_evaluer_media ON evaluer (id_media);

-- 13. Trigger d'exclusivite (X) de l'heritage MEDIA
CREATE OR REPLACE FUNCTION fn_verifier_exclusivite_media()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
    v_conflit BOOLEAN := FALSE;
BEGIN
    PERFORM 1 FROM media WHERE id_media = NEW.id_media FOR UPDATE;

    IF TG_TABLE_NAME <> 'image' AND EXISTS (SELECT 1 FROM image WHERE id_media = NEW.id_media) THEN
        v_conflit := TRUE;
    ELSIF TG_TABLE_NAME <> 'video' AND EXISTS (SELECT 1 FROM video WHERE id_media = NEW.id_media) THEN
        v_conflit := TRUE;
    ELSIF TG_TABLE_NAME <> 'audio' AND EXISTS (SELECT 1 FROM audio WHERE id_media = NEW.id_media) THEN
        v_conflit := TRUE;
    ELSIF TG_TABLE_NAME <> 'document' AND EXISTS (SELECT 1 FROM document WHERE id_media = NEW.id_media) THEN
        v_conflit := TRUE;
    END IF;

    IF v_conflit THEN
        RAISE EXCEPTION 'Violation exclusivite XT : id_media=% appartient deja a un autre sous-type que %',
            NEW.id_media, TG_TABLE_NAME
            USING ERRCODE = '23514';
    END IF;

    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_image_exclusivite
    BEFORE INSERT OR UPDATE OF id_media ON image
    FOR EACH ROW EXECUTE FUNCTION fn_verifier_exclusivite_media();

CREATE TRIGGER trg_video_exclusivite
    BEFORE INSERT OR UPDATE OF id_media ON video
    FOR EACH ROW EXECUTE FUNCTION fn_verifier_exclusivite_media();

CREATE TRIGGER trg_audio_exclusivite
    BEFORE INSERT OR UPDATE OF id_media ON audio
    FOR EACH ROW EXECUTE FUNCTION fn_verifier_exclusivite_media();

CREATE TRIGGER trg_document_exclusivite
    BEFORE INSERT OR UPDATE OF id_media ON document
    FOR EACH ROW EXECUTE FUNCTION fn_verifier_exclusivite_media();

-- 14. Constraint triggers de totalite (T) verifies au COMMIT (RG3)
CREATE OR REPLACE FUNCTION fn_verifier_totalite_media_id(p_id_media INTEGER)
RETURNS VOID
LANGUAGE plpgsql
AS $$
DECLARE
    v_nb_sous_types INTEGER;
BEGIN
    IF NOT EXISTS (SELECT 1 FROM media WHERE id_media = p_id_media) THEN
        RETURN;
    END IF;

    SELECT
        (CASE WHEN EXISTS (SELECT 1 FROM image    WHERE id_media = p_id_media) THEN 1 ELSE 0 END) +
        (CASE WHEN EXISTS (SELECT 1 FROM video    WHERE id_media = p_id_media) THEN 1 ELSE 0 END) +
        (CASE WHEN EXISTS (SELECT 1 FROM audio    WHERE id_media = p_id_media) THEN 1 ELSE 0 END) +
        (CASE WHEN EXISTS (SELECT 1 FROM document WHERE id_media = p_id_media) THEN 1 ELSE 0 END)
    INTO v_nb_sous_types;

    IF v_nb_sous_types <> 1 THEN
        RAISE EXCEPTION 'Violation totalite/exclusivite XT (RG3) : id_media=% possede % sous-type(s) (attendu : 1)',
            p_id_media, v_nb_sous_types
            USING ERRCODE = '23514';
    END IF;
END;
$$;

CREATE OR REPLACE FUNCTION fn_trg_totalite_media()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF TG_TABLE_NAME = 'media' THEN
        PERFORM fn_verifier_totalite_media_id(NEW.id_media);
    ELSIF TG_OP = 'DELETE' THEN
        PERFORM fn_verifier_totalite_media_id(OLD.id_media);
    ELSIF TG_OP = 'UPDATE' AND OLD.id_media IS DISTINCT FROM NEW.id_media THEN
        PERFORM fn_verifier_totalite_media_id(OLD.id_media);
        PERFORM fn_verifier_totalite_media_id(NEW.id_media);
    ELSE
        PERFORM fn_verifier_totalite_media_id(NEW.id_media);
    END IF;

    RETURN NULL;
END;
$$;

CREATE CONSTRAINT TRIGGER ctrg_media_totalite
    AFTER INSERT ON media
    DEFERRABLE INITIALLY DEFERRED
    FOR EACH ROW EXECUTE FUNCTION fn_trg_totalite_media();

CREATE CONSTRAINT TRIGGER ctrg_image_totalite
    AFTER INSERT OR UPDATE OF id_media OR DELETE ON image
    DEFERRABLE INITIALLY DEFERRED
    FOR EACH ROW EXECUTE FUNCTION fn_trg_totalite_media();

CREATE CONSTRAINT TRIGGER ctrg_video_totalite
    AFTER INSERT OR UPDATE OF id_media OR DELETE ON video
    DEFERRABLE INITIALLY DEFERRED
    FOR EACH ROW EXECUTE FUNCTION fn_trg_totalite_media();

CREATE CONSTRAINT TRIGGER ctrg_audio_totalite
    AFTER INSERT OR UPDATE OF id_media OR DELETE ON audio
    DEFERRABLE INITIALLY DEFERRED
    FOR EACH ROW EXECUTE FUNCTION fn_trg_totalite_media();

CREATE CONSTRAINT TRIGGER ctrg_document_totalite
    AFTER INSERT OR UPDATE OF id_media OR DELETE ON document
    DEFERRABLE INITIALLY DEFERRED
    FOR EACH ROW EXECUTE FUNCTION fn_trg_totalite_media();

-- 15. Trigger anti-auto-partage (RG14 : un proprietaire ne se partage pas son propre media)
CREATE OR REPLACE FUNCTION fn_verifier_partage_non_proprietaire()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
    v_proprietaire INTEGER;
BEGIN
    SELECT id_user INTO v_proprietaire
    FROM media
    WHERE id_media = NEW.id_media;

    IF v_proprietaire IS NOT NULL AND v_proprietaire = NEW.id_user THEN
        RAISE EXCEPTION 'Violation RG14 : auto-partage interdit pour id_user=% et id_media=%',
            NEW.id_user, NEW.id_media
            USING ERRCODE = '23514';
    END IF;

    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_partager_non_proprietaire
    BEFORE INSERT OR UPDATE OF id_user, id_media ON partager
    FOR EACH ROW EXECUTE FUNCTION fn_verifier_partage_non_proprietaire();

COMMIT;
```

### 5.2 Condition SQL standard et requêtes critiques

**Prédicat SQL standard de visibilité d'un média actif (`RG9`, `RG11`, `RG14`, `RG18`)** :
Toute requête de lecture active (`media`, `search`, `playlist`, `favorites`, `history`, `reviews`, `stats`) applique obligatoirement cette clause (avec `?1 = currentUser.idUser`, `?2 = currentUser.roleUser.name()`, `?3 = currentUser.idUser`) :
```sql
m.date_suppression IS NULL AND (m.visibilite_media = 'PUBLIC' OR m.id_user = ? OR ? = 'ADMIN' OR EXISTS (SELECT 1 FROM partager pa WHERE pa.id_media = m.id_media AND pa.id_user = ?))
```

**Lecture dynamique d'une playlist (`RG6`, `RG7`, `RG9`, `RG11`, `RG14`, `RG18`)** :
```sql
SELECT m.id_media, m.titre_media, m.format_media, m.taille_media, m.date_ajout,
       m.visibilite_media, m.id_user, m.id_cat, c.position,
       i.largeur_img, i.hauteur_img,
       v.duree_video, v.resolution_video,
       a.duree_audio, a.artiste_audio,
       d.nb_pages
FROM contenir c
JOIN playlist p ON p.id_playlist = c.id_playlist
JOIN media m    ON m.id_media = c.id_media
LEFT JOIN image i    ON i.id_media = m.id_media
LEFT JOIN video v    ON v.id_media = m.id_media
LEFT JOIN audio a    ON a.id_media = m.id_media
LEFT JOIN document d ON d.id_media = m.id_media
WHERE c.id_playlist = ?
  AND p.id_user = ?
  AND m.date_suppression IS NULL AND (m.visibilite_media = 'PUBLIC' OR m.id_user = ? OR ? = 'ADMIN' OR EXISTS (SELECT 1 FROM partager pa WHERE pa.id_media = m.id_media AND pa.id_user = ?))
ORDER BY c.position ASC;
```

**Upsert atomique de consultation (`F11`, `RG16`)** :
```sql
INSERT INTO consulter (id_user, id_media, date_consult, nb_consult)
VALUES (?, ?, CURRENT_TIMESTAMP, 1)
ON CONFLICT (id_user, id_media)
DO UPDATE SET
    date_consult = CURRENT_TIMESTAMP,
    nb_consult = consulter.nb_consult + 1;
```

**Indicateurs `F10` filtrés sur médias actifs consultables (`RG9`, `RG14`, `RG18`)** :
Un `MEMBRE` ne voit jamais le volume, le nombre ni le classement des médias `PRIVE` auxquels il n'a pas accès ; `ADMIN` voit l'agrégat sur tous les médias actifs.
```sql
SELECT c.nom_cat, COUNT(m.id_media) AS nb_medias, COALESCE(SUM(m.taille_media), 0) AS volume_octets
FROM categorie c
LEFT JOIN media m ON m.id_cat = c.id_cat
  AND m.date_suppression IS NULL AND (m.visibilite_media = 'PUBLIC' OR m.id_user = ? OR ? = 'ADMIN' OR EXISTS (SELECT 1 FROM partager pa WHERE pa.id_media = m.id_media AND pa.id_user = ?))
GROUP BY c.id_cat, c.nom_cat
ORDER BY nb_medias DESC, c.nom_cat ASC;
```

**Corbeille (`F13`, `RG10`, `RG18`)** :
- Mise en corbeille : `UPDATE media SET date_suppression = CURRENT_TIMESTAMP WHERE id_media = ? AND date_suppression IS NULL AND (id_user = ? OR ? = 'ADMIN');`
- Restauration : `UPDATE media SET date_suppression = NULL WHERE id_media = ? AND date_suppression IS NOT NULL AND (id_user = ? OR ? = 'ADMIN');`
- Suppression définitive : `DELETE FROM media WHERE id_media = ? AND date_suppression IS NOT NULL AND (id_user = ? OR ? = 'ADMIN');` (suivie de la purge fichier post-commit).

---

## 6. Architecture Modulaire à Isolation des Pannes (`RG20`)

### 6.1 Diagramme d'architecture (`core/` + `modules/*`)

```mermaid
flowchart TB
    subgraph CORE["Micro-noyau : fr.groupe12.mediamanager.core"]
        MF["MainFrame (CardLayout / onglets)"]
        SMP["SafeModulePanel (Error Boundary Swing)"]
        REG["ModuleRegistry + FeatureModule"]
        FF["FeatureFlags (app.properties)"]
        BUS["AppEventBus (try/catch par abonne)"]
        DB["core.db (DatabaseConnection)"]
        SEC["core.security (PasswordUtil, SessionContext)"]
        STG["core.storage (StorageManager)"]
        MOD["core.model + core.contract (MediaWritePort)"]
    end

    subgraph LOTA["Lot A"]
        MA["modules.auth (F1)"]
        MB["modules.adminusers (F2)"]
        MC["modules.sharing (F9)"]
    end

    subgraph LOTB["Lot B"]
        MD["modules.media (F3)"]
        ME["modules.smartimport (F14, PDFBox)"]
        MF3["modules.trash (F13)"]
    end

    subgraph LOTC["Lot C"]
        MG["modules.categories (F4)"]
        MH["modules.tags (F5)"]
        MI["modules.reviews (F12)"]
        MJ["modules.stats (F10)"]
    end

    subgraph LOTD["Lot D"]
        MK["modules.playlist (F6)"]
        ML["modules.favorites (F8)"]
        MM["modules.history (F11)"]
        MN["modules.search (F7)"]
    end

    PG[("PostgreSQL 14+ (15 tables, Triggers XT)")]
    FS[("Stockage local (./storage/type/)")]

    FF --> REG
    REG --> MF
    MF --> SMP
    SMP --> LOTA & LOTB & LOTC & LOTD
    LOTA & LOTB & LOTC & LOTD --> BUS
    LOTA & LOTB & LOTC & LOTD --> DB
    LOTA & LOTB & LOTC & LOTD --> SEC
    LOTA & LOTB & LOTC & LOTD --> MOD
    LOTB --> STG
    DB --> PG
    STG --> FS
```

### 6.2 Composants du micro-noyau `core`
1. **`core.db.DatabaseConnection`** : charge `db.properties` (ou variables d'environnement `DB_URL`, `DB_USER`, `DB_PASSWORD`, prioritaires) et fournit `getConnection()`.
2. **`core.security.PasswordUtil` & `SessionContext`** : hachage/vérification `jBCrypt` (coût `12`) et état mémoire de l'utilisateur connecté (`getCurrentUser()`, `isAdmin()`, `clear()`).
3. **`core.storage.StorageManager`** : gestion portable `./storage/<type>/<uuid>_<nom>`, confinement anti-Path Traversal, liste blanche d'extensions, aperçu `ImageIO`, ouverture `Desktop.getDesktop().open`, suppression post-commit.
4. **`core.model`** : POJO partagés (`RoleUser`, `VisibiliteMedia`, `TypeMedia`, `Utilisateur`, `Media` abstraite, `ImageMedia`, `VideoMedia`, `AudioMedia`, `DocumentMedia`, `Categorie`, `Tag`, `Playlist`, `Partage`, `Favori`, `Consultation`, `Evaluation`, `PlaylistItem`, `SearchCriteria`, `MediaDraft`).
5. **`core.contract.MediaWritePort`** : contrat étroit implémenté et enregistré par `modules.media` au démarrage pour permettre à `modules.smartimport` (`F14`) de créer un média sans importer `modules.media` ni dupliquer la transaction SQL `media + sous-type`.
6. **`core.exception`** : `BusinessException`, `UnauthorizedException`, `ValidationException` partagées.
7. **`core.module.FeatureModule`, `ModuleRegistry`, `FeatureFlags`** :
   - Contrat d'enregistrement :
     ```java
     public interface FeatureModule {
         String getId();
         String getTitle();
         boolean isRequired();
         boolean isAccessibleBy(RoleUser role);
         JPanel createPanel();
     }
     ```
   - `FeatureFlags` lit `./app.properties` (défaut `true` si clé absente). Un module dont `isRequired() == true` (`auth`, `media`) reste toujours actif même si le fichier indique `false`.
   - `ModuleRegistry` instancie uniquement les modules activés et accessibles au rôle courant.
8. **`core.ui.MainFrame` & `SafeModulePanel`** :
   - Chaque onglet est encapsulé dans un **`SafeModulePanel`** (*Error Boundary Swing*).
   - `SafeModulePanel` capture toute `RuntimeException` (et `Throwable` non critique) survenue lors de `createPanel()` ou dans une tâche `SwingWorker` exécutée via un helper dédié `runAsync(...)`.
   - En cas d'échec, le panneau fautif journalise l'erreur et affiche localement un écran de repli sobre avec le message utilisateur et un bouton **« Réinitialiser le module »** (qui reconstruit uniquement ce panneau via `module.createPanel()`). `MainFrame` et tous les autres onglets restent 100 % utilisables.
9. **`core.event.AppEventBus`** :
   - Bus publication/abonnement interne synchrone léger en mémoire (sans framework externe).
   - Chaque appel à un abonné est enveloppé dans un bloc `try { listener.accept(event); } catch (Exception ex) { logWarning(...); }` afin qu'une panne dans `history` (`F11`) ou `stats` (`F10`) ne fasse jamais échouer une opération dans `media` (`F3`).
   - Événements principaux : `MediaCreatedEvent`, `MediaUpdatedEvent`, `MediaOpenedEvent`, `MediaSelectedEvent`, `MediaTrashedEvent`, `MediaRestoredEvent`, `MediaDeletedEvent`, `ReviewChangedEvent`, `SessionChangedEvent`.

### 6.3 Règle stricte d'indépendance des modules
- Chaque package `fr.groupe12.mediamanager.modules.<nom>` contient ses propres sous-packages `dao`, `service`, `controller`, `view`.
- **Interdiction absolue** d'un import `fr.groupe12.mediamanager.modules.<X> -> fr.groupe12.mediamanager.modules.<Y>` (`X != Y`).
- Cette frontière est vérifiée automatiquement par un test JUnit de conformité architecturale (scan des fichiers `.java` sous `src/main/java/.../modules/`, zéro dépendance externe requise).

### 6.4 Séquence : ouverture d'un média avec isolation d'une panne dans `history` (`F3`, `F11`, `RG16`, `RG20`)

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant M as modules.media
    participant STG as core.storage
    participant BUS as core.event.AppEventBus
    participant H as modules.history (F11)
    participant DB as PostgreSQL

    U->>M: Clique "Ouvrir" sur un media actif consultable
    M->>DB: Verifie predicat visibilite active (RG9, RG14, RG18)
    M->>STG: openOrPreview(chemin_media)
    M->>BUS: publish(MediaOpenedEvent(idUser, idMedia))
    BUS->>H: onMediaOpened(event) [enveloppe try/catch]
    H->>DB: INSERT ... ON CONFLICT DO UPDATE (consulter)
    alt Panne SQL ou RuntimeException dans history
        H--xBUS: Exception capturee et journalisee
        BUS-->>M: Retour normal sans propagation
    else Succes
        H-->>BUS: Historique mis a jour (nb_consult + 1)
    end
    M-->>U: Media affiche / ouvert sans interruption
```

### 6.5 Diagrammes UML complets (Cas d'utilisation, Classes, Séquences clés et Déploiement)

#### 6.5.1 Diagramme de cas d'utilisation UML (`Membre`, `Administrateur`, `F1` à `F14`)

```mermaid
flowchart LR
    M["Acteur : Membre"]
    A["Acteur : Administrateur"]
    S["Serveur SMTP TLS"]

    subgraph SYS["Application de gestion de contenu multimédia (Groupe 12)"]
        UC1(["F1 : S'inscrire, vérifier e-mail, se connecter, profil"])
        UC1_OTP(["Vérifier code OTP e-mail"])
        UC2(["F2 : Gérer comptes et rôles"])
        UC3(["F3 : Ajouter, consulter, modifier, supprimer média"])
        UC4(["F4 : Gérer catégories"])
        UC5(["F5 : Gérer tags sur média"])
        UC6(["F6 : Gérer playlists ordonnées"])
        UC7(["F7 : Recherche multicritère"])
        UC8(["F8 : Favoris personnels"])
        UC9(["F9 : Partage ciblé média privé"])
        UC10(["F10 : Tableau de bord statistiques"])
        UC11(["F11 : Historique personnel"])
        UC12(["F12 : Évaluations et modération"])
        UC13(["F13 : Corbeille et restauration"])
        UC14(["F14 : Import assisté Drag and Drop"])
    end

    A -. "hérite de" .-> M

    M --- UC1
    M --- UC3
    M --- UC5
    M --- UC6
    M --- UC7
    M --- UC8
    M --- UC9
    M --- UC10
    M --- UC11
    M --- UC12
    M --- UC13
    M --- UC14

    A --- UC2
    A --- UC4

    UC1 -. "include" .-> UC1_OTP
    UC1_OTP --- S
    UC14 -. "extend" .-> UC3
    UC12 -. "modération" .-> A
```

#### 6.5.2 Diagramme de classes UML (modèle métier, micro-noyau `core` et authentification sécurisée)

```mermaid
classDiagram
    class RoleUser {
        <<enumeration>>
        ADMIN
        MEMBRE
    }
    class VisibiliteMedia {
        <<enumeration>>
        PUBLIC
        PRIVE
    }
    class TypeMedia {
        <<enumeration>>
        IMAGE
        VIDEO
        AUDIO
        DOCUMENT
    }
    class TypeVerification {
        <<enumeration>>
        INSCRIPTION
        RESET_MDP
    }

    class Utilisateur {
        -int idUser
        -String nomUser
        -String emailUser
        -String mdpUserHash
        -RoleUser roleUser
        -boolean emailVerifie
        -int echecsConnexion
        -OffsetDateTime verrouilleJusqua
        +isAdmin() boolean
        +estVerrouille(now) boolean
    }

    class VerificationCompte {
        -int idVerif
        -int idUser
        -String codeHashSha256
        -TypeVerification typeVerif
        -OffsetDateTime dateExpiration
        -int nbTentatives
        -boolean utilise
        -OffsetDateTime dateEnvoi
        +estValide(now) boolean
    }

    class Media {
        <<abstract>>
        -int idMedia
        -String titreMedia
        -String descMedia
        -String cheminMedia
        -String formatMedia
        -long tailleMedia
        -OffsetDateTime dateAjout
        -VisibiliteMedia visibiliteMedia
        -OffsetDateTime dateSuppression
        -int idUser
        -int idCat
        +getTypeMedia()* TypeMedia
        +estEnCorbeille() boolean
    }
    class ImageMedia {
        -int largeurImg
        -int hauteurImg
        +getTypeMedia() TypeMedia
    }
    class VideoMedia {
        -int dureeVideo
        -String resolutionVideo
        +getTypeMedia() TypeMedia
    }
    class AudioMedia {
        -int dureeAudio
        -String artisteAudio
        +getTypeMedia() TypeMedia
    }
    class DocumentMedia {
        -int nbPages
        +getTypeMedia() TypeMedia
    }

    class Categorie {
        -int idCat
        -String nomCat
    }
    class Tag {
        -int idTag
        -String libelleTag
    }
    class Playlist {
        -int idPlaylist
        -String nomPlaylist
        -LocalDate dateCreation
        -int idUser
    }
    class PlaylistItem {
        -Media media
        -int position
    }

    class FeatureModule {
        <<interface>>
        +getId() String
        +getTitle() String
        +isRequired() boolean
        +isAccessibleBy(role) boolean
        +createPanel() JPanel
    }
    class ModuleRegistry {
        -List~FeatureModule~ modules
        +register(module) void
        +getActiveModules(role) List~FeatureModule~
    }
    class FeatureFlags {
        +isEnabled(moduleId) boolean
    }
    class SafeModulePanel {
        +runAsync(task, onSuccess) void
        +showFallbackError(err) void
        +resetModule() void
    }
    class AppEventBus {
        +subscribe(type, listener) void
        +publish(event) void
    }
    class MediaWritePort {
        <<interface>>
        +creerMediaTransactionnel(media, fichier) Media
    }

    class AuthService {
        +inscrire(nom, email, mdp) void
        +validerOtp(email, code) void
        +connecter(email, mdp) Utilisateur
        +reinitialiserMdp(email, code, nouveauMdp) void
    }
    class OtpService {
        +genererCode6Chiffres() String
        +hasherSha256(code) String
        +comparerTempsConstant(a, b) boolean
    }
    class EmailSender {
        +envoyerCodeOtp(destinataire, code, type) void
    }

    Media <|-- ImageMedia
    Media <|-- VideoMedia
    Media <|-- AudioMedia
    Media <|-- DocumentMedia

    Utilisateur "1" --> "0..*" VerificationCompte : verifie
    Utilisateur "1" --> "0..*" Media : ajoute
    Utilisateur "1" --> "0..*" Playlist : cree
    Media "0..*" --> "1" Categorie : classe
    Media "0..*" -- "0..*" Tag : etiquete
    Playlist "1" *-- "0..*" PlaylistItem : contient
    PlaylistItem "1" --> "1" Media : reference

    Utilisateur --> RoleUser
    Media --> VisibiliteMedia
    Media ..> TypeMedia
    VerificationCompte --> TypeVerification

    ModuleRegistry o-- FeatureModule
    ModuleRegistry --> FeatureFlags
    SafeModulePanel ..> FeatureModule : encapsule
    AuthService --> OtpService
    AuthService --> EmailSender
    AuthService --> Utilisateur
    AuthService --> VerificationCompte
```

#### 6.5.3 Séquence UML : inscription en ligne sécurisée avec OTP SMTP TLS (`F1`, `RG1`, `RG21`)

```mermaid
sequenceDiagram
    actor U as Visiteur
    participant V as RegisterView
    participant A as AuthService
    participant P as PasswordPolicy / BCrypt
    participant O as OtpService (SecureRandom/SHA-256)
    participant DB as PostgreSQL
    participant M as EmailSender (SMTP STARTTLS)

    U->>V: Saisit nom, email, mot de passe fort
    V->>A: inscrire(nom, email, mdp)
    A->>A: Normalise email (lowercase + trim)
    A->>P: Verifie complexite (10+ car., maj/min/chiffre/special)
    P-->>A: Valide + hash BCrypt (cout 12)
    A->>DB: Verifie unicite email + cooldown 60s (anti-spam)
    A->>O: genererCode6Chiffres() + hasherSha256(code)
    O-->>A: codeClair (RAM) + codeHash (hex 64)
    A->>DB: Transaction : INSERT utilisateur (email_verifie=FALSE, role=MEMBRE) + INSERT verification_compte (exp=+15min)
    A->>M: envoyerCodeOtp(email, codeClair, INSCRIPTION) [TLS verifie]
    M-->>U: Courriel avec code a 6 chiffres
    A-->>V: Message generique anti-enumeration
    U->>V: Saisit le code recu
    V->>A: validerOtp(email, codeSaisi)
    A->>DB: Lit dernier OTP non utilise et non expire
    A->>O: comparerTempsConstant(hashSaisi, codeHash)
    alt Code exact (<= 5 essais)
        A->>DB: Transaction : utilise=TRUE + email_verifie=TRUE
        A-->>V: Compte active, connexion autorisee
    else Code invalide
        A->>DB: Incremente nb_tentatives (invalide a 5)
        A-->>V: Erreur generique securisee
    end
```

#### 6.5.4 Séquence UML : ajout transactionnel d'un média avec import assisté (`F3`, `F14`, `RG3`, `RG19`)

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant SI as modules.smartimport
    participant EX as PdfBox / ImageIO
    participant MW as MediaWritePort (modules.media)
    participant STG as core.storage.StorageManager
    participant DB as PostgreSQL

    U->>SI: Depose un fichier (Drag and Drop)
    SI->>EX: extraitMetadonnees(fichier) [try/catch isole]
    EX-->>SI: Titre, format, taille, dimensions ou nb_pages (fallback manuel)
    U->>SI: Ajuste categorie, visibilite (defaut PRIVE) et valide
    SI->>MW: creerMediaTransactionnel(media, fichier)
    MW->>STG: copyToRelativeStorage(type, fichier) -> chemin_media
    MW->>DB: BEGIN
    MW->>DB: INSERT INTO media (...) RETURNING id_media
    MW->>DB: INSERT INTO image|video|audio|document (id_media, ...)
    alt Succes COMMIT (trigger XT = 1)
        MW->>DB: COMMIT
        MW-->>SI: Media cree
    else Erreur SQL ou IO
        MW->>DB: ROLLBACK
        MW->>STG: deleteQuietly(chemin_media)
        MW-->>SI: Exception traduite sans stacktrace
    end
```

#### 6.5.5 Séquence UML : partage ciblé et révocation immédiate (`F9`, `RG9`, `RG11`, `RG14`)

```mermaid
sequenceDiagram
    actor A as Proprietaire (Membre A)
    actor B as Destinataire (Membre B)
    participant SH as modules.sharing
    participant DB as PostgreSQL
    participant PL as modules.playlist / favorites

    A->>SH: Partager media PRIVE (id_media) avec B
    SH->>DB: Verifie propriete (A) + actif + PRIVE + B != A
    SH->>DB: INSERT INTO partager (id_user=B, id_media)
    B->>PL: Consulte ses playlists ou favoris / recherche
    PL->>DB: SELECT ... WHERE date_suppression IS NULL AND (PUBLIC OR proprietaire OR ADMIN OR EXISTS partager)
    DB-->>PL: Media visible pour B (lecture seule)
    A->>SH: Revoquer le partage avec B
    SH->>DB: DELETE FROM partager WHERE id_user=B AND id_media=?
    B->>PL: Rafraichit sa playlist / ses favoris
    PL->>DB: Meme predicat SQL dynamique
    DB-->>PL: Media masque immediatement pour B
```

#### 6.5.6 Diagramme de déploiement UML (Option 3 hybride sécurisée + cible API future)

```mermaid
flowchart TB
    subgraph CLIENT["Poste Utilisateur (Windows / macOS / Linux)"]
        JVM["JRE 17 / 21"]
        APP["Application Java Swing + FlatLaf (core + 14 modules)"]
        CFG["db.properties & smtp.properties locaux (ignores par Git)"]
        FS[("Stockage local ./storage/<type>/")]
    end

    subgraph MAIL["Service Messagerie Externe"]
        SMTP["Serveur SMTP TLS (STARTTLS 587 / SMTPS 465 - ex. Mailtrap sandbox / Gmail App Password)"]
    end

    subgraph DATA["Serveur Base de Donnees"]
        PG[("PostgreSQL 14+ (16 tables, Triggers XT, OTP SHA-256)")]
    end

    subgraph FUTURE["Cible Production (hors L2)"]
        API["API REST HTTPS (Spring Boot) portant les secrets DB et SMTP"]
    end

    JVM --> APP
    APP --> CFG
    APP -- "Lecture/Ecriture flux" --> FS
    APP -- "SMTP TLS + checkserveridentity" --> SMTP
    APP -- "JDBC SSL (sslmode=require si distant)" --> PG
    APP -. "Cible si diffusion publique" .-> API
    API -. "Secrets cote serveur uniquement" .-> PG
```

### 6.6 Exécution EDT et traduction `SQLSTATE`
Toutes les opérations JDBC, hachage BCrypt, lectures PDFBox/ImageIO et copies disque s'exécutent hors de l'EDT via `SafeModulePanel.runAsync(...)` (`SwingWorker`). Les codes `SQLSTATE` sont traduits en exceptions métier sans jamais exposer de stacktrace :
- `23505` : `ValidationException` (doublon e-mail, catégorie, tag, playlist/média, position, partage, favori, évaluation).
- `23503` : `BusinessException` (`RG12` catégorie non vide incluant corbeille, ou référence absente).
- `23514` : `ValidationException` (triggers XT `RG3`, auto-partage `RG14`, note hors 1..5 `RG17`, `nb_consult <= 0`, taille `<= 0`).
- `08001` / `08006` : `BusinessException` (base PostgreSQL indisponible).

---

<div style="page-break-before: always;"></div>

## 7. Arborescence Maven cible et configuration locale

### 7.1 Arborescence cible (`core/` + `modules/*`)

```text
projet_java_G12/
├── pom.xml
├── README.md
├── CONTRIBUTING.md
├── .gitignore
├── app.properties.example         (drapeaux FeatureFlags sans secret)
├── docs/
│   ├── ENONCE_MCD_DICTIONNAIRE.md
│   └── CDC.md
├── sql/
│   ├── 01_schema.sql
│   └── 02_seed_dev.sql
├── storage/
│   └── .gitkeep
└── src/
    ├── main/
    │   ├── java/fr/groupe12/mediamanager/
    │   │   ├── App.java
    │   │   ├── core/
    │   │   │   ├── contract/      (MediaWritePort)
    │   │   │   ├── db/            (DatabaseConnection)
    │   │   │   ├── event/         (AppEventBus, *Event)
    │   │   │   ├── exception/     (BusinessException, UnauthorizedException, ValidationException)
    │   │   │   ├── model/         (POJO domaine, enums, DTO)
    │   │   │   ├── module/        (FeatureModule, ModuleRegistry, FeatureFlags)
    │   │   │   ├── security/      (PasswordUtil, SessionContext)
    │   │   │   ├── storage/       (StorageManager)
    │   │   │   └── ui/            (MainFrame, SafeModulePanel)
    │   │   └── modules/
    │   │       ├── auth/          (Lot A, F1 : dao, service, controller, view)
    │   │       ├── adminusers/    (Lot A, F2 : dao, service, controller, view)
    │   │       ├── sharing/       (Lot A, F9 : dao, service, controller, view)
    │   │       ├── media/         (Lot B, F3 : dao, service, controller, view)
    │   │       ├── smartimport/   (Lot B, F14 : extractor, service, controller, view)
    │   │       ├── trash/         (Lot B, F13 : dao, service, controller, view)
    │   │       ├── categories/    (Lot C, F4 : dao, service, controller, view)
    │   │       ├── tags/          (Lot C, F5 : dao, service, controller, view)
    │   │       ├── reviews/       (Lot C, F12 : dao, service, controller, view)
    │   │       ├── stats/         (Lot C, F10 : dao, service, controller, view)
    │   │       ├── playlist/      (Lot D, F6 : dao, service, controller, view)
    │   │       ├── favorites/     (Lot D, F8 : dao, service, controller, view)
    │   │       ├── history/       (Lot D, F11 : dao, service, controller, view)
    │   │       └── search/        (Lot D, F7 : dao, service, controller, view)
    │   └── resources/
    │       └── db.properties.example
    └── test/
        └── java/fr/groupe12/mediamanager/
            ├── architecture/      (test isolation inter-modules)
            ├── core/
            └── modules/
```

### 7.2 Fichiers de configuration (`db.properties.example` et `app.properties.example`)

`src/main/resources/db.properties.example` (copié en `./db.properties` ignoré par Git) :
```properties
db.url=jdbc:postgresql://localhost:5432/projet_java_g12
db.user=postgres
db.password=CHANGE_ME
storage.root=./storage
storage.maxFileSizeBytes=524288000
```

`app.properties.example` (activation/désactivation des modules optionnels sans recompilation) :
```properties
# Les modules obligatoires (auth, media) restent toujours actifs
module.adminusers.enabled=true
module.sharing.enabled=true
module.smartimport.enabled=true
module.trash.enabled=true
module.categories.enabled=true
module.tags.enabled=true
module.reviews.enabled=true
module.stats.enabled=true
module.playlist.enabled=true
module.favorites.enabled=true
module.history.enabled=true
module.search.enabled=true
```

`smtp.properties.example` (envoi réel des codes OTP via `STARTTLS`/`SMTPS`, copié en `./smtp.properties` ignoré par Git ; recommandé en démo : sandbox **Mailtrap** ou mot de passe d'application dédié) :
```properties
smtp.host=sandbox.smtp.mailtrap.io
smtp.port=587
smtp.auth=true
smtp.starttls.enable=true
smtp.starttls.required=true
smtp.ssl.checkserveridentity=true
smtp.username=CHANGE_ME
smtp.password=CHANGE_ME
smtp.from=no-reply@mediamanager-g12.local
otp.expirationMinutes=15
otp.maxAttempts=5
otp.resendCooldownSeconds=60
```

### 7.3 Dépendances Maven (`pom.xml` cible, JDK 17+)
```xml
<properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>

<dependencies>
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <version>42.7.15</version>
    </dependency>
    <dependency>
        <groupId>com.formdev</groupId>
        <artifactId>flatlaf</artifactId>
        <version>3.8</version>
    </dependency>
    <dependency>
        <groupId>org.mindrot</groupId>
        <artifactId>jbcrypt</artifactId>
        <version>0.4</version>
    </dependency>
    <dependency>
        <groupId>org.apache.pdfbox</groupId>
        <artifactId>pdfbox</artifactId>
        <version>3.0.7</version>
    </dependency>
    <dependency>
        <groupId>org.eclipse.angus</groupId>
        <artifactId>angus-mail</artifactId>
        <version>2.0.5</version>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>6.1.3</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```
Note : `maven-surefire-plugin >= 3.0.0` (recommandé `3.5.2`) est requis pour JUnit Jupiter 6.x.

---

## 8. Gestion physique des fichiers et import assisté (`F14`)

- **Organisation** : `./storage/<type>/<uuid>_<nom_assaini>` (chemin relatif avec `/` stocké dans `chemin_media`).
- **Confinement anti-Path Traversal** : normalisation absolue et contrôle `resolved.startsWith(storageRootNormalized)` avant toute opération disque.
- **Extensions autorisées (`format_media`)** :
  - `IMAGE` : `jpg`, `jpeg`, `png`, `gif`, `bmp`, `webp`
  - `VIDEO` : `mp4`, `mkv`, `avi`, `mov`, `webm`
  - `AUDIO` : `mp3`, `wav`, `flac`, `ogg`, `m4a`, `aac`
  - `DOCUMENT` : `pdf`, `txt`, `md`, `odt`, `docx`, `xlsx`, `pptx`, `csv`
- **Taille max** : `500 Mo` par défaut (`storage.maxFileSizeBytes`), copie par flux (`Files.copy`).
- **Aperçu et ouverture** : redimensionnement proportionnel Swing via `ImageIO` pour `IMAGE` (hors EDT), `Desktop.getDesktop().open(file)` pour `VIDEO`, `AUDIO`, `DOCUMENT`.
- **Import assisté (`F14`, `RG19`)** :
  - Zone glisser-déposer (`TransferHandler`) et bouton sélecteur `JFileChooser`.
  - Pré-remplissage éditable : titre initial (nom du fichier sans extension), extension normalisée, taille en octets, type déduit par liste blanche.
  - Dimensions `IMAGE` via `ImageIO.read(...)` (fallback manuel si format non décodé nativement, ex. `webp`).
  - Nombre de pages `PDF` via `org.apache.pdfbox.Loader.loadPDF(file)` dans `try-with-resources` et `try/catch` isolé (fallback manuel avec message non bloquant si PDF chiffré, corrompu ou trop volumineux).
  - Enregistrement via `core.contract.MediaWritePort` (transaction `media` + sous-type + nettoyage fichier si rollback).
- **Cohérence corbeille / disque (`F13`, `RG18`, `RG13`)** :
  - Mise en corbeille : **le fichier physique est conservé** pour permettre la restauration immédiate.
  - Suppression définitive depuis la corbeille ou suppression de compte (`RG13`) : `DELETE` SQL validé (`commit()`), puis suppression disque (`best-effort` journalisé si un fichier est verrouillé sous Windows).

---

## 9. IHM Swing (FlatLaf), navigation et 5 états d'écran

- Thème : `FlatLightLaf.setup()` au démarrage (`App.java`).
- Hors connexion : `CardLayout` sur `LoginView` / `RegisterView` (`modules.auth`).
- Connecté : `MainFrame` charge dynamiquement les onglets depuis `ModuleRegistry`, chacun enveloppé dans `SafeModulePanel`.
- Chaque vue gère explicitement 5 états : **Chargement**, **Vide**, **Succès**, **Erreur** (messages traduits sans stacktrace), **Accès refusé** (et en supplément l'état **Module isolé / Repli** géré par `SafeModulePanel` selon `RG20`).

---

## 10. Veille GitHub-First et audit des licences SPDX

Vérification effectuée le 2026-12-29 via `scout.mjs` et Maven Central :

| Dépendance Maven | Version | Dépôt GitHub | Activité & étoiles | Licence SPDX | Verdict | Rôle |
|---|---|---|---|---|---|---|
| `org.postgresql:postgresql` | `42.7.15` | `pgjdbc/pgjdbc` | Actif (3 j), 1 755 | `BSD-2-Clause` | `SAFE_COMMERCIAL` | Pilote JDBC PostgreSQL. |
| `com.formdev:flatlaf` | `3.8` | `JFormDesigner/FlatLaf` | Actif (0 j), 4 341 | `Apache-2.0` | `SAFE_COMMERCIAL` | Look and Feel Swing moderne. |
| `org.mindrot:jbcrypt` | `0.4` | `jeremyh/jBCrypt` | Ancien (2 227 j), 599 | `ISC` (Maven Central) | `SAFE_COMMERCIAL` sous réserve | Hachage BCrypt (`hashpw`, `checkpw`). Note : miroir GitHub remonte `NOASSERTION` via parseur Licensee ; alternative maintenue : `at.favre.lib:bcrypt` (`Apache-2.0`). |
| `org.apache.pdfbox:pdfbox` | `3.0.7` | `apache/pdfbox` | Actif (0 j), 3 151 | `Apache-2.0` | `SAFE_COMMERCIAL` | Lecture optionnelle du nombre de pages PDF (`F14`, JDK 8+). |
| `org.eclipse.angus:angus-mail` | `2.0.5` | `eclipse-ee4j/angus-mail` | Maintenu (Eclipse Foundation) | `EDL-1.0` / `EPL-2.0` | `SAFE_COMMERCIAL` | Implémentation officielle Jakarta Mail pour envoi SMTP TLS (`STARTTLS`/`SMTPS`, vérification OTP `RG21`). |
| `org.junit.jupiter:junit-jupiter` | `6.1.3` (`test`) | `junit-team/junit-framework` | Actif (1 j), 7 074 | `EPL-2.0` | `CONDITIONAL_REVIEW` | Tests unitaires/DAO/architecture (portée `test`, JDK 17+). |

---

## 11. Décisions d'architecture (ADR synthétiques)

- **ADR-001 (Héritage 1+4 + triggers XT)** : fidélité stricte au MCD sans colonne `type_media` hors dictionnaire, intégrité `RG3` assurée par triggers `BEFORE` (exclusivité + `FOR UPDATE`) et `CONSTRAINT TRIGGER DEFERRABLE` (totalité).
- **ADR-002 (Architecture Modulaire `core/` + `modules/*`, `RG20`)** : micro-noyau minimal, `FeatureModule`, `FeatureFlags`, `SafeModulePanel` et `AppEventBus` pour confiner les erreurs et découpler le travail parallèle des 4 lots A, B, C, D sans dépendre d'OSGi ou Spring.
- **ADR-003 (Port étroit `MediaWritePort` dans `core.contract`)** : permet à `modules.smartimport` (`F14`) de créer un média sans dupliquer la transaction SQL ni créer de dépendance directe vers `modules.media`.
- **ADR-004 (Corbeille par `date_suppression` logique)** : préserve l'intégralité des associations (tags, playlists, favoris, partages, évaluations, historique) lors d'une restauration (`RG18`), et garantit `RG12` automatiquement sur la clé étrangère `media.id_cat`.
- **ADR-005 (PDFBox 3.0.7 tolérant aux pannes pour `F14`)** : réutilisation d'une bibliothèque mature `Apache-2.0` plutôt qu'un parseur PDF maison fragile, encapsulée avec repli sur saisie manuelle (`RG19`).
- **ADR-006 (Option 3 hybride : Desktop Swing + Vérification e-mail SMTP TLS, `RG21`)** : conserve la simplicité pédagogique de Java Swing/JDBC tout en offrant une vraie inscription en ligne vérifiée (OTP `SecureRandom` stocké en SHA-256, anti-brute-force, anti-énumération) via `angus-mail` (`STARTTLS`/`SMTPS`). Pour un déploiement grand public au-delà du cadre académique, une API REST intermédiaire devra porter les identifiants PostgreSQL et SMTP côté serveur.

---

## 12. Sécurité (`STRIDE` / OWASP / JDBC) et exigences non fonctionnelles

| Menace | Gravité | Contre-mesure exigée |
|---|---|---|
| Injection SQL | Critique | 100 % `PreparedStatement`, `enum` fermée pour `type`/`ORDER BY`, échappement des jokers `ILIKE`. |
| Mots de passe / Auth | Critique | `jBCrypt` coût 12, aucune journalisation de secret, rôle forcé à `MEMBRE` à l'inscription (`F1`). |
| IDOR et fuite de médias privés/corbeille | Critique | Prédicat SQL canonique `date_suppression IS NULL AND (PUBLIC OR proprietaire OR ADMIN OR partage)` sur `media`, `search`, `playlist`, `favorites`, `history`, `reviews` **et `stats` (`F10`)**. `p.id_user = ?` sur playlists (`RG6`), `c.id_user = ?` sur historique (`RG16`). |
| Élévation de privilèges | Critique | Contrôles `requireAdmin()` côté `service` sur `F2`, `F4`, modération `F12`. Auto-partage interdit par trigger + service (`RG14`). |
| Path Traversal & PDF piégé | Élevée | Assainissement + `resolved.startsWith(storageRootNormalized)`, liste blanche d'extensions, PDFBox isolé dans `try/catch` avec taille max (500 Mo configurable, pas d'allocation mémoire non bornée). |
| Fuite de secrets / erreurs internes | Élevée | `db.properties`, `app.properties` local et `storage/` ignorés par Git ; traduction `SQLSTATE` propre. |
| Suppression dernier `ADMIN` | Moyenne | Comptage transactionnel avant suppression/rétrogradation dans `modules.adminusers`. |
| Propagation de panne inter-modules | Moyenne | `SafeModulePanel` (sync + `SwingWorker`), `AppEventBus` (`try/catch` par abonné), `FeatureFlags`, test JUnit vérifiant zéro import `modules.X -> modules.Y`. |
| Concurrence XT, `position`, `consulter` | Moyenne | `FOR UPDATE` dans trigger XT, `UNIQUE DEFERRABLE` sur `contenir.position`, upsert atomique `ON CONFLICT DO UPDATE` sur `consulter`. |
| Attaque OTP / Brute-force / Énumération (`RG21`) | Critique | OTP généré via `SecureRandom` (jamais `Random`), stocké en SHA-256 hexadécimal (`code_hash`), expirant à `15 min`, usage unique (`utilise`), comparaison en temps constant (`MessageDigest.isEqual`), `5` essais max par code, cooldown `60 s` entre envois, blocage connexion `15 min` après `5` échecs (`verrouille_jusqua`), messages génériques ne révélant jamais si un e-mail existe déjà. |
| Interception SMTP (MITM) & secrets client | Élevée | `STARTTLS` obligatoire (`mail.smtp.starttls.required=true`), validation stricte du certificat serveur (`mail.smtp.ssl.checkserveridentity=true`), `db.properties` et `smtp.properties` exclus de Git (`.gitignore`) ; avertissement explicite : ne jamais distribuer un `.jar` public contenant les secrets PostgreSQL/SMTP (passer par une API serveur en production). |

### 12.1 Politique de sécurité d'authentification (`F1`, `RG21`)
- **Complexité mot de passe** : minimum **10 caractères**, incluant au moins une majuscule, une minuscule, un chiffre et un caractère spécial ; hachage **BCrypt coût 12**.
- **Cycle de vie OTP** : `6` chiffres générés par `java.security.SecureRandom`, condensat `SHA-256` stocké en base (`verification_compte.code_hash`), envoi asynchrone hors EDT, invalidation immédiate après consommation, expiration (`15 min`), nouveau renvoi ou `5` échecs.
- **Anti-brute-force connexion** : incrément de `echecs_connexion` à chaque mot de passe erroné ; à `5` échecs consécutifs, `verrouille_jusqua = NOW() + INTERVAL '15 minutes'`, remise à zéro lors d'une connexion réussie.
- **Démonstration en soutenance** : utiliser une boîte de test **Mailtrap** (capture sécurisée sans risque de spam) ou un serveur SMTP TLS dédié configuré via variables d'environnement / `smtp.properties` local.

**Exigences non fonctionnelles** : requêtes courantes `< 200 ms` sur 1 000 médias locaux (index partiels inclus), zéro gel UI (`SwingWorker`), portabilité Windows/macOS/Linux (JDK 17/21, PostgreSQL 14+, chemins `/`), Javadoc complète sur les classes et méthodes publiques.

---

## 13. Plan de découpage par lots d'implémentation et de test

1. **Lot 0 (Socle `core/` commun)** : `pom.xml` (incl. `angus-mail`), `sql/01_schema.sql` (16 tables + triggers), `db.properties.example`, `smtp.properties.example`, `app.properties.example`, `core/*` (`FeatureModule`, `ModuleRegistry`, `FeatureFlags`, `SafeModulePanel`, `AppEventBus`, `DatabaseConnection`, `PasswordUtil`, `StorageManager`, `SessionContext`, `model`, `contract`), test d'architecture inter-modules.
2. **Lot A** : `modules.auth` (`F1` + `RG21` : inscription en ligne, OTP SHA-256 SMTP TLS, anti-brute-force, reset mot de passe), `modules.adminusers` (`F2` + `RG13` + dernier `ADMIN`), `modules.sharing` (`F9` + `RG14` anti-auto-partage).
3. **Lot B** : `modules.media` (`F3` + `MediaWritePort` + `RG3`/`RG9`/`RG10`), `modules.smartimport` (`F14` + `PDFBox` + `RG19`), `modules.trash` (`F13` + `RG18` + purge disque post-commit).
4. **Lot C** : `modules.categories` (`F4` + `RG12` actifs/corbeille), `modules.tags` (`F5` + `RG5`/`RG10`), `modules.reviews` (`F12` + `RG17` + modération `ADMIN`), `modules.stats` (`F10` filtré visibilité + actifs).
5. **Lot D** : `modules.playlist` (`F6` + `RG6`/`RG7`/`RG8`/`RG11`), `modules.favorites` (`F8` + `RG11`/`RG15`), `modules.history` (`F11` + `RG16` + isolation `AppEventBus`), `modules.search` (`F7` + `RG9`/`RG18`).

---

## 14. Glossaire

| Terme | Définition |
|---|---|
| **BCrypt** | Algorithme adaptatif de hachage de mot de passe avec sel aléatoire et coût paramétrable. |
| **DEFERRABLE** | Contrainte ou trigger PostgreSQL vérifié uniquement au `COMMIT` de la transaction. |
| **EDT** | *Event Dispatch Thread*, thread graphique unique de Swing. |
| **Error Boundary (`SafeModulePanel`)** | Conteneur Swing interceptant les pannes d'un module pour les confiner à son seul onglet. |
| **Feature Flag** | Indicateur booléen (`app.properties`) activant ou désactivant un module sans recompilation. |
| **MCD / MLD** | Modèle Conceptuel de Données (Merise) et Modèle Logique de Données (relationnel). |
| **Path Traversal** | Attaque visant à sortir du dossier `./storage/` via des segments `../`. |
| **SPDX** | Identifiant standard de licence open source (`Apache-2.0`, `BSD-2-Clause`, `ISC`, `EPL-2.0`). |
| **Suppression logique** | Marquage via `date_suppression` permettant la restauration avant suppression définitive (`F13`). |
| **XT** | Spécialisation Merise exclusive et totale (exactement 1 sous-type par `media`). |

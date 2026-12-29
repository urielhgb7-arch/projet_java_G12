# Cahier des Charges Fonctionnel et Technique (CDC)

**Projet** : Application de gestion de contenu multimédia (Groupe 12)
**Formation** : L2 Informatique, module Java avancé
**Dépôt** : `projet_java_G12` (`https://github.com/urielhgb7-arch/projet_java_G12`)
**Version** : 1.0
**Date** : 29/12/2026
**Statut** : Validé (référence fonctionnelle et technique avant implémentation)
**Documents liés** : [README.md](../README.md), [CONTRIBUTING.md](../CONTRIBUTING.md), [ORGANISATION_USER_STORIES.md](./ORGANISATION_USER_STORIES.md), [SPRINT_BOARD.md](./SPRINT_BOARD.md)

---

## 1. Contexte, objectifs et acteurs

### 1.1 Contexte et objectif
Les fichiers multimédias (images, vidéos, audios, documents) sont souvent répartis entre plusieurs dossiers et appareils, ce qui complique leur classement, leur recherche et leur partage contrôlé.

Le projet consiste à concevoir et développer une application de bureau **Java** (interface graphique **Swing** habillée avec **FlatLaf**) adossée à une base de données relationnelle **PostgreSQL** et un stockage local de fichiers. Elle permet à des utilisateurs authentifiés d'ajouter, organiser, rechercher et consulter leurs contenus multimédias tout en garantissant l'étanchéité des droits d'accès.

### 1.2 Acteurs du système
Conformément au sujet et à `README.md`, deux rôles exclusifs existent (`role_user` : `MEMBRE` ou `ADMIN`) :

| Acteur | Valeur `role_user` | Droits fonctionnels |
|---|---|---|
| **Membre** | `MEMBRE` | Gère son profil (`F1`), ses propres médias (`F3`, `F5`), ses propres playlists (`F6`), et recherche/consulte les médias `PUBLIC` ainsi que ses propres médias `PRIVE` (`F7`). |
| **Administrateur** | `ADMIN` | Dispose de tous les droits d'un membre, gère en plus les comptes utilisateurs et rôles (`F2`), les catégories (`F4`), et peut consulter, modifier ou supprimer l'ensemble des médias (publics et privés). Il n'accède pas aux playlists d'autrui (`RG6`). |

### 1.3 Périmètre exclu (hors sujet)
Pour éviter toute dérive fonctionnelle et rester maîtrisable en L2 :
- Aucun serveur web distant, API REST, application mobile ou synchronisation cloud.
- Aucun stockage de fichiers binaires (`BYTEA` / `BLOB`) dans PostgreSQL.
- Aucun lecteur vidéo/audio embarqué lourd (ouverture déléguée à l'application système par défaut).
- Aucune suppression autonome de son propre compte dans `F1` (seul `ADMIN` supprime un compte via `F2`).
- Aucun partage collaboratif de playlists (une playlist reste strictement personnelle selon `RG6`).

---

## 2. Périmètre fonctionnel (F1 à F7)

Les sept fonctionnalités ci-dessous reprennent strictement la numérotation, les intitulés de modules et le périmètre de l'énoncé.

| N° | Module | Fonctionnalités | Acteur | Précisions opérationnelles |
|---|---|---|---|---|
| **F1** | Comptes | S'inscrire, se connecter, se déconnecter, modifier son profil | Tous | Inscription avec e-mail unique et rôle forcé `MEMBRE`. Connexion vérifiée via BCrypt. Modification du profil (`nom_user`, `email_user`, mot de passe optionnel). Déconnexion vidant `SessionContext`. |
| **F2** | Utilisateurs | Consulter et supprimer des comptes, attribuer un rôle | Administrateur | Liste des comptes sans exposition de `mdp_user`. Changement de `role_user` (`ADMIN` ou `MEMBRE`) et suppression avec cascade (`RG13`) et nettoyage des fichiers disque associés. Interdiction de laisser zéro compte `ADMIN`. |
| **F3** | Médias | Ajouter, consulter, modifier, supprimer un média, choisir sa visibilité (public ou privé) | Tous | Import via `JFileChooser`, sélection du sous-type (`IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`), saisie des métadonnées spécifiques, catégorie obligatoire (`RG4`), visibilité `PRIVE` par défaut (`RG9`), aperçu `IMAGE` dans Swing et ouverture système pour les autres types. |
| **F4** | Catégories | Créer, modifier, supprimer une catégorie | Administrateur | CRUD réservé à `ADMIN`. Unicité de `nom_cat` (insensible à la casse). Suppression bloquée si au moins un média référence la catégorie (`RG12`). |
| **F5** | Tags | Associer ou retirer des mots-clés sur un média | Tous | Création à la volée d'un tag s'il n'existe pas encore (unicité insensible à la casse sur `libelle_tag`), association/retrait sur un média que l'utilisateur a le droit de modifier (`RG10` ou `ADMIN`). |
| **F6** | Playlists | Créer une playlist, y ajouter, retirer et ordonner des médias | Tous | Accès strict au propriétaire (`RG6`). Ajout limité aux médias consultables par l'utilisateur (`RG11`), sans doublon (`RG8`), avec réordonnancement atomique de `position` (`RG7`). Masquage dynamique des médias devenus inaccessibles (`RG11`). |
| **F7** | Recherche | Chercher et filtrer par titre, type, catégorie, tag ou date | Tous | Filtres combinables en `AND` (tous optionnels). Respect systématique de la visibilité (`RG9`) : un `MEMBRE` ne voit jamais les médias `PRIVE` des autres utilisateurs. |

### Répartition cible en 4 lots équilibrés (alignée sur `ORGANISATION_USER_STORIES.md`)
Après un **Sprint 0 commun** (`pom.xml`, DDL PostgreSQL, classes `model`, `util` et squelette `MainFrame`), le périmètre est découpé en **4 lots verticaux non assignés nominativement** (à répartir en réunion d'équipe) :
- **Lot A** (13 pts) : `F1` Comptes et `F2` Administration des utilisateurs
- **Lot B** (14 pts) : `F3` Médias (4 sous-types `XT`, stockage `./storage/` et visibilité)
- **Lot C** (12 pts) : `F4` Catégories et `F5` Tags
- **Lot D** (13 pts) : `F6` Playlists ordonnées et `F7` Recherche multicritère

---

## 3. Matrice de traçabilité des règles de gestion (RG1 à RG13)

Chaque règle de gestion de l'énoncé est garantie au double niveau **base de données (PostgreSQL)** et **couche métier (Java `service`)** dès que techniquement applicable.

| RG | Énoncé exact | Application SQL (PostgreSQL) | Application Java (`service` / `dao`) | Cas limite / vérification |
|---|---|---|---|---|
| **RG1** | Chaque utilisateur a un seul rôle et une adresse e-mail unique. | Colonne `role_user` scalaire `NOT NULL DEFAULT 'MEMBRE' CHECK (role_user IN ('ADMIN', 'MEMBRE'))`. Contrainte `UNIQUE (email_user)` + index unique `LOWER(email_user)`. | Normalisation `trim().toLowerCase(Locale.ROOT)` sur `email_user` avant écriture. Vérification du rôle forcé à `MEMBRE` lors de l'inscription (`F1`). Capture `SQLSTATE 23505`. | `Alice@mail.com` et `alice@mail.com` sont considérés identiques et refusés. |
| **RG2** | Un média est ajouté par un seul utilisateur. | Colonne `id_user INTEGER NOT NULL` sur `media` (FK vers `utilisateur(id_user)`). | `MediaService.ajouterMedia` impose `id_user = SessionContext.getCurrentUser().getIdUser()`. Non modifiable par la suite. | Impossible d'insérer un média sans `id_user` valide. |
| **RG3** | Un média est d'un seul type : image, vidéo, audio ou document. | Table mère `media` + 4 tables filles (`image`, `video`, `audio`, `document`) avec PK=FK `id_media`. Triggers `BEFORE INSERT/UPDATE` d'exclusivité (`X`) et `CONSTRAINT TRIGGER DEFERRABLE INITIALLY DEFERRED` de totalité (`T`). | `MediaService` insère dans `media` puis dans **une seule** table fille au sein d'une transaction JDBC atomique (`setAutoCommit(false)`). Hiérarchie abstraite `Media` -> 4 sous-classes concrètes. | Un média sans sous-type ou présent dans deux tables filles échoue au `COMMIT` (`SQLSTATE 23514`). |
| **RG4** | Un média appartient à une et une seule catégorie. | Colonne `id_cat INTEGER NOT NULL` sur `media` (FK vers `categorie(id_cat)`). | Validation obligatoire d'une catégorie existante dans `MediaFormDialog` et `MediaService`. | Impossible de créer ou modifier un média avec `id_cat = NULL`. |
| **RG5** | Un média peut porter zéro ou plusieurs tags. | Table associative `etiqueter(id_media, id_tag)` avec PK composite `(id_media, id_tag)` et FK `ON DELETE CASCADE`. | `TagService.associerTag` / `retirerTag` vérifie le droit de modification (`RG10`). Création sans tag autorisée. | Pas de doublon `(id_media, id_tag)` grâce à la clé primaire composite. |
| **RG6** | Une playlist appartient à un seul utilisateur, qui seul y a accès. | Colonne `id_user INTEGER NOT NULL` sur `playlist` (FK vers `utilisateur(id_user)`). | Toutes les méthodes de `PlaylistService` et requêtes de `PlaylistDAO` filtrent explicitement `AND p.id_user = ?` avec l'identifiant de l'utilisateur connecté, y compris pour un `ADMIN`. | Un utilisateur (même `ADMIN`) ne lit, ne modifie ni ne supprime la playlist d'un autre compte. |
| **RG7** | Une playlist contient zéro ou plusieurs médias, dans un ordre défini. | Colonne `position INTEGER NOT NULL CHECK (position >= 1)` dans `contenir`. Contrainte `UNIQUE (id_playlist, position) DEFERRABLE INITIALLY DEFERRED`. | `PlaylistService.ordonnerMedias` met à jour les positions dans une transaction JDBC unique. Lectures triées par `ORDER BY c.position ASC`. | L'inversion de deux positions (1 et 2) passe sans collision temporaire grâce à `DEFERRABLE`. |
| **RG8** | Un média apparaît au maximum une fois dans une même playlist. | Clé primaire composite `PRIMARY KEY (id_playlist, id_media)` sur `contenir`. | Contrôle préalable + capture `SQLSTATE 23505` renvoyant un message métier clair ("Ce média est déjà dans la playlist."). | Ajout double du même média rejeté. |
| **RG9** | Le propriétaire choisit la visibilité de son média : public ou privé. Un média public est consultable par tous les utilisateurs connectés ; un média privé, seulement par son propriétaire et l'administrateur. | Colonne `visibilite_media VARCHAR(6) NOT NULL DEFAULT 'PRIVE' CHECK (visibilite_media IN ('PUBLIC', 'PRIVE'))`. | `MediaFormDialog` propose `PRIVE` sélectionné par défaut. Toute lecture (`MediaDAO`, `SearchDAO`, `PlaylistDAO`) applique `WHERE (m.visibilite_media = 'PUBLIC' OR m.id_user = ? OR ? = 'ADMIN')`. | Un média ajouté sans choix explicite reste `PRIVE`. Un `MEMBRE` tiers ne peut pas ouvrir un fichier `PRIVE` même en connaissant son `id_media`. |
| **RG10** | Un membre ne modifie et ne supprime que ses propres médias. | Contrôle logique requis car PostgreSQL utilise un compte applicatif unique. Double vérification systématique dans les requêtes `UPDATE`/`DELETE` via `AND (id_user = ? OR ? = 'ADMIN')`. | `MediaService` (et `TagService` pour `F5`) vérifie `media.getIdUser() == currentUser.getIdUser() || currentUser.isAdmin()` avant toute modification, changement de visibilité, tag ou suppression. | Un `MEMBRE` tentant d'appeler un contrôleur sur le média d'autrui reçoit `UnauthorizedException`. |
| **RG11** | Un utilisateur ne peut ajouter à ses playlists que les médias qu'il a le droit de consulter. Un média devenu inaccessible n'y est plus affiché. | Requête SQL de lecture dynamique sur `contenir` filtrée par `WHERE p.id_user = ? AND (m.visibilite_media = 'PUBLIC' OR m.id_user = ? OR ? = 'ADMIN')`. | À l'ajout, `PlaylistService` vérifie que le média est visible par l'utilisateur (`PUBLIC`, propriétaire ou `ADMIN`). La ligne dans `contenir` est conservée si le média devient `PRIVE`, afin de ne pas casser l'intégrité (il réapparaîtra s'il redevient `PUBLIC`). Calcul de `MAX(position) + 1` sur **toutes** les lignes de la playlist (visibles et masquées). | Un média passé de `PUBLIC` à `PRIVE` par son auteur disparaît immédiatement des playlists des autres membres, sans erreur ni collision de `position` lors d'un ajout ultérieur. |
| **RG12** | Une catégorie qui contient des médias ne peut pas être supprimée. | Contrainte `FOREIGN KEY (id_cat) REFERENCES categorie(id_cat) ON DELETE RESTRICT` sur `media`. | `CategorieService.supprimerCategorie` vérifie l'existence et capture `SQLSTATE 23503` pour afficher un message clair avec le nombre de médias liés. | La suppression d'une catégorie vide réussit ; celle d'une catégorie utilisée échoue proprement. |
| **RG13** | La suppression d'un compte entraîne celle de ses médias et playlists. | `ON DELETE CASCADE` sur `media.id_user` et `playlist.id_user` (et en cascade sur `image`, `video`, `audio`, `document`, `etiqueter`, `contenir`). | `UtilisateurService.supprimerCompte` ouvre une transaction JDBC, relève tous les `chemin_media` de l'utilisateur (`FOR UPDATE`), exécute le `DELETE FROM utilisateur`, effectue le `commit()`, puis appelle `StorageManager.deleteAllBestEffort(chemins)`. | Les fichiers disque ne sont jamais supprimés si la transaction SQL échoue. Si l'admin supprime son propre compte (et qu'il reste un autre `ADMIN`), déconnexion immédiate. |

---

## 4. Modèle de données et dictionnaire de données

### 4.1 Fidélité au MCD Merise
Le modèle relationnel ci-dessous traduit fidèlement et sans modification les **9 entités** (`UTILISATEUR`, `MEDIA`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`, `CATEGORIE`, `TAG`, `PLAYLIST`), les **5 associations** (`AJOUTER`, `CLASSER`, `ETIQUETER`, `CREER`, `CONTENIR`) et l'ensemble exact de leurs attributs. Aucune entité ni colonne métier supplémentaire n'a été ajoutée.

### 4.2 Diagramme MLD relationnel PostgreSQL

```mermaid
erDiagram
    UTILISATEUR {
        integer id_user PK
        varchar nom_user
        varchar email_user UK
        varchar mdp_user
        varchar role_user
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

    UTILISATEUR ||--o{ MEDIA : "AJOUTER (ON DELETE CASCADE)"
    CATEGORIE ||--o{ MEDIA : "CLASSER (ON DELETE RESTRICT)"
    MEDIA ||--o| IMAGE : "sous-type XT"
    MEDIA ||--o| VIDEO : "sous-type XT"
    MEDIA ||--o| AUDIO : "sous-type XT"
    MEDIA ||--o| DOCUMENT : "sous-type XT"
    MEDIA ||--o{ ETIQUETER : "ETIQUETER"
    TAG ||--o{ ETIQUETER : "ETIQUETER"
    UTILISATEUR ||--o{ PLAYLIST : "CREER (ON DELETE CASCADE)"
    PLAYLIST ||--o{ CONTENIR : "CONTENIR"
    MEDIA ||--o{ CONTENIR : "CONTENIR"
```

### 4.3 Dictionnaire de données complet

| Entité / Table | Attribut / Colonne | Type PostgreSQL | Null | Contraintes / Défaut | Type Java | Description |
|---|---|---|---|---|---|---|
| `UTILISATEUR` (`utilisateur`) | `id_user` | `INTEGER` | Non | PK, `GENERATED ALWAYS AS IDENTITY` | `Integer` | Identifiant de l'utilisateur (unique, auto). |
| | `nom_user` | `VARCHAR(100)` | Non | `CHECK (BTRIM(nom_user) <> '')` | `String` | Nom complet (A, taille 100, obligatoire). |
| | `email_user` | `VARCHAR(150)` | Non | `UNIQUE`, index `LOWER(email_user)`, `CHECK (POSITION('@' IN email_user) > 1)` | `String` | Adresse e-mail (AN, taille 150, obligatoire, unique). |
| | `mdp_user` | `VARCHAR(255)` | Non | `CHECK (BTRIM(mdp_user) <> '')` | `String` | Mot de passe haché BCrypt (AN, taille 255, obligatoire). |
| | `role_user` | `VARCHAR(10)` | Non | `DEFAULT 'MEMBRE'`, `CHECK (role_user IN ('ADMIN', 'MEMBRE'))` | `RoleUser` | Rôle (A, taille 10, `ADMIN` ou `MEMBRE`). |
| `MEDIA` (`media`) | `id_media` | `INTEGER` | Non | PK, `GENERATED ALWAYS AS IDENTITY` | `Integer` | Identifiant du média (unique, auto). |
| | `titre_media` | `VARCHAR(150)` | Non | `CHECK (BTRIM(titre_media) <> '')` | `String` | Titre du média (AN, taille 150, obligatoire). |
| | `desc_media` | `VARCHAR(500)` | Oui | Facultatif | `String` | Description libre (AN, taille 500, facultatif). |
| | `chemin_media` | `VARCHAR(255)` | Non | `UNIQUE`, `CHECK (BTRIM(chemin_media) <> '')` | `String` | Chemin relatif du fichier (AN, taille 255, obligatoire, unique). |
| | `format_media` | `VARCHAR(10)` | Non | `CHECK (BTRIM(format_media) <> '')` | `String` | Extension normalisée (AN, taille 10, obligatoire, ex. `mp4`). |
| | `taille_media` | `BIGINT` | Non | `CHECK (taille_media > 0)` | `long` | Taille en octets (N, supérieure à 0). |
| | `date_ajout` | `TIMESTAMPTZ` | Non | `DEFAULT CURRENT_TIMESTAMP` | `OffsetDateTime` | Date et heure d'ajout (DH, automatique). |
| | `visibilite_media` | `VARCHAR(6)` | Non | `DEFAULT 'PRIVE'`, `CHECK (visibilite_media IN ('PUBLIC', 'PRIVE'))` | `VisibiliteMedia` | Visibilité choisie par le propriétaire (A, taille 6, `PUBLIC` ou `PRIVE`, `PRIVE` par défaut). |
| | `id_user` (FK `AJOUTER`) | `INTEGER` | Non | FK -> `utilisateur(id_user)` `ON DELETE CASCADE` | `Integer` | Propriétaire ayant ajouté le média (`RG2`, `RG13`). |
| | `id_cat` (FK `CLASSER`) | `INTEGER` | Non | FK -> `categorie(id_cat)` `ON DELETE RESTRICT` | `Integer` | Catégorie obligatoire du média (`RG4`, `RG12`). |
| `IMAGE` (`image`) | `id_media` | `INTEGER` | Non | PK, FK -> `media(id_media)` `ON DELETE CASCADE` | `Integer` | Clé partagée avec la table mère `media`. |
| | `largeur_img` | `INTEGER` | Non | `CHECK (largeur_img > 0)` | `int` | Largeur en pixels (N, supérieure à 0). |
| | `hauteur_img` | `INTEGER` | Non | `CHECK (hauteur_img > 0)` | `int` | Hauteur en pixels (N, supérieure à 0). |
| `VIDEO` (`video`) | `id_media` | `INTEGER` | Non | PK, FK -> `media(id_media)` `ON DELETE CASCADE` | `Integer` | Clé partagée avec la table mère `media`. |
| | `duree_video` | `INTEGER` | Non | `CHECK (duree_video > 0)` | `int` | Durée en secondes (N, supérieure à 0). |
| | `resolution_video` | `VARCHAR(10)` | Oui | Facultatif (ex. `720p`, `1080p`) | `String` | Résolution (AN, taille 10, facultatif). |
| `AUDIO` (`audio`) | `id_media` | `INTEGER` | Non | PK, FK -> `media(id_media)` `ON DELETE CASCADE` | `Integer` | Clé partagée avec la table mère `media`. |
| | `duree_audio` | `INTEGER` | Non | `CHECK (duree_audio > 0)` | `int` | Durée en secondes (N, supérieure à 0). |
| | `artiste_audio` | `VARCHAR(100)` | Oui | Facultatif (ex. `Inconnu`) | `String` | Artiste (AN, taille 100, facultatif). |
| `DOCUMENT` (`document`) | `id_media` | `INTEGER` | Non | PK, FK -> `media(id_media)` `ON DELETE CASCADE` | `Integer` | Clé partagée avec la table mère `media`. |
| | `nb_pages` | `INTEGER` | Non | `CHECK (nb_pages > 0)` | `int` | Nombre de pages (N, supérieur à 0). |
| `CATEGORIE` (`categorie`) | `id_cat` | `INTEGER` | Non | PK, `GENERATED ALWAYS AS IDENTITY` | `Integer` | Identifiant de la catégorie (unique, auto). |
| | `nom_cat` | `VARCHAR(50)` | Non | `UNIQUE`, index `LOWER(nom_cat)`, non vide | `String` | Nom de la catégorie (AN, taille 50, obligatoire, unique). |
| `TAG` (`tag`) | `id_tag` | `INTEGER` | Non | PK, `GENERATED ALWAYS AS IDENTITY` | `Integer` | Identifiant du tag (unique, auto). |
| | `libelle_tag` | `VARCHAR(30)` | Non | `UNIQUE`, index `LOWER(libelle_tag)`, non vide | `String` | Mot-clé (AN, taille 30, obligatoire, unique). |
| `PLAYLIST` (`playlist`) | `id_playlist` | `INTEGER` | Non | PK, `GENERATED ALWAYS AS IDENTITY` | `Integer` | Identifiant de la playlist (unique, auto). |
| | `nom_playlist` | `VARCHAR(100)` | Non | `CHECK (BTRIM(nom_playlist) <> '')` | `String` | Nom de la playlist (AN, taille 100, obligatoire). |
| | `date_creation` | `DATE` | Non | `DEFAULT CURRENT_DATE` | `LocalDate` | Date de création (D, automatique). |
| | `id_user` (FK `CREER`) | `INTEGER` | Non | FK -> `utilisateur(id_user)` `ON DELETE CASCADE` | `Integer` | Propriétaire exclusif (`RG6`, `RG13`). |
| `ETIQUETER` (`etiqueter`) | `id_media` | `INTEGER` | Non | PK composite, FK -> `media(id_media)` `ON DELETE CASCADE` | `Integer` | Média étiqueté (`RG5`). |
| | `id_tag` | `INTEGER` | Non | PK composite, FK -> `tag(id_tag)` `ON DELETE CASCADE` | `Integer` | Tag associé (`RG5`). |
| `CONTENIR` (`contenir`) | `id_playlist` | `INTEGER` | Non | PK composite, FK -> `playlist(id_playlist)` `ON DELETE CASCADE` | `Integer` | Playlist concernée (`RG7`, `RG8`). |
| | `id_media` | `INTEGER` | Non | PK composite, FK -> `media(id_media)` `ON DELETE CASCADE` | `Integer` | Média contenu (`RG7`, `RG8`). |
| | `position` | `INTEGER` | Non | `CHECK (position > 0)`, `UNIQUE (id_playlist, position) DEFERRABLE INITIALLY DEFERRED` | `int` | Rang dans la playlist (N, supérieur à 0, unique par playlist). |

### 4.4 Correspondance des associations Merise

| Association | Cardinalités MCD | Traduction relationnelle | Politique `ON DELETE` |
|---|---|---|---|
| `AJOUTER` | `UTILISATEUR` (0,n) - (1,1) `MEDIA` | FK `id_user NOT NULL` dans `media` | `ON DELETE CASCADE` (`RG13`) |
| `CLASSER` | `MEDIA` (1,1) - (0,n) `CATEGORIE` | FK `id_cat NOT NULL` dans `media` | `ON DELETE RESTRICT` (`RG12`) |
| `ETIQUETER` | `MEDIA` (0,n) - (0,n) `TAG` | Table associative `etiqueter(id_media, id_tag)` | `ON DELETE CASCADE` des deux côtés |
| `CREER` | `UTILISATEUR` (0,n) - (1,1) `PLAYLIST` | FK `id_user NOT NULL` dans `playlist` | `ON DELETE CASCADE` (`RG13`) |
| `CONTENIR` | `PLAYLIST` (0,n) - (0,n) `MEDIA` (attribut `position`) | Table associative `contenir(id_playlist, id_media, position)` | `ON DELETE CASCADE` des deux côtés |

### 4.5 Garantie de l'exclusivité et de la totalité (XT) sans colonne ajoutée
Afin de respecter strictement le dictionnaire de données (aucune colonne `type_media` inventée dans `media`), la spécialisation **XT** (disjointe et totale) de `MEDIA` repose sur trois garde-fous complémentaires :
1. **Exclusivité (`X`)** : un trigger `BEFORE INSERT OR UPDATE OF id_media` sur chacune des 4 tables filles (`image`, `video`, `audio`, `document`) verrouille la ligne mère (`FOR UPDATE`) puis vérifie l'absence de `id_media` dans les 3 autres tables filles. En cas de collision, PostgreSQL lève une erreur `SQLSTATE 23514`.
2. **Totalité (`T`)** : un `CONSTRAINT TRIGGER ... DEFERRABLE INITIALLY DEFERRED` posé sur `media` (`AFTER INSERT`) et sur les 4 tables filles (`AFTER INSERT OR UPDATE OF id_media OR DELETE`) vérifie au moment du `COMMIT` que tout `id_media` encore présent dans `media` possède **exactement 1** ligne parmi les 4 tables filles. Lors d'un `DELETE CASCADE` sur `media` ou `utilisateur`, la ligne mère n'existe plus au `COMMIT`, donc la suppression passe sans erreur.
3. **Transaction atomique Java** : `MediaService.ajouterMedia` exécute `INSERT INTO media` puis `INSERT INTO <sous-type>` dans la même transaction (`autoCommit = false`), puis appelle `commit()`.

À la lecture, `MediaDAO` effectue un `LEFT JOIN` sur `image`, `video`, `audio` et `document`. Grâce à l'invariant XT, une seule des 4 jointures est non nulle et détermine la sous-classe Java instanciée (`ImageMedia`, `VideoMedia`, `AudioMedia` ou `DocumentMedia`).

---

## 5. Script DDL PostgreSQL de référence et requêtes critiques

### 5.1 Script DDL complet (PostgreSQL 14+)
Ce script de référence est prêt à être exécuté dans une base PostgreSQL vierge (il sera placé dans `sql/01_schema.sql` lors du Sprint 0 commun).

```sql
-- =============================================================================
-- Schema PostgreSQL 14+ : Application de gestion de contenu multimedia (Groupe 12)
-- Fidele a 100% au MCD Merise et aux tailles/contraintes du dictionnaire de donnees.
-- =============================================================================

BEGIN;

-- 1. UTILISATEUR
CREATE TABLE utilisateur (
    id_user    INTEGER      GENERATED ALWAYS AS IDENTITY,
    nom_user   VARCHAR(100) NOT NULL,
    email_user VARCHAR(150) NOT NULL,
    mdp_user   VARCHAR(255) NOT NULL,
    role_user  VARCHAR(10)  NOT NULL DEFAULT 'MEMBRE',
    CONSTRAINT pk_utilisateur PRIMARY KEY (id_user),
    CONSTRAINT uq_utilisateur_email UNIQUE (email_user),
    CONSTRAINT ck_utilisateur_nom_non_vide CHECK (BTRIM(nom_user) <> ''),
    CONSTRAINT ck_utilisateur_email_format CHECK (POSITION('@' IN email_user) > 1),
    CONSTRAINT ck_utilisateur_mdp_non_vide CHECK (BTRIM(mdp_user) <> ''),
    CONSTRAINT ck_utilisateur_role CHECK (role_user IN ('ADMIN', 'MEMBRE'))
);

CREATE UNIQUE INDEX uq_utilisateur_email_lower
    ON utilisateur (LOWER(email_user));

-- 2. CATEGORIE
CREATE TABLE categorie (
    id_cat  INTEGER     GENERATED ALWAYS AS IDENTITY,
    nom_cat VARCHAR(50) NOT NULL,
    CONSTRAINT pk_categorie PRIMARY KEY (id_cat),
    CONSTRAINT uq_categorie_nom UNIQUE (nom_cat),
    CONSTRAINT ck_categorie_nom_non_vide CHECK (BTRIM(nom_cat) <> '')
);

CREATE UNIQUE INDEX uq_categorie_nom_lower
    ON categorie (LOWER(nom_cat));

-- 3. TAG
CREATE TABLE tag (
    id_tag      INTEGER     GENERATED ALWAYS AS IDENTITY,
    libelle_tag VARCHAR(30) NOT NULL,
    CONSTRAINT pk_tag PRIMARY KEY (id_tag),
    CONSTRAINT uq_tag_libelle UNIQUE (libelle_tag),
    CONSTRAINT ck_tag_libelle_non_vide CHECK (BTRIM(libelle_tag) <> '')
);

CREATE UNIQUE INDEX uq_tag_libelle_lower
    ON tag (LOWER(libelle_tag));

-- 4. MEDIA (table mere de la specialisation XT)
CREATE TABLE media (
    id_media         INTEGER      GENERATED ALWAYS AS IDENTITY,
    titre_media      VARCHAR(150) NOT NULL,
    desc_media       VARCHAR(500),
    chemin_media     VARCHAR(255) NOT NULL,
    format_media     VARCHAR(10)  NOT NULL,
    taille_media     BIGINT       NOT NULL,
    date_ajout       TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    visibilite_media VARCHAR(6)   NOT NULL DEFAULT 'PRIVE',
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
    -- RG4 et RG12
    CONSTRAINT fk_media_categorie FOREIGN KEY (id_cat)
        REFERENCES categorie (id_cat)
        ON DELETE RESTRICT
);

CREATE INDEX idx_media_user ON media (id_user);
CREATE INDEX idx_media_cat ON media (id_cat);
CREATE INDEX idx_media_visibilite ON media (visibilite_media);
CREATE INDEX idx_media_date_ajout ON media (date_ajout);

-- 5. Tables filles (heritage par tables separees, PK = FK ON DELETE CASCADE)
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
    resolution_video VARCHAR(10),
    CONSTRAINT pk_video PRIMARY KEY (id_media),
    CONSTRAINT fk_video_media FOREIGN KEY (id_media)
        REFERENCES media (id_media)
        ON DELETE CASCADE,
    CONSTRAINT ck_video_duree CHECK (duree_video > 0)
);

CREATE TABLE audio (
    id_media      INTEGER      NOT NULL,
    duree_audio   INTEGER      NOT NULL,
    artiste_audio VARCHAR(100),
    CONSTRAINT pk_audio PRIMARY KEY (id_media),
    CONSTRAINT fk_audio_media FOREIGN KEY (id_media)
        REFERENCES media (id_media)
        ON DELETE CASCADE,
    CONSTRAINT ck_audio_duree CHECK (duree_audio > 0)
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
    nom_playlist  VARCHAR(100) NOT NULL,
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
    CONSTRAINT ck_contenir_position_positive CHECK (position > 0),
    CONSTRAINT uq_contenir_playlist_position UNIQUE (id_playlist, position)
        DEFERRABLE INITIALLY DEFERRED
);

CREATE INDEX idx_contenir_media ON contenir (id_media);

-- 9. Trigger d'exclusivite (X) de l'heritage MEDIA
CREATE OR REPLACE FUNCTION fn_verifier_exclusivite_media()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
    v_conflit BOOLEAN := FALSE;
BEGIN
    -- Verrouille la ligne mere pour eviter les insertions concurrentes sur le meme id_media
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

-- 10. Constraint triggers de totalite (T) verifies au COMMIT (RG3)
CREATE OR REPLACE FUNCTION fn_verifier_totalite_media_id(p_id_media INTEGER)
RETURNS VOID
LANGUAGE plpgsql
AS $$
DECLARE
    v_nb_sous_types INTEGER;
BEGIN
    -- Ignore si la ligne mere a ete supprimee (ex. DELETE CASCADE)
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

COMMIT;
```

### 5.2 Requêtes paramétrées critiques (référence DAO)

**Lecture dynamique d'une playlist (`RG6`, `RG7`, `RG9`, `RG11`)** :
```sql
SELECT m.id_media, m.titre_media, m.desc_media, m.chemin_media, m.format_media,
       m.taille_media, m.date_ajout, m.visibilite_media, m.id_user, m.id_cat,
       c.position,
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
  AND (m.visibilite_media = 'PUBLIC' OR m.id_user = ? OR ? = 'ADMIN')
ORDER BY c.position ASC;
```

**Calcul de la prochaine position à l'ajout dans une playlist (`RG7`, `RG11`)** :
Le `MAX(position)` est calculé sur toutes les lignes de `contenir` pour cette playlist, y compris les médias temporairement masqués, afin d'éviter toute collision avec la contrainte `uq_contenir_playlist_position`.
```sql
SELECT COALESCE(MAX(position), 0) + 1 AS prochaine_position
FROM contenir
WHERE id_playlist = ?;
```

**Recherche multicritère sécurisée (`F7`, `RG9`)** :
Chaque condition optionnelle est ajoutée par `SearchDAO` avec un marqueur `?` dans `PreparedStatement` ; le filtre de type est issu d'une énumération Java fermée (`IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`), jamais d'une chaîne saisie par l'utilisateur. La plage de dates utilise `[debut, fin_exclue)` afin d'exploiter `idx_media_date_ajout`.
```sql
SELECT m.id_media, m.titre_media, m.format_media, m.taille_media, m.date_ajout,
       m.visibilite_media, m.id_user, m.id_cat,
       i.largeur_img, i.hauteur_img,
       v.duree_video, v.resolution_video,
       a.duree_audio, a.artiste_audio,
       d.nb_pages
FROM media m
LEFT JOIN image i    ON i.id_media = m.id_media
LEFT JOIN video v    ON v.id_media = m.id_media
LEFT JOIN audio a    ON a.id_media = m.id_media
LEFT JOIN document d ON d.id_media = m.id_media
WHERE (m.visibilite_media = 'PUBLIC' OR m.id_user = ? OR ? = 'ADMIN')
  -- Filtres optionnels ajoutes avec PreparedStatement :
  -- AND m.titre_media ILIKE ? ESCAPE '\'
  -- AND i.id_media IS NOT NULL  (selon enum TypeMedia)
  -- AND m.id_cat = ?
  -- AND EXISTS (SELECT 1 FROM etiqueter e WHERE e.id_media = m.id_media AND e.id_tag = ?)
  -- AND m.date_ajout >= ? AND m.date_ajout < ?
ORDER BY m.date_ajout DESC;
```

### 5.3 Évolution future du schéma
En cas de révision ultérieure du schéma sur une base contenant déjà des données de test, toute migration suivra une démarche progressive : ajout d'abord compatible (`sql/02_...sql` versionné, `NOT VALID` puis `VALIDATE CONSTRAINT` si nécessaire, `SET lock_timeout = '5s';`), mise à jour du code Java, puis nettoyage éventuel.

---

## 6. Architecture logicielle en couches

### 6.1 Diagramme d'architecture

```mermaid
flowchart TB
    subgraph UI["Couche view (Swing + FlatLaf)"]
        MF["MainFrame (CardLayout / onglets)"]
        V1["LoginView / RegisterView / ProfileView (F1)"]
        V2["AdminUsersView (F2)"]
        V3["MediaListView / MediaFormDialog / MediaDetailPanel (F3, F5)"]
        V4["CategoriesView (F4)"]
        V5["PlaylistsView (F6)"]
        V6["SearchView (F7)"]
    end

    subgraph CTRL["Couche controller"]
        C1["AuthController / UserController"]
        C2["MediaController / TagController"]
        C3["CategoryController / SearchController"]
        C4["PlaylistController"]
    end

    subgraph SVC["Couche service (Regles metier & transactions JDBC)"]
        S1["AuthService / UtilisateurService"]
        S2["MediaService / TagService"]
        S3["CategorieService / SearchService"]
        S4["PlaylistService"]
    end

    subgraph DAO["Couche dao (PreparedStatement JDBC uniquement)"]
        D1["UtilisateurDAO"]
        D2["MediaDAO / TagDAO"]
        D3["CategorieDAO / SearchDAO"]
        D4["PlaylistDAO"]
    end

    subgraph UTIL["Couche util & model"]
        MOD["model (POJO : Utilisateur, Media + 4 sous-classes, Categorie, Tag, Playlist)"]
        DBC["DatabaseConnection (db.properties)"]
        PWD["PasswordUtil (jBCrypt)"]
        STG["StorageManager (./storage/)"]
        SES["SessionContext"]
    end

    PG[("PostgreSQL 14+ (11 tables, Triggers XT)")]
    FS[("Stockage local (./storage/type/)")]

    MF --> V1 & V2 & V3 & V4 & V5 & V6
    UI --> CTRL
    CTRL --> SVC
    CTRL --> SES
    SVC --> DAO
    SVC --> PWD
    SVC --> STG
    SVC --> SES
    DAO --> DBC
    DAO --> PG
    STG --> FS
    UI -.-> MOD
    CTRL -.-> MOD
    SVC -.-> MOD
    DAO -.-> MOD
```

### 6.2 Responsabilités strictes des packages
Le package racine est `fr.groupe12.mediamanager`. Les dépendances vont strictement de haut en bas (`view -> controller -> service -> dao -> PostgreSQL`). Aucune requête SQL n'apparaît dans `view` ni dans `controller`, et aucun composant Swing (`JOptionPane`, `JPanel`, `JFileChooser`) n'apparaît dans `service` ou `dao`.

| Package | Rôle | Interdits explicites |
|---|---|---|
| `view` | Écrans `JPanel` / `JDialog` modulaires montés dans `MainFrame`, écouteurs d'événements simples, affichage des états (chargement, vide, erreur). | SQL, accès disque direct, règles d'autorisation métier (`ADMIN`/`MEMBRE` côté UI = ergonomie seule, jamais sécurité). |
| `controller` | Traduction des actions utilisateur en appels `service` (via `SwingWorker` pour les opérations longues), mise à jour des vues sur l'EDT, gestion des rafraîchissements. | Concaténation SQL, `Connection` JDBC, appel direct aux `DAO`. |
| `service` | Règles métier (`RG1` à `RG13`), contrôles de rôle/propriété, transactions JDBC (`autoCommit = false`), coordination `StorageManager`/DB, exceptions métier (`BusinessException`, `UnauthorizedException`, `ValidationException`). | Composants Swing (`javax.swing.*`). |
| `dao` | Requêtes SQL paramétrées (`PreparedStatement` dans `try-with-resources`), mapping `ResultSet` <-> `model`. Méthodes acceptant une `Connection` fournie par `service` pour les transactions multi-tables. | Concaténation de valeurs utilisateur dans le SQL, logique métier, accès fichier. |
| `model` | POJO métier purs (hiérarchie `Media`, énumérations `RoleUser`, `VisibiliteMedia`, `TypeMedia`, DTO internes `PlaylistItem` et `SearchCriteria`). | Dépendances JDBC ou Swing. |
| `util` | Infrastructure transverse : `DatabaseConnection`, `PasswordUtil` (jBCrypt coût 12), `StorageManager`, `SessionContext`. | Logique spécifique à un module `F1..F7`. |

### 6.3 Hiérarchie objet POJO (`model`)
La spécialisation Merise `MEDIA` -> (`IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`) est reflétée directement en POO :
- `public abstract class Media` (champs communs de `MEDIA` + `idUser`, `idCat`, méthode abstraite `getTypeMedia()`).
- `public final class ImageMedia extends Media` (`largeurImg`, `hauteurImg`).
- `public final class VideoMedia extends Media` (`dureeVideo`, `resolutionVideo`).
- `public final class AudioMedia extends Media` (`dureeAudio`, `artisteAudio`).
- `public final class DocumentMedia extends Media` (`nbPages`).
- Énumérations fermées : `RoleUser { ADMIN, MEMBRE }`, `VisibiliteMedia { PUBLIC, PRIVE }`, `TypeMedia { IMAGE, VIDEO, AUDIO, DOCUMENT }`.
- DTO utilitaires (non persistés en tant que tables supplémentaires) : `PlaylistItem` (`Media media`, `int position`), `SearchCriteria` (`String titre`, `TypeMedia type`, `Integer idCat`, `Integer idTag`, `LocalDate dateDebut`, `LocalDate dateFin`).

### 6.4 Séquence transactionnelle : ajout d'un média (`F3`, `RG2`, `RG3`, `RG4`, `RG9`)

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant V as MediaFormDialog (view)
    participant C as MediaController
    participant S as MediaService
    participant SM as StorageManager
    participant DB as PostgreSQL

    U->>V: Valide formulaire + fichier choisi (JFileChooser)
    V->>C: ajouterMedia(donnees, fichier)
    C->>S: execute en arriere-plan (SwingWorker)
    S->>S: Valide metadonnees, extension, taille max, categorie, visibilite (defaut PRIVE)
    S->>SM: copyToStorage(type, fichier) -> cheminRelatif
    S->>DB: setAutoCommit(false)
    S->>DB: INSERT INTO media (...) RETURNING id_media
    S->>DB: INSERT INTO image|video|audio|document (id_media, ...)
    Note over DB: Trigger BEFORE verifie exclusivite (X)
    alt Succes transaction
        S->>DB: COMMIT
        Note over DB: Constraint trigger verifie totalite (T) = 1
        S-->>C: Media cree
        C-->>V: Rafraichit la liste (EDT) + notification succes
    else Erreur SQL ou IO (ex. violation XT, FK, disque)
        S->>DB: ROLLBACK
        S->>SM: deleteQuietly(cheminRelatif)
        S-->>C: BusinessException / ValidationException
        C-->>V: Affiche message clair sans stacktrace SQL
    end
```

### 6.5 Exécution Swing (EDT) et traduction des erreurs PostgreSQL
- Toute opération JDBC, hachage BCrypt ou lecture/copie disque s'exécute dans un `SwingWorker` hors de l'Event Dispatch Thread (EDT) ; la mise à jour des composants Swing se fait dans `done()` sur l'EDT.
- Les exceptions `SQLException` ne sont jamais affichées brutes à l'utilisateur. La couche `service` journalise le détail technique (sans mot de passe ni chemin absolu sensible) et traduit les codes `SQLSTATE` :

| `SQLSTATE` PostgreSQL | Signification | Traduction `service` |
|---|---|---|
| `23505` | `unique_violation` (`email_user`, `nom_cat`, `libelle_tag`, `(id_playlist, id_media)`, `(id_playlist, position)`) | `ValidationException` avec message ciblé selon la contrainte. |
| `23503` | `foreign_key_violation` (`RG12` suppression catégorie non vide, `id_cat`/`id_user` inexistant) | `BusinessException` ("Catégorie non vide" ou "Référence introuvable"). |
| `23514` | `check_violation` (triggers XT `RG3`, format rôle/visibilité, valeurs `<= 0`) | `ValidationException` ("Données invalides ou type média incohérent"). |
| `08001` / `08006` | Échec ou perte de connexion PostgreSQL | `BusinessException` ("Base de données indisponible, vérifiez la connexion locale."). |

---

## 7. Arborescence Maven cible et configuration locale

### 7.1 Arborescence cible du dépôt
Chaque écran (`view`) possède sa propre classe dans un sous-fichier dédié pour que les 4 membres travaillent sur `F1..F7` avec un minimum de conflits sur `MainFrame`.

```text
projet_java_G12/
├── pom.xml
├── README.md
├── CONTRIBUTING.md
├── .gitignore
├── docs/
│   └── CDC.md
├── sql/
│   ├── 01_schema.sql
│   └── 02_seed_dev.sql              (donnees de demonstration sans secret reel)
├── storage/
│   └── .gitkeep                     (image/, video/, audio/, document/ ignores par Git)
└── src/
    ├── main/
    │   ├── java/fr/groupe12/mediamanager/
    │   │   ├── App.java             (point d'entree : init FlatLaf + MainFrame)
    │   │   ├── model/
    │   │   │   ├── RoleUser.java
    │   │   │   ├── VisibiliteMedia.java
    │   │   │   ├── TypeMedia.java
    │   │   │   ├── Utilisateur.java
    │   │   │   ├── Media.java
    │   │   │   ├── ImageMedia.java
    │   │   │   ├── VideoMedia.java
    │   │   │   ├── AudioMedia.java
    │   │   │   ├── DocumentMedia.java
    │   │   │   ├── Categorie.java
    │   │   │   ├── Tag.java
    │   │   │   ├── Playlist.java
    │   │   │   ├── PlaylistItem.java
    │   │   │   └── SearchCriteria.java
    │   │   ├── util/
    │   │   │   ├── DatabaseConnection.java
    │   │   │   ├── PasswordUtil.java
    │   │   │   ├── StorageManager.java
    │   │   │   └── SessionContext.java
    │   │   ├── dao/
    │   │   │   ├── UtilisateurDAO.java
    │   │   │   ├── MediaDAO.java
    │   │   │   ├── CategorieDAO.java
    │   │   │   ├── TagDAO.java
    │   │   │   ├── PlaylistDAO.java
    │   │   │   └── SearchDAO.java
    │   │   ├── service/
    │   │   │   ├── BusinessException.java
    │   │   │   ├── UnauthorizedException.java
    │   │   │   ├── ValidationException.java
    │   │   │   ├── AuthService.java
    │   │   │   ├── UtilisateurService.java
    │   │   │   ├── MediaService.java
    │   │   │   ├── CategorieService.java
    │   │   │   ├── TagService.java
    │   │   │   ├── PlaylistService.java
    │   │   │   └── SearchService.java
    │   │   ├── controller/
    │   │   │   ├── AuthController.java
    │   │   │   ├── UserController.java
    │   │   │   ├── MediaController.java
    │   │   │   ├── CategoryController.java
    │   │   │   ├── TagController.java
    │   │   │   ├── PlaylistController.java
    │   │   │   └── SearchController.java
    │   │   └── view/
    │   │       ├── MainFrame.java
    │   │       ├── LoginView.java
    │   │       ├── RegisterView.java
    │   │       ├── ProfileView.java
    │   │       ├── AdminUsersView.java
    │   │       ├── MediaListView.java
    │   │       ├── MediaFormDialog.java
    │   │       ├── MediaDetailPanel.java
    │   │       ├── CategoriesView.java
    │   │       ├── PlaylistsView.java
    │   │       └── SearchView.java
    │   └── resources/
    │       └── db.properties.example
    └── test/
        └── java/fr/groupe12/mediamanager/
            ├── util/
            ├── service/
            └── dao/
```

### 7.2 Configuration locale sans secret (`db.properties.example`)
`.gitignore` exclut déjà `db.properties`, `.env`, `storage/`, `uploads/` et `medias/`. Chaque développeur copie `src/main/resources/db.properties.example` vers `./db.properties` (ou renseigne les variables d'environnement `DB_URL`, `DB_USER`, `DB_PASSWORD`, prioritaires sur le fichier) :

```properties
# Copier en ./db.properties (ne jamais commiter db.properties)
db.url=jdbc:postgresql://localhost:5432/projet_java_g12
db.user=postgres
db.password=CHANGE_ME
storage.root=./storage
storage.maxFileSizeBytes=524288000
```

Le premier compte `ADMIN` est créé via un script ou une commande CLI locale documentée (hors code de production avec mot de passe saisi à l'exécution), jamais par un mot de passe administrateur codé en dur dans Git.

### 7.3 Extraits clés du `pom.xml` cible
- Version Java cible : **JDK 17** (compatible JDK 17 et JDK 21).
- Encodage source et exécution : `UTF-8`.
- Plugin `maven-surefire-plugin` >= `3.0.0` (ex. `3.5.2`), indispensable avec **JUnit 6.x**.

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
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>6.1.3</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

---

## 8. Gestion physique des fichiers multimédias

### 8.1 Emplacement et nommage portable
- Racine configurable (`storage.root`, par défaut `./storage`).
- Sous-dossiers créés automatiquement par `StorageManager` : `image/`, `video/`, `audio/`, `document/`.
- Format de stockage : `./storage/<type>/<uuid>_<nom_assaini>` (exemple : `./storage/image/9c1b8e20-4a1f-4d30-b8e2-71c0a214d9f1_photo_vacances.png`).
- `chemin_media` stocke uniquement ce **chemin relatif normalisé** (séparateur `/`), jamais un chemin absolu (`C:\Users\...` ou `/home/...`), afin de garantir la portabilité entre Windows, macOS et Linux.

### 8.2 Contrôles d'import et assainissement (`StorageManager`)
1. **Assainissement du nom** : suppression de tout chemin parent (`Path.getFileName()`), remplacement des caractères hors `[a-zA-Z0-9._-]` par `_`, limitation de la longueur du nom de base (ex. 80 caractères).
2. **Confinement (anti Path Traversal)** : avant toute lecture, écriture ou suppression, résolution canonique (`storageRoot.toAbsolutePath().normalize().resolve(cheminRelatif).normalize()`) et vérification stricte `resolved.startsWith(storageRootNormalized)`. Tout chemin sortant de `./storage/` est rejeté par `SecurityException`.
3. **Liste blanche d'extensions (`format_media`)** :
   - `IMAGE` : `jpg`, `jpeg`, `png`, `gif`, `bmp`, `webp`
   - `VIDEO` : `mp4`, `mkv`, `avi`, `mov`, `webm`
   - `AUDIO` : `mp3`, `wav`, `flac`, `ogg`, `m4a`, `aac`
   - `DOCUMENT` : `pdf`, `txt`, `md`, `odt`, `docx`, `xlsx`, `pptx`, `csv`
4. **Taille maximale** : contrôle `taille_media > 0` et `<= storage.maxFileSizeBytes` (500 Mo par défaut) avant copie. Copie réalisée par flux (`Files.copy` depuis `InputStream` ou `Path`) pour ne pas charger le fichier entier en mémoire RAM.
5. **Métadonnées images** : pour `IMAGE`, `largeur_img` et `hauteur_img` peuvent être lues automatiquement via `ImageIO.read(...)` (avec vérification de dimensions positives et fallback de saisie manuelle si format non supporté nativement par `ImageIO`, ex. `webp`).

### 8.3 Aperçu et ouverture
- **`IMAGE`** : prévisualisation intégrée dans `MediaDetailPanel` via `ImageIO.read(...)` et redimensionnement proportionnel (ratio conservé) exécuté dans un `SwingWorker` pour éviter tout blocage de l'EDT.
- **`VIDEO`, `AUDIO`, `DOCUMENT`** : bouton "Ouvrir" appelant `Desktop.getDesktop().open(file)` après contrôle `RG9` (droits de consultation), `Desktop.isDesktopSupported()`, `isSupported(Desktop.Action.OPEN)`, confinement `StorageManager` et existence du fichier. Si aucune application système n'est associée ou si le fichier est manquant, affichage d'un message d'erreur explicite.

### 8.4 Cohérence transactionnelle disque / base de données
- **Échec à l'ajout (`F3`)** : si l'insertion SQL échoue ou subit un `rollback`, `MediaService` supprime immédiatement le fichier nouvellement copié (`StorageManager.deleteQuietly`).
- **Suppression d'un média (`F3`, `RG10`)** : lecture de `chemin_media` dans la transaction, `DELETE FROM media WHERE id_media = ? AND (id_user = ? OR ? = 'ADMIN')`, `commit()`, puis suppression physique du fichier.
- **Suppression d'un compte (`F2`, `RG13`)** : lecture préalable de tous les `chemin_media` de l'utilisateur (`FOR UPDATE`), `DELETE FROM utilisateur WHERE id_user = ?` (cascade SQL), `commit()`, puis suppression de la liste des fichiers disque (`deleteAllBestEffort`). Les éventuels fichiers verrouillés par le système d'exploitation (ex. lecteur ouvert sous Windows) produisent un avertissement journalisé sans annuler la suppression SQL déjà validée.

---

## 9. IHM Swing (FlatLaf), navigation modulaire et états d'écran

### 9.1 Architecture de la fenêtre principale (`MainFrame`)
- Thème initialisé dans `App.java` avant la création des composants Swing : `FlatLightLaf.setup()` (possibilité de basculer `FlatDarkLaf` dans un second temps sans impacter les vues métier).
- Fenêtre non connectée : `CardLayout` affichant `LoginView` et `RegisterView`.
- Fenêtre connectée : barre latérale ou barre d'onglets (`JTabbedPane` / `CardLayout`) présentant les panneaux modulaires indépendants :
  - **Médias** (`MediaListView` + `MediaDetailPanel` + `MediaFormDialog`)
  - **Recherche** (`SearchView`)
  - **Playlists** (`PlaylistsView`)
  - **Profil** (`ProfileView`)
  - **Catégories** (`CategoriesView`, onglet affiché uniquement si `ADMIN`)
  - **Utilisateurs** (`AdminUsersView`, onglet affiché uniquement si `ADMIN`)
- L'affichage conditionnel des onglets `ADMIN` est uniquement une aide ergonomique ; les services métier revérifient systématiquement le rôle.

### 9.2 Matrice des 5 états d'écran
Chaque vue (`view`) implémente explicitement les 5 états suivants :

| État | Comportement attendu |
|---|---|
| **Chargement** | Désactivation temporaire du bouton déclencheur, curseur d'attente ou barre de progression indéterminée pendant le `SwingWorker`. |
| **Vide** | Message informatif centré dans le panneau/tableau (ex. "Aucun média ne correspond à vos filtres", "Cette playlist ne contient aucun média visible"). |
| **Succès** | Données actualisées proprement sur l'EDT et retour visuel discret (barre de statut en bas de `MainFrame` ou dialogue de confirmation pour les suppressions). |
| **Erreur** | Message lisible en français issu de `ValidationException` ou `BusinessException`, aucune stacktrace brute ni exception SQL affichée. |
| **Accès refusé** | Boutons d'action désactivés si l'utilisateur n'a pas le droit et gestion propre d'`UnauthorizedException` avec redirection sûre si besoin. |

### 9.3 Ergonomie et accessibilité de base
- Libellés explicites associés aux champs (`JLabel.setLabelFor(...)`), navigation clavier (`Tab`, `Enter` pour valider les formulaires, `Esc` pour fermer les `JDialog`).
- Confirmations modales (`JOptionPane.showConfirmDialog`) avant toute action destructive (`F2` suppression compte, `F3` suppression média, `F4` suppression catégorie, retrait d'un média d'une playlist).
- Largeur minimale de fenêtre raisonnable (`1024x680`) avec `JScrollPane` et `JSplitPane` redimensionnables.

---

## 10. Veille GitHub-First et audit des licences SPDX

Une vérification a été exécutée le 2026-12-29 avec `github-first-scout` (`scout.mjs`) et vérification Maven Central pour chacune des quatre dépendances retenues.

| Dépendance Maven | Version retenue | Dépôt GitHub vérifié | Activité & étoiles | Licence SPDX | Verdict | Rôle dans le projet |
|---|---|---|---|---|---|---|
| `org.postgresql:postgresql` | `42.7.15` | `pgjdbc/pgjdbc` | Actif (3 j), 1 755 étoiles | `BSD-2-Clause` | `SAFE_COMMERCIAL` (OK OSS & académique) | Pilote JDBC officiel PostgreSQL (`PreparedStatement`, `TIMESTAMPTZ`, `SQLSTATE`). |
| `com.formdev:flatlaf` | `3.8` | `JFormDesigner/FlatLaf` | Actif (0 j), 4 341 étoiles | `Apache-2.0` | `SAFE_COMMERCIAL` (OK OSS & académique) | Look and Feel moderne pour Java Swing (clair/sombre, composants nets). |
| `org.mindrot:jbcrypt` | `0.4` | `jeremyh/jBCrypt` (miroir historique) | Ancien (2 227 j), 599 étoiles | `ISC` (déclaré sur Maven Central) | `SAFE_COMMERCIAL` sous réserve documentée | Hachage adaptatif des mots de passe (`BCrypt.hashpw` / `checkpw`). |
| `org.junit.jupiter:junit-jupiter` | `6.1.3` (`test`) | `junit-team/junit-framework` | Actif (1 j), 7 074 étoiles | `EPL-2.0` | `CONDITIONAL_REVIEW` (OK en test / OSS) | Tests unitaires et d'intégration DAO/Service (portée `test` uniquement, JDK 17+). |

**Note de transparence sur `org.mindrot:jbcrypt`** :
- Le script `scout.mjs` signale `NOASSERTION` sur le dépôt miroir GitHub `jeremyh/jBCrypt` car le texte du fichier `LICENSE` (variante OpenBSD/ISC historique) n'est pas reconnu automatiquement par le parseur GitHub Licensee, et le dépôt miroir n'évolue plus (algorithme Blowfish/BCrypt figé et stable).
- Sur Maven Central, l'artefact `org.mindrot:jbcrypt:0.4` est explicitement publié sous licence **ISC** (permissive).
- Choix retenu pour L2 : conserver `org.mindrot:jbcrypt:0.4` car son API (`hashpw`, `checkpw`, `gensalt(12)`) tient en deux lignes faciles à comprendre et à expliquer en soutenance. Alternative maintenue si le groupe souhaite ultérieurement une bibliothèque plus active : `at.favre.lib:bcrypt` (Apache-2.0).

**Stratégie de réutilisation** : réutilisation directe des quatre bibliothèques standard ci-dessus via Maven, aucune réimplémentation maison de la cryptographie, du pilote SQL ou du thème Swing.

---

## 11. Décisions d'architecture (ADR synthétiques)

### ADR-001 : Héritage MLD en 1 table mère + 4 tables filles avec triggers XT
- **Date** : 2026-12-29
- **Contexte** : `MEDIA` possède 4 sous-types exclusifs (`IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`) avec des attributs propres. Le dictionnaire de données n'inclut aucune colonne discriminante `type_media`.
- **Options écartées** : (a) Table unique pleine de colonnes `NULL` (non fidèle au MCD et contraintes faibles) ; (b) Ajouter une colonne `type_media` hors dictionnaire.
- **Décision** : 1 table `media` + 4 tables filles liées par PK=FK `ON DELETE CASCADE`, complétées par des triggers d'exclusivité (`BEFORE`) et des `CONSTRAINT TRIGGER DEFERRABLE INITIALLY DEFERRED` de totalité (`AFTER`).
- **Conséquences** : Fidélité totale au dictionnaire de données et invariant `RG3` garanti par PostgreSQL. Contrepartie : l'insertion d'un média requiert une transaction JDBC atomique (`autoCommit = false`).

### ADR-002 : Interface Swing moderne via FlatLaf et vues modulaires
- **Date** : 2026-12-29
- **Contexte** : Équipe de 4 étudiants L2 devant développer `F1..F7` en parallèle sans conflit Git, avec une interface soignée.
- **Options écartées** : (a) Swing Metal par défaut (daté) ; (b) JavaFX (dépendances modulaires et configuration Maven/IDE plus délicates entre 4 machines hétérogènes) ; (c) Interface console (inadaptée à la prévisualisation d'images et filtres combinés).
- **Décision** : Swing + **FlatLaf 3.8** (`Apache-2.0`), un `JPanel` indépendant par fonctionnalité monté dans `MainFrame` via `CardLayout` / onglets.
- **Conséquences** : Démarrage `mvn` simple sans SDK JavaFX externe, conflits Git minimisés sur `view/`.

### ADR-003 : Stockage des binaires sur disque relatif (`./storage/<type>/<uuid>_<nom>`)
- **Date** : 2026-12-29
- **Contexte** : `README.md` interdit le stockage des fichiers binaires dans PostgreSQL et `CONTRIBUTING.md` interdit de versionner les médias lourds dans Git.
- **Options écartées** : (a) Colonnes `BYTEA` (alourdit la base et la RAM) ; (b) Stockage du chemin d'origine de l'utilisateur (liens cassés dès que l'utilisateur déplace ou supprime le fichier source).
- **Décision** : Copie vers `./storage/<type>/<uuid>_<nom>` avec enregistrement du chemin relatif normalisé dans `chemin_media`.
- **Conséquences** : Portabilité Windows/macOS/Linux, absence de collisions de noms grâce à l'UUID. Contrepartie : obligation de synchroniser suppression DB et suppression fichier.

### ADR-004 : Contrainte `UNIQUE (id_playlist, position) DEFERRABLE INITIALLY DEFERRED`
- **Date** : 2026-12-29
- **Contexte** : Permettre l'inversion ou le déplacement de médias dans une playlist (`RG7`) sans erreur de doublon temporaire lors des `UPDATE`.
- **Options écartées** : (a) Double passe passant par des positions négatives (contredit `CHECK (position >= 1)`) ; (b) Supprimer puis réinsérer toutes les lignes (risque de perte en cas d'erreur mal gérée).
- **Décision** : Utiliser la capacité native PostgreSQL `DEFERRABLE INITIALLY DEFERRED` vérifiée au `COMMIT`.
- **Conséquences** : Code `PlaylistService` simple et lisible, intégrité stricte assurée au `COMMIT`.

### ADR-005 : Gestion JDBC directe sans pool de connexions tiers
- **Date** : 2026-12-29
- **Contexte** : Application de bureau mono-utilisateur par instance connectée à un PostgreSQL local, en contexte L2 Java Avancé.
- **Options écartées** : HikariCP ou JPA/Hibernate (masquent le SQL/JDBC évalué en L2 et complexifient le code à expliquer en soutenance).
- **Décision** : `DatabaseConnection` encapsulant `DriverManager.getConnection(...)` avec `PreparedStatement` et `try-with-resources` systématiques.
- **Conséquences** : Zéro dépendance supplémentaire, contrôle pédagogique complet sur les transactions et requêtes SQL.

---

## 12. Sécurité (STRIDE / OWASP / JDBC) et matrice des risques

### 12.1 Analyse des menaces et contre-mesures

| Catégorie / Menace | Scénario concret | Gravité | Contre-mesure exigée (SQL / Java) |
|---|---|---|---|
| **Injection SQL** (Tampering / Info Disclosure) | Caractères `' OR 1=1 --` dans le titre, la recherche `F7` ou la connexion `F1`. | Critique | **100 % `PreparedStatement`**, zéro concaténation de chaînes dans le SQL. Clauses `type` et `ORDER BY` pilotées par `enum` Java fermées. Échappement des jokers `%`, `_`, `\` dans `ILIKE`. |
| **Authentification faible** (Spoofing) | Mots de passe stockés en clair ou hash MD5/SHA-1 rapide. | Critique | `PasswordUtil` via `jBCrypt` avec sel aléatoire et coût `12`. Jamais de journalisation de `mdp_user` ni de mot de passe en clair. Comparaison uniquement via `BCrypt.checkpw`. |
| **Élévation de privilèges** (Elevation of Privilege) | Un utilisateur s'inscrit en `ADMIN` (`F1`), ou un `MEMBRE` appelle un service `F2`/`F4`. | Critique | Rôle forcé à `MEMBRE` dans `AuthService.inscrire`. Contrôle `requireAdmin()` côté `service` sur `F2` et `F4` (jamais seulement dans la vue). |
| **IDOR et fuite de médias privés** (Info Disclosure / Tampering) | Un `MEMBRE` tente de modifier/supprimer le média d'autrui (`RG10`), lire une playlist tierce (`RG6`) ou consulter un média `PRIVE` (`RG9`, `RG11`). | Critique | Filtre SQL systématique `(m.visibilite_media = 'PUBLIC' OR m.id_user = ? OR ? = 'ADMIN')` sur lectures ; `p.id_user = ?` sur playlists ; `AND (id_user = ? OR ? = 'ADMIN')` sur `UPDATE`/`DELETE` média et `F5`. |
| **Path Traversal & fichiers dangereux** (Tampering) | Nom de fichier importé contenant `../../` ou `chemin_media` altéré en base visant `/etc/passwd` ou `C:\Windows\...`. | Élevée | Nom réécrit en `<uuid>_<nom_assaini>`, vérification `resolved.startsWith(storageRootNormalized)`, liste blanche d'extensions `format_media`, pas d'exécution shell du fichier (uniquement `Desktop.open`). |
| **Déni de service local** (DoS) | Import d'un fichier de plusieurs Go saturant le disque ou la RAM. | Moyenne | Limite `storage.maxFileSizeBytes` (500 Mo par défaut) et copie en flux (`Files.copy`), lecture image hors EDT. |
| **Incohérence DB / Disque** (Integrity) | Échec SQL après copie fichier ou suppression DB sans nettoyage du fichier. | Moyenne | Suppression immédiate du fichier en cas de rollback à l'ajout. Suppression post-commit (`best-effort`) à la suppression de média (`F3`) ou de compte (`RG13`). |
| **Fuite de secrets ou d'erreurs internes** (Info Disclosure) | Identifiants PostgreSQL poussés dans Git ; stacktrace SQL affichée à l'écran. | Élevée | `db.properties` et `storage/` dans `.gitignore` ; `db.properties.example` sans secret. Traduction propre des `SQLSTATE` dans `service`. |
| **Blocage d'administration** (Availability) | Suppression ou rétrogradation du dernier compte `ADMIN`. | Moyenne | Dans `UtilisateurService`, comptage transactionnel (`SELECT COUNT(*) FROM utilisateur WHERE role_user = 'ADMIN'`) avant suppression ou rétrogradation ; blocage s'il ne reste qu'un seul `ADMIN`. |
| **Concurrence XT ou `position`** (Integrity) | Deux opérations simultanées insèrent deux sous-types sur le même `id_media` ou entrent en collision sur `contenir.position`. | Moyenne | `SELECT 1 FROM media ... FOR UPDATE` dans le trigger d'exclusivité + contrainte `UNIQUE (id_playlist, position) DEFERRABLE` + `SELECT ... FOR UPDATE` sur la playlist lors du réordonnancement. |

### 12.2 Exigences non fonctionnelles (NFR)
- **Performance locale** : liste et recherche sur 1 000 médias retournées en `< 200 ms` sur PostgreSQL local grâce aux index (`idx_media_user`, `idx_media_cat`, `idx_media_visibilite`, `idx_media_date_ajout`, `idx_etiqueter_tag`, `idx_contenir_media`).
- **Réactivité UI** : aucun gel de l'interface Swing lors du hachage BCrypt, de la copie fichier ou du chargement d'une image haute résolution (`SwingWorker` obligatoire).
- **Portabilité** : fonctionnement identique sous Windows, macOS et Linux avec JDK 17 ou 21, PostgreSQL 14+ et chemins relatifs `/`.
- **Maintenabilité académique** : classes courtes et lisibles, Javadoc (`@param`, `@return`, `@throws`) sur toute classe et méthode publique, zéro code mort ou incompris (`CONTRIBUTING.md`).
- **Résilience** : absence de crash brutal en cas de base arrêtée ou de fichier manquant sur le disque ; message explicite permettant à l'utilisateur de reprendre la main.

---

## 13. Plan de découpage en lots d'implémentation et de test

Le découpage opérationnel détaillé en User Stories (`US-00A` à `US-D3`, critères BDD Gherkin et planning en 3 Sprints) figure dans [ORGANISATION_USER_STORIES.md](./ORGANISATION_USER_STORIES.md). Le tableau ci-dessous synthétise les critères de validation techniques associés à chaque lot :

| Lot | Périmètre | Livrables principaux | Critères de validation essentiels (JUnit + Recette) |
|---|---|---|---|
| **Sprint 0** | Socle commun (4 membres) | `pom.xml`, `sql/01_schema.sql`, `db.properties.example`, `model/*`, `util/*`, `MainFrame` vide | Le DDL s'exécute sans erreur sur base vierge ; `mvn clean test` vert ; le trigger XT bloque double sous-type et absence de sous-type ; `PasswordUtil` et `StorageManager` testés (anti-traversal inclus). |
| **Lot A** | `F1` Comptes + `F2` Utilisateurs (13 pts) | `UtilisateurDAO`, `AuthService`, `UtilisateurService`, `AuthController`, `UserController`, `LoginView`, `RegisterView`, `ProfileView`, `AdminUsersView` | Inscription force `MEMBRE`, refuse e-mail en doublon insensible à la casse (`RG1`), hash BCrypt vérifié, gestion profil/session ; un `ADMIN` gère les rôles et supprime avec cascade DB + fichiers (`RG13`) sans pouvoir supprimer le dernier `ADMIN`. |
| **Lot B** | `F3` Médias & Stockage (14 pts) | `MediaDAO`, `MediaService`, `MediaController`, `MediaListView`, `MediaFormDialog`, `MediaDetailPanel` | Création atomique `media` + 1 sous-type (`RG3`), visibilité `PRIVE` par défaut (`RG9`), copie `./storage/<type>/` (`<= 255` car.), aperçu `IMAGE` / ouverture `Desktop.open`, `RG10` strict, rollback et suppression nettoyant le fichier disque. |
| **Lot C** | `F4` Catégories + `F5` Tags (12 pts) | `CategorieDAO`, `TagDAO`, `CategorieService`, `TagService`, `CategoryController`, `TagController`, `CategoriesView` | Catégories réservées `ADMIN`, unicité `nom_cat`, suppression bloquée si catégorie non vide (`RG12`) ; association zéro ou plusieurs tags (`RG5`), unicité `libelle_tag`, retrait soumis à `RG10`. |
| **Lot D** | `F6` Playlists + `F7` Recherche (13 pts) | `PlaylistDAO`, `SearchDAO`, `PlaylistService`, `SearchService`, `PlaylistController`, `SearchController`, `PlaylistsView`, `SearchView` | Accès propriétaire strict sur playlists (`RG6`), refus d'ajout média non consultable (`RG11`) ou doublon (`RG8`), réordonnancement atomique (`RG7`), masquage dynamique d'un média passé privé (`RG11`) ; recherche multicritère combinée sans concaténation SQL (`RG9`). |

### Exigences transverses de clôture (`CONTRIBUTING.md`)
- Respect strict des branches `feature/f1-comptes` à `feature/f7-recherche` et relecture PR par au moins un autre membre.
- Chaque étudiant maîtrise intégralement les classes, requêtes SQL et règles de gestion de ses PR pour la soutenance.
- Aucun secret (`db.properties`, `.env`), aucun binaire multimédia (`storage/`) et aucun fichier d'IDE commité dans Git.
- Javadoc complète sur les classes et méthodes publiques ; exécution de `mvn clean test` verte avant chaque fusion sur `main`.

---

## 14. Glossaire

| Terme | Définition |
|---|---|
| **BCrypt** | Algorithme adaptatif de hachage de mot de passe intégrant un sel aléatoire et un facteur de coût réglable. |
| **DAO** | *Data Access Object* : classe dédiée aux échanges SQL avec la base de données. |
| **DEFERRABLE** | Propriété PostgreSQL permettant de reporter la vérification d'une contrainte ou d'un trigger à la fin de la transaction (`COMMIT`). |
| **DTO** | *Data Transfer Object* : objet léger transportant des données entre couches (ex. `SearchCriteria`, `PlaylistItem`). |
| **EDT** | *Event Dispatch Thread* : thread unique de Swing chargé du rendu graphique et du traitement des événements UI. |
| **FK / PK** | *Foreign Key* (clé étrangère) et *Primary Key* (clé primaire). |
| **JDBC** | *Java Database Connectivity* : API standard Java d'accès aux bases relationnelles. |
| **MCD / MLD** | Modèle Conceptuel de Données (Merise) et Modèle Logique de Données (relationnel). |
| **Path Traversal** | Vulnérabilité permettant de lire ou supprimer des fichiers hors du dossier autorisé via des séquences `../`. |
| **POJO** | *Plain Old Java Object* : classe métier Java simple sans dépendance à un framework. |
| **SPDX** | Identifiant normalisé de licence logicielle open source (ex. `Apache-2.0`, `BSD-2-Clause`, `ISC`, `EPL-2.0`). |
| **SQLSTATE** | Code standardisé à 5 caractères retourné par PostgreSQL pour qualifier une erreur SQL. |
| **XT** | Contrainte Merise d'héritage *Exclusif* (au plus un sous-type) et *Total* (au moins un sous-type), donc exactement un sous-type. |

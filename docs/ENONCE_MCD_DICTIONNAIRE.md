# Énoncé, Modèle Conceptuel de Données (MCD) et Dictionnaire de données

**Projet** : Application de gestion de contenu multimédia (Groupe 12)
**Formation** : L2 Informatique, module Java avancé
**Version** : 2.1 (évolution modulaire `F1` à `F14`, `RG1` à `RG21` et sécurité d'inscription en ligne SMTP TLS)
**Date** : 2027-01-01
**Documents liés** : [CDC.md](./CDC.md), [README.md](../README.md), [CONTRIBUTING.md](../CONTRIBUTING.md)

---

## 1. Énoncé

### 1.1 Contexte
Les fichiers multimédias (images, vidéos, audios et documents) sont fréquemment dispersés entre plusieurs dossiers, supports amovibles et appareils. Sans outil centralisé, il devient difficile de les classer, de les retrouver rapidement, de suivre les contenus utiles ou consultés, de les partager de façon contrôlée et d'éviter les suppressions définitives accidentelles.

### 1.2 Objectif
Concevoir et développer en **Java** (interface graphique **Swing** habillée avec **FlatLaf**) une application de bureau adossée à une base de données **PostgreSQL** et à un stockage local de fichiers, permettant aux utilisateurs de centraliser, organiser, partager, évaluer, rechercher et consulter leurs contenus multimédias au sein d'une **architecture modulaire à isolation des pannes**.

### 1.3 Acteurs
- **Membre** (`role_user = 'MEMBRE'`) : gère son profil, ses propres médias (ajout, import assisté, modification, visibilité, partage ciblé, mise à la corbeille, restauration, suppression définitive), ses tags sur ses médias, ses playlists, ses favoris, ses évaluations, son historique personnel, ses recherches et les statistiques sur les contenus auxquels il a accès.
- **Administrateur** (`role_user = 'ADMIN'`) : dispose des droits d'un membre, gère en plus les comptes utilisateurs et les rôles (`F2`), les catégories (`F4`), l'ensemble des médias (actifs et en corbeille), et peut modérer tout commentaire (`F12`). Conformément à `RG6` et `RG16`, il n'accède ni aux playlists ni à l'historique personnel des autres utilisateurs.

### 1.4 Fonctionnalités (`F1` à `F14`)

| N° | Module | Fonctionnalités | Acteur |
|---|---|---|---|
| **F1** | Comptes | S'inscrire en ligne (avec vérification par e-mail), se connecter, se déconnecter, modifier son profil, réinitialiser son mot de passe | Tous |
| **F2** | Utilisateurs | Consulter et supprimer des comptes, attribuer un rôle | Administrateur |
| **F3** | Médias | Ajouter, consulter, modifier, supprimer un média, choisir sa visibilité (public ou privé) | Tous |
| **F4** | Catégories | Créer, modifier, supprimer une catégorie | Administrateur |
| **F5** | Tags | Associer ou retirer des mots-clés sur un média | Tous |
| **F6** | Playlists | Créer une playlist, y ajouter, retirer et ordonner des médias | Tous |
| **F7** | Recherche | Chercher et filtrer par titre, type, catégorie, tag ou date | Tous |
| **F8** | Favoris | Marquer ou retirer un média consultable en favori et consulter ses favoris | Tous |
| **F9** | Partage ciblé | Accorder ou révoquer l'accès en lecture à un média privé pour un membre désigné | Tous |
| **F10** | Statistiques | Consulter les indicateurs (répartition par type et catégorie, volume occupé, médias les plus consultés et mieux notés) | Tous |
| **F11** | Historique | Enregistrer automatiquement les consultations de médias, afficher et vider son historique | Tous |
| **F12** | Évaluations | Attribuer, modifier ou supprimer une note (1 à 5) et un commentaire sur un média consultable | Tous |
| **F13** | Corbeille | Placer un média à la corbeille, le restaurer ou le supprimer définitivement | Tous |
| **F14** | Import assisté | Importer un fichier par glisser-déposer avec pré-remplissage automatique des métadonnées détectables | Tous |

### 1.5 Règles de gestion (`1` à `21`)

1. Chaque utilisateur a un seul rôle et une adresse e-mail unique.
2. Un média est ajouté par un seul utilisateur.
3. Un média est d'un seul type : image, vidéo, audio ou document.
4. Un média appartient à une et une seule catégorie.
5. Un média peut porter zéro ou plusieurs tags.
6. Une playlist appartient à un seul utilisateur, qui seul y a accès.
7. Une playlist contient zéro ou plusieurs médias, dans un ordre défini.
8. Un média apparaît au maximum une fois dans une même playlist.
9. Le propriétaire choisit la visibilité de son média : public ou privé (`PRIVE` par défaut). Un média public actif est consultable par tous les utilisateurs connectés ; un média privé actif est consultable par son propriétaire, l'administrateur et les membres bénéficiaires d'un partage ciblé.
10. Un membre ne modifie, ne partage, ne place à la corbeille et ne supprime que ses propres médias (l'administrateur dispose de ces droits sur tous les médias et peut modérer tout commentaire).
11. Un utilisateur ne peut ajouter à ses playlists ou à ses favoris que les médias actifs qu'il a le droit de consulter. Un média devenu inaccessible ou placé à la corbeille n'y est plus affiché.
12. Une catégorie qui contient des médias (actifs ou dans la corbeille) ne peut pas être supprimée.
13. La suppression d'un compte entraîne celle de ses médias, playlists, favoris, partages, évaluations et historiques de consultation.
14. Le propriétaire d'un média privé peut accorder ou révoquer à tout moment un partage ciblé en lecture seule vers un autre utilisateur existant (hors lui-même), au maximum une fois par couple `(utilisateur, média)`.
15. Un utilisateur peut marquer un média consultable en favori au maximum une fois.
16. Chaque ouverture d'un média par un utilisateur met à jour son historique personnel de consultation (`date_consult` et compteur `nb_consult`). L'historique d'un utilisateur n'est visible que par lui-même.
17. Un utilisateur peut déposer au maximum une évaluation (`note_eval` entière de 1 à 5 et `commentaire_eval` facultatif) par média actif qu'il a le droit de consulter.
18. La mise à la corbeille d'un média est une suppression logique réversible (`date_suppression` renseignée) : un média en corbeille est exclu des recherches, playlists, favoris, partages et statistiques courantes jusqu'à sa restauration ou sa suppression physique définitive.
19. Lors d'un import assisté (glisser-déposer ou sélecteur), les métadonnées détectées automatiquement (titre initial, extension, taille, dimensions d'image, nombre de pages PDF) restent modifiables manuellement en cas de format non reconnu.
20. L'application est découpée en modules fonctionnels isolés autour d'un noyau commun : toute erreur d'exécution ou désactivation d'un module est confinée à son panneau sans interrompre les autres modules.
21. Tout compte créé en ligne doit valider son adresse e-mail par un code OTP à usage unique (6 chiffres générés via `SecureRandom`, transmis par SMTP TLS, stocké uniquement sous forme d'empreinte SHA-256, expirant après 15 minutes et limité à 5 tentatives et 1 envoi par minute) avant d'ouvrir une session. La connexion applique une politique de mot de passe fort, un verrouillage temporaire de 15 minutes après 5 échecs consécutifs et des messages génériques anti-énumération.

### 1.6 Contraintes techniques
- **Langage et interface** : Java (JDK 17 ou 21), Swing avec thème FlatLaf (`Apache-2.0`), exécution hors EDT via `SwingWorker`.
- **Gestion de build** : Apache Maven 3.8+ (tests JUnit Jupiter 6.x nécessitant `maven-surefire-plugin >= 3.0.0`).
- **Base de données** : PostgreSQL 14+ accédé via JDBC (`org.postgresql:postgresql`, `BSD-2-Clause`) et exclusivement par requêtes paramétrées `PreparedStatement`.
- **Sécurité** : mots de passe stockés exclusivement sous forme hachée BCrypt (`org.mindrot:jbcrypt`, `ISC`), codes OTP hachés SHA-256 et comparés en temps constant (`MessageDigest.isEqual`), envoi SMTP sécurisé via **Angus Mail / Jakarta Mail** (`org.eclipse.angus:angus-mail:2.0.5`, `EDL-1.0` / `EPL-2.0`) en `STARTTLS`/`SMTPS` avec vérification d'identité du certificat serveur, zéro secret ni média lourd versionné dans Git.
- **Stockage physique** : la base conserve uniquement le chemin relatif portable (`./storage/<type>/<uuid>_<nom>`) et les métadonnées, jamais les binaires.
- **Extraction PDF optionnelle (`F14`)** : `org.apache.pdfbox:pdfbox:3.0.7` (`Apache-2.0`), encapsulée derrière un extracteur tolérant aux pannes (repli sur saisie manuelle si le PDF est chiffré ou illisible).
- **Architecture modulaire (`RG20`)** : micro-noyau `core/` + modules verticaux indépendants `modules/*`, isolation des erreurs UI par `SafeModulePanel`, isolation des événements par `AppEventBus`, activation/désactivation par drapeaux dans `app.properties` (`FeatureFlags`).

### 1.7 Justifications fonctionnelles et techniques
- **Justification fonctionnelle des ajouts `F8` à `F14`** : le socle `F1` à `F7` permet de stocker et rechercher des fichiers, mais une médiathèque réelle exige aussi le repérage rapide (`F8` favoris, `F11` historique), la collaboration maîtrisée sans exposer un fichier à tous (`F9` partage ciblé), le retour qualitatif (`F12` évaluations), le pilotage global (`F10` statistiques), le filet de sécurité contre l'effacement accidentel (`F13` corbeille logique) et la réduction du temps de saisie (`F14` import assisté).
- **Justification technique de l'architecture modulaire (`RG20`)** : avec 4 étudiants développant 14 fonctionnalités en parallèle, l'isolation en modules verticaux évite les conflits Git, facilite les tests unitaires par lot (Lots A, B, C, D) et empêche qu'un défaut dans un module secondaire (ex. `stats`, `history` ou extraction PDF) ne bloque les modules critiques (`auth`, `media`).
- **Justification du modèle relationnel sans redondance binaire** : la séparation métadonnées PostgreSQL / fichiers sur disque réduit la taille des sauvegardes SQL, préserve les performances des requêtes de recherche/statistiques et respecte la portabilité multi-OS via les chemins relatifs.

---

## 2. Modèle Conceptuel de Données (MCD)

### 2.1 Schéma graphique en notation Merise

![Modèle Conceptuel de Données (MCD) en notation Merise](./mcd_merise.svg)

### 2.2 Entités et identifiants
Les identifiants primaires sont présentés en **gras et soulignés** (`<u>**identifiant**</u>`). Les quatre entités spécialisées (`IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`) héritent de l'identifiant `id_media` de `MEDIA` selon une contrainte d'héritage **XT** (exclusif et total : un média appartient à exactement un sous-type).

- **UTILISATEUR** : <u>**id_user**</u>, nom_user, email_user, mdp_user, role_user, email_verifie, echecs_connexion, verrouille_jusqua
- **VERIFICATION_COMPTE** : <u>**id_verif**</u>, code_hash, type_verif, date_expiration, nb_tentatives, utilise, date_envoi
- **MEDIA** : <u>**id_media**</u>, titre_media, desc_media, chemin_media, format_media, taille_media, date_ajout, visibilite_media, date_suppression
  - **IMAGE** *(sous-type XT de `MEDIA`)* : largeur_img, hauteur_img
  - **VIDEO** *(sous-type XT de `MEDIA`)* : duree_video, resolution_video
  - **AUDIO** *(sous-type XT de `MEDIA`)* : duree_audio, artiste_audio
  - **DOCUMENT** *(sous-type XT de `MEDIA`)* : nb_pages
- **CATEGORIE** : <u>**id_cat**</u>, nom_cat
- **TAG** : <u>**id_tag**</u>, libelle_tag
- **PLAYLIST** : <u>**id_playlist**</u>, nom_playlist, date_creation

### 2.3 Tableau des 10 associations

| Association | Entité 1 (cardinalités) | Entité 2 (cardinalités) | Attributs portés | Règles associées |
|---|---|---|---|---|
| **VERIFIER** | `UTILISATEUR` (`0,n`) | `VERIFICATION_COMPTE` (`1,1`) | Aucun | `RG13`, `RG21` |
| **AJOUTER** | `UTILISATEUR` (`0,n`) | `MEDIA` (`1,1`) | Aucun | `RG2`, `RG10`, `RG13` |
| **CLASSER** | `MEDIA` (`1,1`) | `CATEGORIE` (`0,n`) | Aucun | `RG4`, `RG12` |
| **ETIQUETER** | `MEDIA` (`0,n`) | `TAG` (`0,n`) | Aucun | `RG5` |
| **CREER** | `UTILISATEUR` (`0,n`) | `PLAYLIST` (`1,1`) | Aucun | `RG6`, `RG13` |
| **CONTENIR** | `PLAYLIST` (`0,n`) | `MEDIA` (`0,n`) | `position` | `RG7`, `RG8`, `RG11`, `RG18` |
| **PARTAGER** | `UTILISATEUR` (`0,n`) | `MEDIA` (`0,n`) | `date_partage` | `RG9`, `RG10`, `RG13`, `RG14`, `RG18` |
| **FAVORISER** | `UTILISATEUR` (`0,n`) | `MEDIA` (`0,n`) | `date_favori` | `RG11`, `RG13`, `RG15`, `RG18` |
| **CONSULTER** | `UTILISATEUR` (`0,n`) | `MEDIA` (`0,n`) | `date_consult`, `nb_consult` | `RG13`, `RG16`, `RG18` |
| **EVALUER** | `UTILISATEUR` (`0,n`) | `MEDIA` (`0,n`) | `note_eval`, `commentaire_eval`, `date_eval` | `RG10`, `RG13`, `RG17`, `RG18` |

### 2.4 Justifications Merise
- **Héritage `XT` de `MEDIA`** : `IMAGE`, `VIDEO`, `AUDIO` et `DOCUMENT` partagent 9 attributs communs mais possèdent des attributs spécifiques disjoints. Un héritage exclusif et total (`XT`) évite les attributs nuls en cascade et garantit conceptuellement `RG3` (un seul type par média). Aucune colonne discriminante `type_media` n'est ajoutée afin de respecter strictement le dictionnaire.
- **Unicité par couple `(UTILISATEUR, MEDIA)` sur les 4 nouvelles associations** : `PARTAGER` (`RG14`), `FAVORISER` (`RG15`), `CONSULTER` (`RG16`) et `EVALUER` (`RG17`) sont modélisées comme des associations binaires `0,n - 0,n` sans entité artificielle superflue. En relationnel, leur clé primaire composite `(id_user, id_media)` garantit directement l'unicité de chaque couple.
- **Agrégation de l'historique dans `CONSULTER`** : le choix de stocker `date_consult` (dernière visite) et `nb_consult` (compteur incrémenté) plutôt qu'une ligne par clic limite le volume de la base et répond directement à `F10` (médias les plus consultés) et `F11` (historique récent).
- **Suppression logique (`date_suppression`) sur `MEDIA`** : ajouter un attribut facultatif `date_suppression` évite de créer une table archive dupliquant les 4 sous-types et préserve toutes les associations (`ETIQUETER`, `CONTENIR`, `PARTAGER`, `FAVORISER`, `CONSULTER`, `EVALUER`) pour une restauration intégrale immédiate (`RG18`).
- **Auto-exclusion sur `PARTAGER` (`RG14`)** : Merise n'exprime pas directement une inégalité entre un identifiant lié via `AJOUTER` et un identifiant lié via `PARTAGER` ; cette règle métier est documentée en contrainte complémentaire et appliquée par un trigger SQL et par le service `modules.sharing`.
- **Conservation de `CLASSER` en `1,1`** : tout média (actif ou en corbeille) conserve sa catégorie unique (`RG4`), d'où le blocage de suppression de toute catégorie référencée (`RG12`).

---

## 3. Dictionnaire de données

### 3.1 Légende des types
- **`A`** : Alphabétique (lettres uniquement, ici valeurs énumérées en majuscules).
- **`AN`** : Alphanumérique (lettres, chiffres, espaces, ponctuation et caractères spéciaux).
- **`N`** : Numérique (nombre entier).
- **`D`** : Date (jour, mois, année).
- **`DH`** : Date et heure (horodatage complet avec fuseau horaire en base PostgreSQL).

### 3.2 Tableau complet des attributs

| Code | Désignation | Type | Taille | Contrainte | Exemple | Appartient à |
|---|---|---|---|---|---|---|
| `id_user` | Identifiant de l'utilisateur | `N` | `10` | PK, auto-généré, obligatoire | `1` | `UTILISATEUR` |
| `nom_user` | Nom d'affichage de l'utilisateur | `AN` | `100` | Obligatoire, non vide | `Alice Martin` | `UTILISATEUR` |
| `email_user` | Adresse e-mail de connexion | `AN` | `255` | Obligatoire, unique (insensible à la casse), format e-mail | `alice.martin@ecole.fr` | `UTILISATEUR` |
| `mdp_user` | Empreinte du mot de passe | `AN` | `100` | Obligatoire, hachage BCrypt uniquement (jamais en clair) | `$2a$12$...` | `UTILISATEUR` |
| `role_user` | Rôle unique de l'utilisateur | `A` | `10` | Obligatoire, `ADMIN` ou `MEMBRE`, défaut `MEMBRE` | `MEMBRE` | `UTILISATEUR` |
| `email_verifie` | Indicateur d'adresse e-mail confirmée | `A` | `5` | Booléen (`BOOLEAN`), obligatoire, défaut `FALSE` | `TRUE` | `UTILISATEUR` |
| `echecs_connexion` | Compteur d'échecs de connexion consécutifs | `N` | `3` | Obligatoire, `>= 0`, défaut `0` | `0` | `UTILISATEUR` |
| `verrouille_jusqua` | Fin du verrouillage temporaire anti brute-force | `DH` | `-` | Facultatif, `NULL` si compte non verrouillé | `01/01/2027 11:00` | `UTILISATEUR` |
| `id_verif` | Identifiant de la demande de vérification | `N` | `10` | PK, auto-généré, obligatoire | `14` | `VERIFICATION_COMPTE` |
| `code_hash` | Empreinte SHA-256 du code OTP (6 chiffres) | `AN` | `64` | Obligatoire, hexadécimal (jamais en clair) | `a665a459...` | `VERIFICATION_COMPTE` |
| `type_verif` | Objet du code de vérification | `A` | `16` | Obligatoire, `INSCRIPTION` ou `RESET_MDP` | `INSCRIPTION` | `VERIFICATION_COMPTE` |
| `date_expiration` | Date et heure d'expiration du code | `DH` | `-` | Obligatoire (`+15 min` après émission) | `01/01/2027 10:45` | `VERIFICATION_COMPTE` |
| `nb_tentatives` | Nombre d'essais saisis sur ce code | `N` | `2` | Obligatoire, entre `0` et `5`, défaut `0` | `1` | `VERIFICATION_COMPTE` |
| `utilise` | Indique si le code a déjà été consommé | `A` | `5` | Booléen (`BOOLEAN`), obligatoire, défaut `FALSE` | `FALSE` | `VERIFICATION_COMPTE` |
| `date_envoi` | Date et heure d'envoi du courriel OTP | `DH` | `-` | Obligatoire, automatique (`CURRENT_TIMESTAMP`) | `01/01/2027 10:30` | `VERIFICATION_COMPTE` |
| `id_media` | Identifiant du média | `N` | `10` | PK, auto-généré, obligatoire | `42` | `MEDIA` |
| `titre_media` | Titre du média | `AN` | `200` | Obligatoire, non vide | `Cours Java Avancé` | `MEDIA` |
| `desc_media` | Description du média | `AN` | `Texte` | Facultatif | `Support du chapitre 3 sur JDBC` | `MEDIA` |
| `chemin_media` | Chemin relatif du fichier sur disque | `AN` | `500` | Obligatoire, unique, relatif à `./storage/` | `./storage/document/9c1b_cours.pdf` | `MEDIA` |
| `format_media` | Format (extension) du fichier | `AN` | `20` | Obligatoire, liste blanche en minuscules | `pdf` | `MEDIA` |
| `taille_media` | Taille du fichier en octets | `N` | `19` | Obligatoire, `> 0` (`BIGINT`, max configurable 500 Mo) | `2458624` | `MEDIA` |
| `date_ajout` | Date et heure d'ajout du média | `DH` | `-` | Obligatoire, automatique (`CURRENT_TIMESTAMP`) | `05/12/2026 10:15` | `MEDIA` |
| `visibilite_media` | Niveau de visibilité du média | `A` | `10` | Obligatoire, `PUBLIC` ou `PRIVE`, défaut `PRIVE` | `PRIVE` | `MEDIA` |
| `date_suppression` | Date et heure de mise à la corbeille | `DH` | `-` | Facultatif, `NULL` par défaut (média actif), renseigné en corbeille | `15/12/2026 18:20` | `MEDIA` |
| `largeur_img` | Largeur de l'image en pixels | `N` | `10` | Obligatoire, `> 0` | `1920` | `IMAGE` |
| `hauteur_img` | Hauteur de l'image en pixels | `N` | `10` | Obligatoire, `> 0` | `1080` | `IMAGE` |
| `duree_video` | Durée de la vidéo en secondes | `N` | `10` | Obligatoire, `>= 0` | `185` | `VIDEO` |
| `resolution_video` | Résolution de la vidéo | `AN` | `30` | Obligatoire, non vide | `1920x1080` | `VIDEO` |
| `duree_audio` | Durée de l'audio en secondes | `N` | `10` | Obligatoire, `>= 0` | `240` | `AUDIO` |
| `artiste_audio` | Artiste ou auteur de l'audio | `AN` | `150` | Facultatif | `Conférence L2` | `AUDIO` |
| `nb_pages` | Nombre de pages du document | `N` | `10` | Obligatoire, `> 0` | `24` | `DOCUMENT` |
| `id_cat` | Identifiant de la catégorie | `N` | `10` | PK, auto-généré, obligatoire | `3` | `CATEGORIE` |
| `nom_cat` | Nom de la catégorie | `AN` | `100` | Obligatoire, unique (insensible à la casse), non vide | `Cours` | `CATEGORIE` |
| `id_tag` | Identifiant du tag | `N` | `10` | PK, auto-généré, obligatoire | `7` | `TAG` |
| `libelle_tag` | Libellé du mot-clé | `AN` | `60` | Obligatoire, unique (insensible à la casse), non vide | `jdbc` | `TAG` |
| `id_playlist` | Identifiant de la playlist | `N` | `10` | PK, auto-généré, obligatoire | `5` | `PLAYLIST` |
| `nom_playlist` | Nom de la playlist | `AN` | `150` | Obligatoire, non vide | `Révisions Java` | `PLAYLIST` |
| `date_creation` | Date de création de la playlist | `D` | `-` | Obligatoire, automatique (`CURRENT_DATE`) | `06/12/2026` | `PLAYLIST` |
| `position` | Rang du média dans la playlist | `N` | `10` | Obligatoire, `>= 1`, unique par `id_playlist` (`DEFERRABLE`) | `1` | `CONTENIR` |
| `date_partage` | Date et heure d'octroi du partage ciblé | `DH` | `-` | Obligatoire, automatique (`CURRENT_TIMESTAMP`) | `06/12/2026 14:10` | `PARTAGER` |
| `date_favori` | Date et heure d'ajout en favori | `DH` | `-` | Obligatoire, automatique (`CURRENT_TIMESTAMP`) | `06/12/2026 15:00` | `FAVORISER` |
| `date_consult` | Date et heure de la dernière consultation | `DH` | `-` | Obligatoire, automatique (`CURRENT_TIMESTAMP`) | `07/12/2026 09:30` | `CONSULTER` |
| `nb_consult` | Nombre cumulé de consultations | `N` | `10` | Obligatoire, `> 0`, défaut `1` | `4` | `CONSULTER` |
| `note_eval` | Note attribuée au média | `N` | `1` | Obligatoire, entier entre `1` et `5` | `5` | `EVALUER` |
| `commentaire_eval` | Commentaire associé à la note | `AN` | `500` | Facultatif | `Très clair` | `EVALUER` |
| `date_eval` | Date et heure de l'évaluation | `DH` | `-` | Obligatoire, automatique (`CURRENT_TIMESTAMP`) | `07/12/2026 09:35` | `EVALUER` |

### 3.3 Justifications de typage
- **`taille_media` en `N (19)` (`BIGINT` PostgreSQL)** : un entier 32 bits (`INTEGER`) déborde au-delà de 2,14 Go. `BIGINT` (64 bits) évite tout risque de dépassement sur des fichiers vidéo haute définition tout en permettant les sommes exactes de volume dans `F10`.
- **`mdp_user` en `AN (100)`** : une empreinte BCrypt occupe 60 caractères fixes ; la taille `100` laisse une marge confortable si la longueur du format évolue, tout en empêchant le stockage involontaire de textes démesurés.
- **`chemin_media` en `AN (500)`** : couvre un préfixe `./storage/<type>/`, un UUID de 36 caractères et un nom de fichier assaini (tronqué à 80 caractères), avec marge pour les évolutions de sous-dossiers.
- **`duree_video` et `duree_audio` en `N (10)` (secondes)** : le stockage entier simplifie le tri, le calcul de durées cumulées (`F10`) et l'affichage formaté `mm:ss` ou `hh:mm:ss` côté Swing.
- **`note_eval` en `N (1)` (`SMALLINT` + `CHECK (note_eval BETWEEN 1 AND 5)`)** : type compact adapté à une échelle de notation stricte de 1 à 5, facilitant le calcul exact de moyenne `AVG(note_eval)` dans `F10` et `F12`.
- **`commentaire_eval` en `AN (500)`** : longueur suffisante pour un avis constructif tout en évitant les textes disproportionnés dans les tableaux et fiches Swing.
- **Horodatages `DH` (`TIMESTAMPTZ`) vs Date `D` (`DATE`)** : `date_ajout`, `date_suppression`, `date_partage`, `date_favori`, `date_consult` et `date_eval` requièrent la précision à la seconde pour le tri chronologique et l'historique ; `date_creation` d'une playlist n'exige que la date calendaire (`DATE`).
- **`role_user` et `visibilite_media` en `A (10)` avec `CHECK`** : choix lisible dans PostgreSQL sans dépendance à un `ENUM` natif rigide, simple à mapper vers les énumérations Java `RoleUser` et `VisibiliteMedia`.

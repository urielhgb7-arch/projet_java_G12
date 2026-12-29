# Organisation et Découpage des User Stories - Projet Java Avancé

## 1. Vue d'ensemble du Projet et Répartition d'Équipe

Le projet académique de L2 Java Avancé (Groupe 12) consiste en la réalisation d'une application de gestion de contenu multimédia en Java (Swing, JDBC, PostgreSQL). L'équipe est composée de 4 étudiants. 

Afin de garantir un apprentissage homogène et de satisfaire aux exigences de la soutenance, **aucun lot n'est assigné nominativement à l'avance**. L'équipe se réunira pour répartir les 4 lots (Lot A, Lot B, Lot C, Lot D) suite au **Sprint 0 commun**. Chaque membre développera ses User Stories de bout en bout (de la couche DAO jusqu'à la Vue Swing, en passant par le Service et le Contrôleur) et devra être capable d'expliquer chaque ligne de son code en soutenance.

### Tableau de Synthèse des Lots

| Lot | Intitulé du Lot | User Stories associées | Poids total |
| :--- | :--- | :--- | :--- |
| **Sprint 0** | Socle Technique et POJO | US-00A, US-00B | 5 points |
| **Lot A** | Comptes et Administration | US-A1, US-A2, US-A3, US-A4 | 13 points |
| **Lot B** | Médias, Héritage et Stockage | US-B1, US-B2, US-B3, US-B4 | 14 points |
| **Lot C** | Catégories, Tags et Métadonnées | US-C1, US-C2, US-C3, US-C4 | 12 points |
| **Lot D** | Playlists et Recherche Multicritère | US-D1, US-D2, US-D3 | 13 points |

### Tableau d'Affectation (À compléter en réunion d'équipe)

| Lot | Membre (Nom et Prénom) | Pseudo GitHub | Signature |
| :--- | :--- | :--- | :--- |
| **Lot A** | [À compléter] | [À compléter] | [À compléter] |
| **Lot B** | [À compléter] | [À compléter] | [À compléter] |
| **Lot C** | [À compléter] | [À compléter] | [À compléter] |
| **Lot D** | [À compléter] | [À compléter] | [À compléter] |

---

## 2. Règles Anti-Conflits Git et Gouvernance de Code

Pour éviter les conflits de fusion sur le dépôt GitHub (`urielhgb7-arch/projet_java_G12`), les règles suivantes sont strictement appliquées :
1. **Isolation des Vues** : Chaque lot dispose de ses propres panneaux dans l'interface Swing principale (`MainFrame` basé sur un `CardLayout` ou un système de navigation modulaire initialisé lors du Sprint 0). Aucun membre ne modifie le panneau d'un autre lot.
2. **Interfaces DAO Figées** : Les interfaces d'accès aux données et le gestionnaire de connexion unique (`DatabaseConnection`) sont figés dès la fin du Sprint 0. Toute modification d'une interface DAO partagée nécessite une validation collégiale.
3. **Branches de Fonctionnalités** : Chaque User Story est développée sur une branche dédiée nommée selon le format `feature/lot-x-us-xy` (par exemple, `feature/lot-a-us-a1`).
4. **Limite WIP (Work In Progress)** : Maximum 2 User Stories actives simultanément par membre pour éviter l'éparpillement et les fusions complexes.
5. **Revue de Code Obligatoire** : Toute fusion sur la branche principale `main` ou `develop` requiert au moins une relecture croisée par un autre membre de l'équipe.

---

## 3. Maîtrise Individuelle et Préparation à la Soutenance

Chaque étudiant doit maîtriser l'intégralité de son lot et savoir expliquer les points techniques suivants lors de la soutenance :
- **Lot A** : Requêtes SQL préparées (`PreparedStatement`), hachage sécurisé des mots de passe avec `jBCrypt`, gestion des sessions utilisateur en mémoire (`SessionContext`) et vérification des rôles (`ADMIN` vs `MEMBRE`).
- **Lot B** : Manipulation de l'héritage en base de données (tables mères et filles), gestion des flux binaires pour la copie de fichiers vers `./storage/<type>/`, et utilisation de `Desktop.getDesktop().open()` pour le lancement des lecteurs système.
- **Lot C** : Implémentation des relations N-M (association médias et tags via une table de jointure), gestion des contraintes d'intégrité référentielle et blocage de suppression en cas de dépendance active (`RG12`).
- **Lot D** : Gestion des positions ordonnées dans les playlists (`position`), requêtes SQL dynamiques pour la recherche multicritère combinant jointures et filtres temporels, et respect strict des règles de visibilité (`RG9`, `RG11`).

---

## 4. Backlog Détaillé des User Stories

### Sprint 0 : Socle Commun (Toute l'équipe, ~3-4 jours)

#### US-00A : Initialisation Maven et Infrastructure de Base
- **Poids** : 3 points
- **Récit** : En tant qu'équipe de développement, nous voulons initialiser le projet Maven avec les dépendances requises et la base de données afin de disposer d'un socle technique stable.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un environnement de développement Java 17 ou 21 et Maven installés,
  - **Quand** l'équipe configure le fichier `pom.xml` avec les dépendances PostgreSQL JDBC, FlatLaf, jBCrypt et JUnit 5,
  - **Alors** le projet compile sans erreur et le script SQL de création des tables (`schema.sql`) s'exécute avec succès sur PostgreSQL.
- **Couches et fichiers cibles** : `pom.xml`, `sql/schema.sql`, `sql/seed.sql`, `db.properties.example`, `util/DatabaseConnection.java`.

#### US-00B : Modèles POJO et Squelette de l'Interface
- **Poids** : 2 points
- **Récit** : En tant qu'équipe de développement, nous voulons structurer les classes POJO et le conteneur principal de l'application afin de répartir proprement le travail ultérieur.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** la base de données initialisée,
  - **Quand** les classes POJO (`Utilisateur`, hiérarchie `Media` avec ses sous-types, `Categorie`, `Tag`, `Playlist`) et le `MainFrame` à navigation modulaire sont écrits,
  - **Alors** l'application s'ouvre sur une interface Swing vide mais structurée en onglets ou panneaux isolés.
- **Couches et fichiers cibles** : `model/*` (`Utilisateur`, `Media`, `ImageMedia`, `VideoMedia`, `AudioMedia`, `DocumentMedia`, `Categorie`, `Tag`, `Playlist`, `PlaylistItem`), `util/SessionContext.java`, `view/MainFrame.java`.

---

### Lot A : Comptes, Authentification et Administration Utilisateurs

#### US-A1 : Inscription d'un Nouveau Membre
- **Poids** : 3 points
- **Module / Règles** : `F1`, `RG1`
- **Récit** : En tant que visiteur, je veux créer un compte utilisateur avec un e-mail unique et un mot de passe sécurisé afin d'accéder à l'application.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** que le visiteur se trouve sur l'écran d'inscription,
  - **Quand** il saisit un e-mail valide non encore utilisé et un mot de passe conforme,
  - **Alors** le mot de passe est haché avec jBCrypt, l'utilisateur est enregistré en base de données avec le rôle `MEMBRE`, et un message de confirmation s'affiche.
- **Couches Java impactées** : `dao/UtilisateurDAO`, `service/AuthService`, `util/PasswordUtil`, `controller/AuthController`, `view/auth/RegisterPanel`.

#### US-A2 : Connexion et Gestion de Session
- **Poids** : 3 points
- **Module / Règles** : `F1`
- **Récit** : En tant qu'utilisateur enregistré, je veux me connecter avec mes identifiants pour ouvrir une session active dans l'application.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un compte utilisateur existant,
  - **Quand** l'utilisateur saisit son e-mail et son mot de passe corrects dans l'écran de connexion,
  - **Alors** la session (`SessionContext`) est initialisée, le rôle (`MEMBRE` ou `ADMIN`) est reconnu, et l'interface principale adaptée s'ouvre.
- **Couches Java impactées** : `dao/UtilisateurDAO`, `service/AuthService`, `util/SessionContext`, `controller/AuthController`, `view/auth/LoginPanel`.

#### US-A3 : Consultation et Modification du Profil
- **Poids** : 2 points
- **Module / Règles** : `F1`
- **Récit** : En tant qu'utilisateur connecté, je veux modifier mes informations personnelles (nom, e-mail, mot de passe) afin de maintenir mon profil à jour.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un utilisateur connecté,
  - **Quand** il modifie ses champs de profil et valide,
  - **Alors** les modifications sont enregistrées en base de données après vérification de l'unicité de l'e-mail.
- **Couches Java impactées** : `dao/UtilisateurDAO`, `service/UtilisateurService`, `controller/ProfilController`, `view/account/ProfilPanel`.

#### US-A4 : Administration des Comptes
- **Poids** : 5 points
- **Module / Règles** : `F2`, `RG1`, `RG13`
- **Récit** : En tant qu'administrateur, je veux lister, modifier les rôles et supprimer les comptes utilisateurs afin de gérer la sécurité de la plateforme.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un utilisateur connecté avec le rôle `ADMIN`,
  - **Quand** il accède au panneau d'administration et supprime un compte utilisateur,
  - **Alors** le compte est supprimé en cascade avec ses médias et playlists associés (`RG13`), et les fichiers physiques correspondants sont purgés du stockage.
- **Couches Java impactées** : `dao/UtilisateurDAO`, `service/AdminUtilisateurService`, `util/StorageManager`, `controller/AdminUtilisateurController`, `view/admin/AdminUsersPanel`.

---

### Lot B : Gestion des Médias, Héritage et Stockage Fichiers

#### US-B1 : Ajout d'un Média avec Copie Physique
- **Poids** : 5 points
- **Module / Règles** : `F3`, `RG2`, `RG3`, `RG4`, `RG9`
- **Récit** : En tant qu'utilisateur connecté, je veux importer un fichier multimédia via un sélecteur pour l'enregistrer dans l'application.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un utilisateur connecté sélectionnant un fichier via `JFileChooser`,
  - **Quand** il valide l'importation en choisissant une catégorie et un type,
  - **Alors** le fichier est copié physiquement dans `./storage/<type>/`, une transaction JDBC insère l'entrée dans la table mère `media` et la table fille correspondante, et le média est défini comme `PRIVE` par défaut (`RG9`).
- **Couches Java impactées** : `dao/MediaDAO`, `service/MediaService`, `util/StorageManager`, `controller/MediaController`, `view/media/MediaUploadDialog`.

#### US-B2 : Consultation et Lecture d'un Média
- **Poids** : 3 points
- **Module / Règles** : `F3`, `RG9`
- **Récit** : En tant qu'utilisateur, je veux consulter la liste des médias accessibles et ouvrir un média pour le visionner ou l'écouter.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un média public ou un média privé dont l'utilisateur est propriétaire,
  - **Quand** l'utilisateur clique sur le média,
  - **Alors** une miniature Swing s'affiche pour les images, ou le lecteur système s'ouvre via `Desktop.getDesktop().open()` pour les vidéos, audios et documents.
- **Couches Java impactées** : `dao/MediaDAO`, `service/MediaService`, `controller/MediaController`, `view/media/MediaListPanel`, `view/media/MediaPreviewDialog`.

#### US-B3 : Modification des Métadonnées et de la Visibilité
- **Poids** : 3 points
- **Module / Règles** : `F3`, `RG10`
- **Récit** : En tant que propriétaire ou administrateur, je veux modifier le titre, la description ou la visibilité d'un média.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un média dont l'utilisateur est propriétaire (`RG10`) ou administrateur,
  - **Quand** il modifie la visibilité (passage de `PRIVE` à `PUBLIC`) ou les métadonnées et sauvegarde,
  - **Alors** les modifications sont immédiatement persistées en base de données.
- **Couches Java impactées** : `dao/MediaDAO`, `service/MediaService`, `controller/MediaController`, `view/media/MediaEditDialog`.

#### US-B4 : Suppression d'un Média
- **Poids** : 3 points
- **Module / Règles** : `F3`, `RG10`
- **Récit** : En tant que propriétaire ou administrateur, je veux supprimer un média pour l'effacer définitivement du système.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un média existant et un utilisateur propriétaire (`RG10`) ou administrateur,
  - **Quand** il demande la suppression du média,
  - **Alors** l'enregistrement est supprimé en base de données de manière transactionnelle et le fichier physique est effacé du dossier de stockage `./storage/`.
- **Couches Java impactées** : `dao/MediaDAO`, `service/MediaService`, `util/StorageManager`, `controller/MediaController`, `view/media/MediaListPanel`.

---

### Lot C : Catégories, Tags et Fiche Métadonnées

#### US-C1 : Gestion des Catégories par l'Administrateur
- **Poids** : 3 points
- **Module / Règles** : `F4`, `RG4`
- **Récit** : En tant qu'administrateur, je veux créer et modifier des catégories de médias pour structurer l'application.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un administrateur dans le panneau de gestion des catégories,
  - **Quand** il ajoute une nouvelle catégorie avec un nom unique,
  - **Alors** la catégorie est enregistrée et devient disponible dans les sélecteurs d'importation de médias.
- **Couches Java impactées** : `dao/CategorieDAO`, `service/CategorieService`, `controller/CategorieController`, `view/category/AdminCategoriesPanel`.

#### US-C2 : Suppression Sécurisée d'une Catégorie
- **Poids** : 3 points
- **Module / Règles** : `F4`, `RG12`
- **Récit** : En tant qu'administrateur, je veux supprimer une catégorie tout en m'assurant qu'elle ne contient aucun média actif.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** une catégorie associée à au moins un média,
  - **Quand** l'administrateur tente de supprimer cette catégorie,
  - **Alors** le système bloque l'opération et affiche un message d'erreur explicite conformément à la règle `RG12`.
- **Couches Java impactées** : `dao/CategorieDAO`, `service/CategorieService`, `controller/CategorieController`, `view/category/AdminCategoriesPanel`.

#### US-C3 : Création et Association de Tags
- **Poids** : 3 points
- **Module / Règles** : `F5`, `RG5`
- **Récit** : En tant qu'utilisateur, je veux associer des mots-clés (tags) à mes médias pour faciliter leur classement.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un média appartenant à l'utilisateur,
  - **Quand** il sélectionne ou crée de nouveaux tags pour les lier au média,
  - **Alors** les associations sont enregistrées dans la table de jointure.
- **Couches Java impactées** : `dao/TagDAO`, `service/TagService`, `controller/TagController`, `view/tag/MediaTagEditorPanel`.

#### US-C4 : Affichage et Retrait de Tags
- **Poids** : 3 points
- **Module / Règles** : `F5`
- **Récit** : En tant qu'utilisateur, je veux visualiser les badges de tags et de catégorie sur la fiche d'un média et pouvoir retirer un tag.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un média affichant ses tags,
  - **Quand** l'utilisateur retire un tag de la liste,
  - **Alors** le lien entre le média et le tag est supprimé en base de données et l'interface est actualisée.
- **Couches Java impactées** : `dao/TagDAO`, `service/TagService`, `controller/TagController`, `view/tag/MediaDetailMetadataPanel`.

---

### Lot D : Playlists Ordonnées et Recherche Multicritère

#### US-D1 : Gestion des Playlists Personnelles
- **Poids** : 3 points
- **Module / Règles** : `F6`, `RG6`
- **Récit** : En tant qu'utilisateur, je veux créer, renommer et supprimer mes propres playlists privées.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un utilisateur connecté,
  - **Quand** il crée une nouvelle playlist en lui donnant un nom,
  - **Alors** la playlist est créée et rattachée à son compte utilisateur.
- **Couches Java impactées** : `dao/PlaylistDAO`, `service/PlaylistService`, `controller/PlaylistController`, `view/playlist/PlaylistPanel`.

#### US-D2 : Gestion des Médias dans une Playlist
- **Poids** : 5 points
- **Module / Règles** : `F6`, `RG7`, `RG8`, `RG11`
- **Récit** : En tant qu'utilisateur, je veux ajouter, retirer et réordonner les médias de ma playlist sans doublon.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** une playlist personnelle,
  - **Quand** l'utilisateur ajoute un média accessible (`RG11`) et modifie son ordre via les boutons monter ou descendre,
  - **Alors** la position est mise à jour dans la table de liaison `contenir`, les doublons sont rejetés (`RG8`), et tout média devenu privé chez un autre propriétaire n'est plus affiché à la consultation (`RG11`).
- **Couches Java impactées** : `dao/PlaylistDAO`, `service/PlaylistService`, `controller/PlaylistController`, `view/playlist/PlaylistItemsPanel`.

#### US-D3 : Recherche et Filtrage Multicritère
- **Poids** : 5 points
- **Module / Règles** : `F7`, `RG9`
- **Récit** : En tant qu'utilisateur, je veux rechercher des médias en combinant plusieurs critères (titre, type, catégorie, tag, dates) tout en respectant les règles de visibilité.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** une base contenant divers médias publics et privés,
  - **Quand** l'utilisateur saisit des filtres de recherche multicritère,
  - **Alors** seuls les médias correspondant aux critères et respectant la visibilité autorisée (`RG9`) s'affichent dans les résultats.
- **Couches Java impactées** : `dao/RechercheMediaDAO`, `service/RechercheService`, `controller/RechercheController`, `view/search/SearchFilterPanel`.

---

## 5. Planning Recommandé en 3 Sprints

| Sprint | Objectif principal | Stories embarquées | Livrable vérifiable en fin de Sprint |
| :--- | :--- | :--- | :--- |
| **Sprint 0** (Jours 1 à 4) | Poser le socle commun sans conflit Git | `US-00A`, `US-00B` | Base PostgreSQL opérationnelle, `pom.xml` valide, POJO complets et `MainFrame` vide navigable. |
| **Sprint 1** (Semaine 1-2) | Livrer le coeur métier de chaque lot | `US-A1`, `US-A2`, `US-B1`, `US-B2`, `US-C1`, `US-C2`, `US-D1` | Inscription/connexion actives, catégories prêtes, import/lecture de médias fonctionnels et création de playlists. |
| **Sprint 2** (Semaine 2-3) | Compléter l'administration, les tags, l'ordre des playlists et la recherche | `US-A3`, `US-A4`, `US-B3`, `US-B4`, `US-C3`, `US-C4`, `US-D2`, `US-D3` | Application complète conforme aux 13 règles de gestion, recette croisée à 4 et préparation de soutenance. |

---

## 6. Definition of Ready (DoR) et Definition of Done (DoD)

### Definition of Ready (DoR)
Une User Story est prête à être développée si :
1. Son récit respecte la syntaxe standard (En tant que / Je veux / Afin de).
2. Les critères d'acceptation BDD Gherkin sont rédigés et validés.
3. Les règles de gestion associées (`RG*`) sont identifiées.
4. Son poids en points Fibonacci est défini (<= 5).

### Definition of Done (DoD)
Une User Story est considérée comme terminée si :
1. Le code source est implémenté proprement avec les blocs Doxygen requis.
2. Les tests unitaires et d'intégration associés sont écrits et passent avec succès.
3. L'interface Swing associée est fonctionnelle et respecte les contraintes ergonomiques.
4. Le code a fait l'objet d'une revue croisée et d'une fusion propre sur le dépôt Git.

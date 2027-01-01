# Organisation et Découpage des User Stories - Projet Java Avancé

## 1. Vue d'ensemble du Projet et Répartition d'Équipe

Le projet académique de L2 Java Avancé (Groupe 12) consiste en la réalisation d'une application de gestion de contenu multimédia en Java (Swing, JDBC, PostgreSQL). L'équipe est composée de 4 étudiants. 

Afin de garantir un apprentissage homogène et de satisfaire aux exigences de la soutenance, **aucun lot n'est assigné nominativement à l'avance**. L'équipe se réunira pour répartir les 4 lots (Lot A, Lot B, Lot C, Lot D) suite au **Sprint 0 commun**. Chaque membre développera ses User Stories de bout en bout (de la couche DAO jusqu'à la Vue Swing, en passant par le Service et le Contrôleur) et devra être capable d'expliquer chaque ligne de son code en soutenance.

### Tableau de Synthèse des Lots (Priorités P1 et P2)

| Lot | Intitulé du Lot | User Stories associées | Priorité | Poids total |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 0** | Micro-Noyau Modulaire & Base PostgreSQL (16 tables) | US-00A, US-00B | P1 (Socle) | 6 points |
| **Lot A** | Comptes sécurisés (OTP SMTP TLS), Admin & Partage | US-A1, US-A2, US-A3, US-A4, US-A5 | P1 & P2 | 19 points |
| **Lot B** | Médias, Import Drag & Drop & Corbeille | US-B1, US-B2, US-B3, US-B4 | P1 & P2 | 17 points |
| **Lot C** | Catégories, Tags, Évaluations & Stats | US-C1, US-C2, US-C3, US-C4 | P1 & P2 | 16 points |
| **Lot D** | Playlists, Favoris, Historique & Recherche | US-D1, US-D2, US-D3, US-D4 | P1 & P2 | 16 points |

### Tableau d'Affectation (À compléter en réunion d'équipe)

| Lot | Membre (Nom et Prénom) | Pseudo GitHub | Signature |
| :--- | :--- | :--- | :--- |
| **Lot A** | [À compléter] | [À compléter] | [À compléter] |
| **Lot B** | [À compléter] | [À compléter] | [À compléter] |
| **Lot C** | [À compléter] | [À compléter] | [À compléter] |
| **Lot D** | [À compléter] | [À compléter] | [À compléter] |

---

## 2. Architecture Modulaire et Isolation des Pannes (Zéro blocage entre les 4 membres)

Afin d'éviter tout conflit Git et d'empêcher qu'un bug dans un module ne plante l'application entière, le projet adopte une **Architecture Modulaire à Isolation des Pannes** structurée autour d'un micro-noyau et de modules indépendants.

### Structure des Paquets
- `core/` : Contient le micro-noyau, les POJO du domaine, le gestionnaire de connexion unique (`DatabaseConnection`), le bus d'événements (`AppEventBus`), le registre de modules (`ModuleRegistry`), le gestionnaire de configurations (`FeatureFlags` basé sur `app.properties`), et le composant pare-feu `SafeModulePanel`.
- `modules/<nom>/` : Contient les modules métiers indépendants (`modules.auth`, `modules.adminusers`, `modules.sharing`, `modules.media`, `modules.trash`, `modules.smartimport`, `modules.categories`, `modules.tags`, `modules.reviews`, `modules.stats`, `modules.playlist`, `modules.search`, `modules.favorites`, `modules.history`).

### Principes de Cloisonnement
1. **Zéro dépendance circulaire entre modules** : Un module ne peut appeler directement les classes d'un autre module. Toute communication inter-modules passe exclusivement par des événements publiés sur le bus global (`AppEventBus`).
2. **Isolation des Vues par `SafeModulePanel`** : Chaque module encapsule sa vue dans un conteneur `SafeModulePanel`. Si une exception non interceptée survient dans un onglet ou un panneau, le pare-feu isole l'erreur, affiche un message d'avertissement dans le panneau concerné, et maintient l'application globale parfaitement fonctionnelle.
3. **Activation par `FeatureFlags`** : Les fonctionnalités de base (`P1`, livrées lors des Sprints 1 et 2) sont activées par défaut. Les modules d'extension (`P2`, livrés lors du Sprint 3) sont activés ou désactivés dynamiquement via le fichier de configuration `app.properties`, permettant de livrer ou tester l'application de manière incrémentale.

---

## 3. Maîtrise Individuelle et Préparation à la Soutenance

Chaque étudiant doit maîtriser l'intégralité de son lot et savoir expliquer les points techniques suivants lors de la soutenance :
- **Lot A** : Requêtes SQL préparées (`PreparedStatement`), hachage sécurisé des mots de passe avec `jBCrypt`, vérification e-mail OTP (`SecureRandom`, SHA-256, `MessageDigest.isEqual`, SMTP `STARTTLS` via `angus-mail`), anti-brute-force (verrouillage 15 min après 5 échecs), gestion des sessions (`SessionContext`), et partage ciblé avec révocation immédiate (`RG14`, `RG21`).
- **Lot B** : Manipulation de l'héritage en base de données, gestion des flux binaires pour la copie vers `./storage/<type>`, mise en œuvre du glisser-déposer Swing (`TransferHandler`) avec extraction automatique des métadonnées (PDFBox, ImageIO), et logique de corbeille avec restauration (`RG18`).
- **Lot C** : Implémentation des relations N-M, gestion des contraintes d'intégrité référentielle, calcul des notes moyennes d'évaluation, et génération de tableaux de bord statistiques agrégés.
- **Lot D** : Gestion des positions ordonnées dans les playlists (`position`), requêtes SQL dynamiques pour la recherche multicritère, abonnement découplé aux événements d'ouverture de médias pour l'historique (`AppEventBus`), et gestion des favoris.

---

## 4. Backlog Détaillé des User Stories

### Sprint 0 : Micro-Noyau Modulaire & Base PostgreSQL (Commun, 6 pts)

#### US-00A : Initialisation Maven et DDL PostgreSQL Complet
- **Poids** : 3 points (`P1`)
- **Récit** : En tant qu'équipe de développement, nous voulons initialiser le projet Maven et le schéma de base de données PostgreSQL complet afin de disposer d'un socle technique robuste.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un environnement Java 17/21 et PostgreSQL,
  - **Quand** le fichier `pom.xml` (avec PostgreSQL JDBC, FlatLaf, jBCrypt, PDFBox, Angus Mail, JUnit) et le script DDL complet (16 tables incluant le socle, `verification_compte`, `partager`, `favoriser`, `consulter`, `evaluer`, les colonnes de sécurité `utilisateur` et `date_suppression` sur `media`) sont exécutés,
  - **Alors** le projet compile sans erreur et toutes les tables sont créées proprement en base de données.

#### US-00B : Micro-Noyau et Isolation des Pannes
- **Poids** : 3 points (`P1`)
- **Récit** : En tant qu'équipe de développement, nous voulons mettre en place le micro-noyau `core/` et le composant `SafeModulePanel` afin de garantir l'isolation des pannes entre modules.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** le projet initialisé,
  - **Quand** les classes du micro-noyau (`ModuleRegistry`, `SafeModulePanel`, `AppEventBus`, `FeatureFlags`) sont intégrées au `MainFrame`,
  - **Alors** une exception simulée dans un module est capturée par le pare-feu sans perturber le reste de l'application Swing.

---

### Lot A : Comptes, Administration & Partage Ciblé (16 pts)

#### US-A1 : Inscription en Ligne Sécurisée et Politique de Mot de Passe
- **Poids** : 3 points (`P1`, `modules.auth`)
- **Module / Règles** : `F1`, `RG1`, `RG21`
- **Récit** : En tant que visiteur, je veux créer un compte en ligne avec un e-mail unique et un mot de passe fort haché par BCrypt afin d'initier l'activation sécurisée de mon compte.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un visiteur sur l'écran d'inscription,
  - **Quand** il saisit un nom, un e-mail valide et un mot de passe d'au moins 10 caractères (majuscule, minuscule, chiffre, spécial),
  - **Alors** l'e-mail est normalisé en minuscules (`RG1`), le mot de passe est haché avec `jBCrypt` (coût 12), le compte est créé en `MEMBRE` avec `email_verifie = FALSE`, un code OTP `SecureRandom` haché SHA-256 est stocké (`+15 min`), et un message générique anti-énumération s'affiche.

#### US-A2 : Connexion Anti-Brute-Force, Session et Gestion du Profil
- **Poids** : 3 points (`P1`, `modules.auth`)
- **Module / Règles** : `F1`, `RG1`, `RG21`
- **Récit** : En tant qu'utilisateur vérifié, je veux me connecter de manière sécurisée, ouvrir une session, modifier mon profil et me déconnecter.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un compte vérifié (`email_verifie = TRUE`) en base,
  - **Quand** l'utilisateur saisit ses identifiants (ou enchaîne 5 mots de passe erronés),
  - **Alors** `SessionContext` charge son rôle (`MEMBRE` ou `ADMIN`) en cas de succès (en remettant `echecs_connexion` à `0`) ; après 5 échecs consécutifs, le compte est verrouillé 15 minutes (`verrouille_jusqua`, `RG21`).

#### US-A5 : Vérification E-mail OTP (SMTP TLS) et Réinitialisation de Mot de Passe
- **Poids** : 3 points (`P1`, `modules.auth`)
- **Module / Règles** : `F1`, `RG21`
- **Récit** : En tant qu'utilisateur, je veux confirmer mon adresse e-mail via le code OTP reçu par courriel sécurisé (`STARTTLS`) ou réinitialiser mon mot de passe oublié.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un code OTP de 6 chiffres envoyé par `EmailSender` (`angus-mail` `STARTTLS` avec vérification d'identité serveur),
  - **Quand** l'utilisateur saisit ce code dans le délai de 15 minutes (ou demande un renvoi après le cooldown de 60 s),
  - **Alors** l'empreinte SHA-256 est comparée en temps constant (`MessageDigest.isEqual`), le code est marqué `utilise = TRUE`, `email_verifie` passe à `TRUE` (ou le nouveau mot de passe fort est enregistré), et le code est invalidé au bout de 5 tentatives erronées.

#### US-A3 : Administration des Comptes et Cascade
- **Poids** : 5 points (`P1`, `modules.adminusers`)
- **Module / Règles** : `F2`, `RG1`, `RG13`
- **Récit** : En tant qu'administrateur, je veux consulter les comptes, attribuer un rôle et supprimer un utilisateur avec nettoyage complet de ses données et fichiers.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un utilisateur connecté avec le rôle `ADMIN` (et au moins un autre `ADMIN` restant),
  - **Quand** il modifie le rôle d'un compte ou confirme sa suppression,
  - **Alors** la suppression efface en cascade ses médias, playlists, favoris, partages, évaluations et historiques (`RG13`), puis purge ses fichiers dans `./storage/`.

#### US-A4 : Partage Ciblé de Médias Privés
- **Poids** : 5 points (`P2`, `modules.sharing`)
- **Module / Règles** : `F9`, `RG9`, `RG10`, `RG11`, `RG14`, `RG20`
- **Récit** : En tant que propriétaire d'un média privé, je veux accorder ou révoquer un accès en lecture seule à un membre désigné sans rendre mon média public.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un média `PRIVE` actif appartenant à l'utilisateur,
  - **Quand** il partage ce média avec un membre B puis révoque plus tard ce partage,
  - **Alors** le membre B peut consulter le média tant que le partage est actif (`RG14`), et dès la révocation le média disparaît des recherches, favoris et playlists de B (`RG11`).

---

### Lot B : Médias, Import Intelligent Drag & Drop & Corbeille (17 pts)

#### US-B1 : Ajout Transactionnel d'un Média et Stockage Portable
- **Poids** : 5 points (`P1`, `modules.media`)
- **Module / Règles** : `F3`, `RG2`, `RG3`, `RG4`, `RG9`
- **Récit** : En tant qu'utilisateur connecté, je veux importer un fichier multimédia copié vers `./storage/<type>/` et enregistré de manière atomique dans `media` et sa table fille.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un fichier valide sélectionné avec une catégorie obligatoire (`RG4`),
  - **Quand** l'utilisateur valide le formulaire d'ajout,
  - **Alors** le fichier est copié sous un chemin relatif portable, une transaction JDBC insère dans `media` (`PRIVE` par défaut `RG9`) et dans une seule table fille (`image`, `video`, `audio` ou `document`, `RG3`), avec nettoyage du fichier si la transaction échoue.

#### US-B2 : Consultation, Modification et Événement d'Ouverture
- **Poids** : 4 points (`P1`, `modules.media`)
- **Module / Règles** : `F3`, `RG9`, `RG10`, `RG14`
- **Récit** : En tant qu'utilisateur, je veux consulter les médias autorisés, modifier mes propres médias et déclencher un événement découplé lors de l'ouverture d'un média.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un média actif accessible (`PUBLIC`, propriétaire, `ADMIN` ou partagé `RG14`),
  - **Quand** l'utilisateur l'ouvre (miniature Swing pour `IMAGE`, `Desktop.open` pour les autres) ou modifie ses métadonnées s'il en est propriétaire (`RG10`),
  - **Alors** le média s'ouvre sans bloquer l'interface et un événement `MediaOpenedEvent` est publié sur `AppEventBus` sans qu'une erreur d'abonné puisse interrompre la lecture (`RG20`).

#### US-B3 : Gestion de la Corbeille Logique et Purge Définitive
- **Poids** : 4 points (`P2`, `modules.trash`)
- **Module / Règles** : `F13`, `RG10`, `RG11`, `RG18`, `RG20`
- **Récit** : En tant que propriétaire ou administrateur, je veux placer un média à la corbeille, pouvoir le restaurer en un clic ou le supprimer définitivement.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un média actif appartenant à l'utilisateur,
  - **Quand** il le place à la corbeille (`date_suppression` renseignée),
  - **Alors** le média est masqué du catalogue, des playlists, des favoris et des partages (`RG18`) jusqu'à sa restauration (`date_suppression = NULL`) ou sa purge définitive (base + fichier disque).

#### US-B4 : Import Assisté par Glisser-Déposer et Extraction de Métadonnées
- **Poids** : 4 points (`P2`, `modules.smartimport`)
- **Module / Règles** : `F14`, `RG19`, `RG20`
- **Récit** : En tant qu'utilisateur, je veux glisser-déposer un fichier pour pré-remplir automatiquement ses métadonnées détectables avant validation.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un fichier déposé dans la zone Drag & Drop Swing (`TransferHandler`),
  - **Quand** l'extracteur inspecte le fichier (`ImageIO` pour les images, `PDFBox` pour les PDF),
  - **Alors** le titre, l'extension, la taille, les dimensions ou le nombre de pages sont pré-remplis automatiquement, avec maintien de la saisie manuelle si le fichier n'est pas extractible (`RG19`).

---

### Lot C : Catégories, Tags, Évaluations & Statistiques (16 pts)

#### US-C1 : Gestion des Catégories et Protection d'Intégrité
- **Poids** : 4 points (`P1`, `modules.categories`)
- **Module / Règles** : `F4`, `RG4`, `RG12`
- **Récit** : En tant qu'administrateur, je veux créer, renommer et supprimer des catégories tout en bloquant la suppression d'une catégorie utilisée.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un administrateur dans l'onglet Catégories,
  - **Quand** il tente de supprimer une catégorie rattachée à au moins un média (actif ou en corbeille),
  - **Alors** la suppression est refusée par PostgreSQL et le service affiche un message explicite (`RG12`).

#### US-C2 : Création, Association et Retrait de Tags
- **Poids** : 4 points (`P1`, `modules.tags`)
- **Module / Règles** : `F5`, `RG5`, `RG10`
- **Récit** : En tant que propriétaire ou administrateur, je veux associer ou retirer des mots-clés sur un média et afficher ses badges.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un média que l'utilisateur a le droit de modifier (`RG10`),
  - **Quand** il ajoute un mot-clé existant ou nouveau (`libelle_tag` unique) ou en retire un,
  - **Alors** la table `etiqueter` est mise à jour sans doublon et les badges du média sont rafraîchis.

#### US-C3 : Évaluations (Notes 1 à 5 et Commentaires)
- **Poids** : 4 points (`P2`, `modules.reviews`)
- **Module / Règles** : `F12`, `RG10`, `RG17`, `RG20`
- **Récit** : En tant qu'utilisateur connecté, je veux attribuer une note de 1 à 5 et un commentaire sur un média consultable et voir sa moyenne.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un média actif consultable par l'utilisateur,
  - **Quand** il enregistre une note entière entre 1 et 5 avec un commentaire optionnel,
  - **Alors** son évaluation unique pour ce média (`RG17`) est enregistrée ou mise à jour dans `evaluer`, la moyenne du média est recalculée, et l'administrateur peut supprimer tout commentaire abusif (`RG10`).

#### US-C4 : Tableau de Bord Statistique Isolé
- **Poids** : 4 points (`P2`, `modules.stats`)
- **Module / Règles** : `F10`, `RG18`, `RG20`
- **Récit** : En tant qu'utilisateur ou administrateur, je veux visualiser des indicateurs synthétiques sur les médias actifs.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** des médias actifs, consultations et évaluations en base,
  - **Quand** un `MEMBRE` (portée personnelle) ou un `ADMIN` (portée globale plateforme) ouvre l'onglet Statistiques,
  - **Alors** la répartition par type et catégorie, le volume total occupé et le classement des médias les plus consultés et mieux notés s'affichent en excluant les médias en corbeille (`RG18`).

---

### Lot D : Playlists, Favoris, Historique & Recherche Multicritère (16 pts)

#### US-D1 : Playlists Privées et Ordonnancement Atomique
- **Poids** : 5 points (`P1`, `modules.playlist`)
- **Module / Règles** : `F6`, `RG6`, `RG7`, `RG8`, `RG11`, `RG18`
- **Récit** : En tant qu'utilisateur, je veux créer mes playlists privées, y ajouter sans doublon des médias consultables et modifier leur ordre de lecture.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** une playlist appartenant exclusivement à l'utilisateur connecté (`RG6`),
  - **Quand** il ajoute un média autorisé, déplace sa `position` (`RG7`) ou consulte sa playlist après qu'un média tiers est devenu privé ou mis en corbeille,
  - **Alors** les doublons sont refusés (`RG8`), le réordonnancement est atomique, et tout média devenu inaccessible n'est plus affiché (`RG11`, `RG18`).

#### US-D2 : Recherche et Filtrage Multicritère
- **Poids** : 5 points (`P1`, `modules.search`)
- **Module / Règles** : `F7`, `RG9`, `RG14`, `RG18`
- **Récit** : En tant qu'utilisateur, je veux filtrer les médias par titre, type, catégorie, tag et plage de dates.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** des filtres combinés saisis dans l'onglet Recherche,
  - **Quand** l'utilisateur lance la recherche,
  - **Alors** `SearchDAO` exécute une requête `PreparedStatement` retournant uniquement les médias actifs (`date_suppression IS NULL`) correspondant aux filtres et autorisés pour cet utilisateur (`PUBLIC`, propriétaire, `ADMIN` ou partagés `RG14`).

#### US-D3 : Gestion des Favoris Personnels
- **Poids** : 3 points (`P2`, `modules.favorites`)
- **Module / Règles** : `F8`, `RG11`, `RG15`, `RG18`, `RG20`
- **Récit** : En tant qu'utilisateur, je veux marquer ou retirer un média en favori en un clic et retrouver ma liste de favoris actifs.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** un média actif consultable,
  - **Quand** l'utilisateur clique sur l'action Favori,
  - **Alors** l'association unique `(id_user, id_media)` est créée ou retirée dans `favoriser` (`RG15`), et l'onglet Favoris masque automatiquement tout média mis en corbeille ou devenu privé chez autrui (`RG11`).

#### US-D4 : Historique Automatique de Consultation
- **Poids** : 3 points (`P2`, `modules.history`)
- **Module / Règles** : `F11`, `RG16`, `RG20`
- **Récit** : En tant qu'utilisateur, je veux retrouver les derniers médias que j'ai ouverts et pouvoir vider mon historique personnel.
- **Critères d'acceptation BDD Gherkin** :
  - **Étant donné** le module `modules.history` abonné à `MediaOpenedEvent` sur `AppEventBus`,
  - **Quand** l'utilisateur ouvre un média ou clique sur « Vider mon historique »,
  - **Alors** `consulter` met à jour `date_consult` et incrémente `nb_consult` (`RG16`), l'historique personnel s'affiche du plus récent au plus ancien, et sa désactivation via `FeatureFlags` n'impacte aucunement la lecture de médias (`RG20`).

---

## 5. Planification en 4 Étapes et Portes de Validation

| Étape | Objectif principal | Stories embarquées | Livrable vérifiable |
| :--- | :--- | :--- | :--- |
| **Sprint 0** (Commun, 3-4 j) | Socle PostgreSQL (16 tables) & Micro-noyau `core/` | `US-00A`, `US-00B` | DDL exécuté sans erreur, `MainFrame`, `SafeModulePanel`, `AppEventBus` et `FeatureFlags` opérationnels. |
| **Sprint 1** (Semaine 1-2) | Coeur obligatoire `P1` (Comptes OTP & Médias) | `US-A1`, `US-A2`, `US-A5`, `US-B1`, `US-B2`, `US-C1` | Inscription en ligne OTP SMTP TLS, connexion anti-brute-force, catégories admin, import/lecture transactionnels des 4 types de médias. |
| **Sprint 2** (Semaine 2-3) | Fin du socle obligatoire `P1` | `US-A3`, `US-C2`, `US-D1`, `US-D2` | Administration complète, tags, playlists ordonnées et recherche multicritère validés de bout en bout. |
| **Sprint 3** (Semaine 3-4) | Modules d'extension isolés `P2` & Recette | `US-A4`, `US-B3`, `US-B4`, `US-C3`, `US-C4`, `US-D3`, `US-D4` | Partage ciblé, corbeille, import Drag & Drop, notes/commentaires, statistiques, favoris et historique activés et testés. |

---

## 6. Definition of Ready (DoR) et Definition of Done (DoD)

### Definition of Ready (DoR)
1. Récit utilisateur formulé (En tant que / Je veux / Afin de) et critères Gherkin validés.
2. Paquet cible (`modules.<nom>`) identifié sans dépendance directe vers un autre module métier.
3. Règles de gestion (`RG1` à `RG20`) associées listées et poids Fibonacci `<= 5` points.

### Definition of Done (DoD)
1. Module enregistré via `FeatureModule`, encapsulé dans `SafeModulePanel` et pilotable par `FeatureFlags`.
2. Requêtes `PreparedStatement` exclusives, Javadoc complète sur les classes et méthodes publiques, et tests unitaires/DAO au vert (`mvn clean test`).
3. Zéro fichier secret (`db.properties`) ou binaire lourd dans Git ; relecture croisée d'une Pull Request par un autre membre du Groupe 12.
4. L'auteur de la User Story sait expliquer chaque ligne de code, les requêtes SQL et l'isolation de son module pour la soutenance.

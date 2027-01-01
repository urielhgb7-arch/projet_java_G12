# Application de gestion de contenu multimédia (Groupe 12)

Projet académique de **Java avancé (L2)** portant sur la conception et le développement d'une application modulaire de gestion, d'organisation, de partage et d'analyse de fichiers multimédias adossée à une base de données **PostgreSQL**.

## 1. Contexte et objectif

Les fichiers multimédias (images, vidéos, audios, documents) sont souvent dispersés dans plusieurs dossiers et appareils. Ils sont alors difficiles à retrouver, à classer et à partager de manière contrôlée.

L'objectif de ce projet est de développer en **Java** une application de bureau modulaire permettant à des utilisateurs authentifiés d'ajouter, organiser, rechercher, partager, évaluer et consulter leurs contenus multimédias, tout en garantissant l'isolation des pannes entre modules.

## 2. Acteurs

- **Membre** : gère son profil, ses propres médias (ajout, import assisté, corbeille, partage ciblé), ses playlists, ses favoris, son historique, ses évaluations et consulte ses statistiques personnelles.
- **Administrateur** : dispose des droits d'un membre, et gère en plus les comptes utilisateurs, les catégories, la modération de l'ensemble des médias et commentaires, ainsi que les statistiques globales de la plateforme.

## 3. Périmètre fonctionnel (Socle F1 à F7 et Modules enrichis F8 à F14)

| N° | Module | Fonctionnalités | Acteur | Priorité |
|---|---|---|---|---|
| **F1** | Comptes | S'inscrire, se connecter, se déconnecter, modifier son profil | Tous | Socle (`P1`) |
| **F2** | Utilisateurs | Consulter et supprimer des comptes, attribuer un rôle | Administrateur | Socle (`P1`) |
| **F3** | Médias | Ajouter, consulter, modifier, supprimer un média, choisir sa visibilité (public ou privé) | Tous | Socle (`P1`) |
| **F4** | Catégories | Créer, modifier, supprimer une catégorie | Administrateur | Socle (`P1`) |
| **F5** | Tags | Associer ou retirer des mots-clés sur un média | Tous | Socle (`P1`) |
| **F6** | Playlists | Créer une playlist, y ajouter, retirer et ordonner des médias | Tous | Socle (`P1`) |
| **F7** | Recherche | Chercher et filtrer par titre, type, catégorie, tag ou date | Tous | Socle (`P1`) |
| **F8** | Favoris | Marquer ou retirer un média consultable en favori et consulter ses favoris | Tous | Module (`P2`) |
| **F9** | Partage ciblé | Accorder ou révoquer l'accès en lecture à un média privé pour un membre désigné | Tous | Module (`P2`) |
| **F10** | Statistiques | Consulter les indicateurs (répartition par type et catégorie, volume occupé, médias les plus consultés et mieux notés) | Tous | Module (`P2`) |
| **F11** | Historique | Enregistrer automatiquement les consultations de médias, afficher et vider son historique | Tous | Module (`P2`) |
| **F12** | Évaluations | Attribuer, modifier ou supprimer une note (1 à 5) et un commentaire sur un média consultable | Tous | Module (`P2`) |
| **F13** | Corbeille | Placer un média à la corbeille, le restaurer ou le supprimer définitivement | Tous | Module (`P2`) |
| **F14** | Import assisté | Importer un fichier par glisser-déposer avec pré-remplissage automatique des métadonnées détectables | Tous | Module (`P2`) |

## 4. Règles de gestion principales

1. Chaque utilisateur a un seul rôle (`ADMIN` ou `MEMBRE`) et une adresse e-mail unique.
2. Un média est ajouté par un seul utilisateur, possède un seul type exclusif (`IMAGE`, `VIDEO`, `AUDIO` ou `DOCUMENT`), appartient à une seule catégorie et peut porter zéro ou plusieurs tags.
3. Une playlist appartient à un seul utilisateur (qui seul y a accès), contient zéro ou plusieurs médias ordonnés par `position`, sans doublon.
4. La visibilité d'un média (`PRIVE` par défaut, ou `PUBLIC`) est choisie par son propriétaire : un média `PUBLIC` actif est visible par tous les connectés ; un média `PRIVE` actif est visible uniquement par son propriétaire, l'administrateur et les bénéficiaires d'un **partage ciblé** (`F9`).
5. Un média placé dans la **corbeille** (`date_suppression` renseignée, `F13`) ou dont l'accès a été révoqué disparaît automatiquement des recherches, playlists, favoris, partages et statistiques courantes jusqu'à sa restauration ou sa purge définitive.
6. Une catégorie contenant des médias ne peut pas être supprimée ; la suppression d'un compte entraîne celle de ses médias, playlists, favoris, partages, évaluations et historiques.
7. **Isolation modulaire** : chaque module fonctionnel est encapsulé dans son propre package et protégé par un conteneur anti-crash (`SafeModulePanel`) et un interrupteur (`FeatureFlags`) pour qu'un problème local n'affecte jamais le reste de l'application.

## 5. Architecture technique et modèle de données

### Stack retenue
- **Langage & Interface** : Java (JDK 17 ou 21) + Java Swing moderne (**FlatLaf**)
- **Architecture** : Micro-noyau `core/` + Modules fonctionnels isolés `modules/<nom>/` (MVC / Service / DAO JDBC + `SafeModulePanel` + `AppEventBus` + `FeatureFlags`)
- **Gestion de build** : Apache Maven
- **Base de données** : PostgreSQL 14+ (16 tables : héritage Merise `XT` + vérification OTP `VERIFICATION_COMPTE`)
- **Sécurité & Stockage** : mots de passe hachés (**jBCrypt** coût 12, politique mot de passe fort), vérification e-mail en ligne par **OTP SHA-256 transmis via SMTP TLS (`angus-mail`)**, verrouillage anti-brute-force, requêtes `PreparedStatement` exclusives, stockage des binaires dans `./storage/<type>/` (chemins relatifs portables)

## 6. Documentation complète et livrables PDF

- **Énoncé, MCD Merise (Paysage) et Dictionnaire de données (v2.1)** : [docs/ENONCE_MCD_DICTIONNAIRE.md](./docs/ENONCE_MCD_DICTIONNAIRE.md) ([version PDF A4](./docs/Enonce_MCD_Dictionnaire_G12.pdf))
- **Cahier des Charges Fonctionnel et Technique (v2.1 : Architecture Modulaire, Diagrammes UML complets & SMTP TLS)** : [docs/CDC.md](./docs/CDC.md) ([version PDF A4](./docs/CDC_Projet_Java_G12.pdf))
- **Organisation à 4 et Découpage en User Stories (v2.1 : Lots A, B, C, D)** : [docs/ORGANISATION_USER_STORIES.md](./docs/ORGANISATION_USER_STORIES.md) ([version PDF A4](./docs/Organisation_User_Stories_G12.pdf))
- **Tableau de suivi Agile des Sprints** : [docs/SPRINT_BOARD.md](./docs/SPRINT_BOARD.md)
- **Guide de contribution Git et règles d'isolation modulaire** : [CONTRIBUTING.md](./CONTRIBUTING.md)

## 7. Démarrage rapide

```bash
git clone https://github.com/urielhgb7-arch/projet_java_G12.git
cd projet_java_G12
```

## 8. Équipe (Groupe 12)

- Dépôt maintenu par le **Groupe 12** (L2 Java Avancé, 4 membres).

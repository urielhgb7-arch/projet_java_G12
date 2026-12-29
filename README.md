# Application de gestion de contenu multimédia (Groupe 12)

Projet académique de **Java avancé (L2)** portant sur la conception et le développement d'une application de gestion, d'organisation et de recherche de fichiers multimédias adossée à une base de données **PostgreSQL**.

## 1. Contexte et objectif

Les fichiers multimédias (images, vidéos, audios, documents) sont souvent dispersés dans plusieurs dossiers et appareils. Ils sont alors difficiles à retrouver et à organiser.

L'objectif de ce projet est de développer en **Java** une application permettant à des utilisateurs d'ajouter, organiser, rechercher et consulter leurs contenus multimédias.

## 2. Acteurs

- **Membre** : gère ses propres médias et playlists.
- **Administrateur** : dispose des droits d'un membre, et gère en plus les comptes, les catégories et l'ensemble des médias.

## 3. Périmètre fonctionnel minimal

| N° | Module | Fonctionnalités | Acteur |
|---|---|---|---|
| **F1** | Comptes | S'inscrire, se connecter, se déconnecter, modifier son profil | Tous |
| **F2** | Utilisateurs | Consulter et supprimer des comptes, attribuer un rôle | Administrateur |
| **F3** | Médias | Ajouter, consulter, modifier, supprimer un média, choisir sa visibilité (public ou privé) | Tous |
| **F4** | Catégories | Créer, modifier, supprimer une catégorie | Administrateur |
| **F5** | Tags | Associer ou retirer des mots-clés sur un média | Tous |
| **F6** | Playlists | Créer une playlist, y ajouter, retirer et ordonner des médias | Tous |
| **F7** | Recherche | Chercher et filtrer par titre, type, catégorie, tag ou date | Tous |

## 4. Règles de gestion

1. Chaque utilisateur a un seul rôle et une adresse e-mail unique.
2. Un média est ajouté par un seul utilisateur.
3. Un média est d'un seul type : image, vidéo, audio ou document.
4. Un média appartient à une et une seule catégorie.
5. Un média peut porter zéro ou plusieurs tags.
6. Une playlist appartient à un seul utilisateur, qui seul y a accès.
7. Une playlist contient zéro ou plusieurs médias, dans un ordre défini.
8. Un média apparaît au maximum une fois dans une même playlist.
9. Le propriétaire choisit la visibilité de son média : public ou privé. Un média public est consultable par tous les utilisateurs connectés ; un média privé, seulement par son propriétaire et l'administrateur.
10. Un membre ne modifie et ne supprime que ses propres médias.
11. Un utilisateur ne peut ajouter à ses playlists que les médias qu'il a le droit de consulter. Un média devenu inaccessible n'y est plus affiché.
12. Une catégorie qui contient des médias ne peut pas être supprimée.
13. La suppression d'un compte entraîne celle de ses médias et playlists.

## 5. Architecture technique et modèle de données

### Stack retenue
- **Langage** : Java (JDK 17 ou 21)
- **Gestion de build** : Apache Maven
- **Base de données** : PostgreSQL
- **Sécurité** : mots de passe stockés exclusivement sous forme hachée (ex. BCrypt)
- **Stockage** : la base conserve le chemin et les métadonnées des fichiers, jamais les fichiers binaires eux-mêmes

### Entités principales du modèle (MCD)
- `UTILISATEUR` (`id_user`, `nom_user`, `email_user`, `mdp_user`, `role_user`)
- `MEDIA` (`id_media`, `titre_media`, `desc_media`, `chemin_media`, `format_media`, `taille_media`, `date_ajout`, `visibilite_media`) et ses sous-types exclusifs :
  - `IMAGE` (`largeur_img`, `hauteur_img`)
  - `VIDEO` (`duree_video`, `resolution_video`)
  - `AUDIO` (`duree_audio`, `artiste_audio`)
  - `DOCUMENT` (`nb_pages`)
- `CATEGORIE` (`id_cat`, `nom_cat`)
- `TAG` (`id_tag`, `libelle_tag`)
- `PLAYLIST` (`id_playlist`, `nom_playlist`, `date_creation`) et l'association `CONTENIR` (`position`)

## 6. Démarrage rapide

### Prérequis
- **JDK 17** (ou JDK 21) installé et configuré dans `JAVA_HOME`
- **Apache Maven 3.8+**
- **PostgreSQL 14+**

### Installation locale
```bash
git clone https://github.com/urielhgb7-arch/projet_java_G12.git
cd projet_java_G12
```

> Les paramètres de connexion PostgreSQL locaux (`db.properties` ou `.env`) ne doivent jamais être commis sur Git. Référez-vous au guide de contribution pour la configuration locale.

## 7. Documentation du projet et organisation (Groupe 12)

- **Cahier des Charges Fonctionnel et Technique** : [docs/CDC.md](./docs/CDC.md) ([version PDF](./docs/CDC_Projet_Java_G12.pdf))
- **Organisation de l'équipe à 4 et découpage en User Stories** : [docs/ORGANISATION_USER_STORIES.md](./docs/ORGANISATION_USER_STORIES.md) ([version PDF](./docs/Organisation_User_Stories_G12.pdf))
- **Tableau de suivi Agile des Sprints** : [docs/SPRINT_BOARD.md](./docs/SPRINT_BOARD.md)
- **Guide de contribution Git et règles de code** : [CONTRIBUTING.md](./CONTRIBUTING.md)

## 8. Équipe (Groupe 12)

- Dépôt maintenu par le **Groupe 12** (L2 Java Avancé).

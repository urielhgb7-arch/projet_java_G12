# Guide de contribution (Groupe 12)

Bienvenue sur le dépôt du **Groupe 12** pour le projet d'application de gestion de contenu multimédia en Java et PostgreSQL. Ce document fixe les règles communes pour travailler ensemble proprement et éviter les conflits Git.

## 1. Prérequis sur chaque machine

Avant de commencer à coder, assurez-vous d'avoir :
- **Git** configuré avec votre nom et votre adresse e-mail (`git config --global user.name` et `git config --global user.email`)
- **Java JDK 17 ou 21** (utilisez la même version cible configurée dans le `pom.xml`)
- **Apache Maven** (`mvn -version`)
- **PostgreSQL** opérationnel en local
- Un IDE Java (**IntelliJ IDEA**, **VS Code** avec Extension Pack for Java, ou **Eclipse**)

## 2. Organisation des branches

La branche `main` doit **toujours compiler et rester fonctionnelle**. Il est interdit de pousser du code cassé directement sur `main`.

Chaque tâche ou module fonctionnel (`F1` à `F7`) se développe sur une branche dédiée créée depuis `main` à jour :

- `feature/f1-comptes` : inscription, connexion, déconnexion, profil
- `feature/f2-admin-utilisateurs` : gestion des comptes et rôles
- `feature/f3-medias` : CRUD médias et visibilité (`PUBLIC` / `PRIVE`)
- `feature/f4-categories` : CRUD catégories et règle de non-suppression si non vide
- `feature/f5-tags` : association et retrait de mots-clés
- `feature/f6-playlists` : création de playlists et ordonnancement (`position`)
- `feature/f7-recherche` : recherche multicritère (titre, type, catégorie, tag, date)
- `fix/<sujet>` : correction d'un bug précis
- `docs/<sujet>` : mise à jour de la documentation ou des scripts SQL

### Flux de travail type

```bash
# 1. Récupérer la dernière version de main
git checkout main
git pull origin main

# 2. Créer sa branche de travail
git checkout -b feature/f3-medias

# 3. Vérifier que le projet compile et que les tests passent avant de commiter
mvn clean test

# 4. Ajouter et commiter ses fichiers proprement
git status
git add src/ pom.xml
git commit -m "feat(medias): ajouter le DAO d'insertion et filtrage visibilite"

# 5. Pousser sa branche sur GitHub
git push -u origin feature/f3-medias
```

Ouvrez ensuite une **Pull Request (PR)** vers `main` sur GitHub et demandez la relecture d'au moins **un autre membre du groupe** avant la fusion.

## 3. Convention des messages de commit

Utilisez des messages courts, explicites et préfixés :

- `feat(<module>): ...` pour une nouvelle fonctionnalité (`comptes`, `utilisateurs`, `medias`, `categories`, `tags`, `playlists`, `recherche`, `db`)
- `fix(<module>): ...` pour une correction de bug
- `refactor(<module>): ...` pour un nettoyage de code sans changement fonctionnel
- `test(<module>): ...` pour l'ajout ou la correction de tests
- `docs: ...` pour la documentation (`README.md`, `CONTRIBUTING.md`, schémas SQL)
- `chore: ...` pour la configuration Maven ou l'outillage

## 4. Règles de code et de sécurité obligatoires

1. **Respect strict du modèle de données** : utilisez exactement les noms de tables, colonnes et contraintes définis dans le MCD et le dictionnaire de données (`UTILISATEUR`, `MEDIA`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`, `CATEGORIE`, `TAG`, `PLAYLIST`, `CONTENIR`).
2. **Zéro mot de passe ou secret dans Git** : ne commitez jamais vos identifiants PostgreSQL ni SMTP personnels (`db.properties`, `smtp.properties`, `.env`). Fournissez uniquement des fichiers modèles sans secret (`db.properties.example`, `smtp.properties.example`).
3. **Zéro fichier multimédia lourd dans Git** : les vidéos, audios, images de test et documents uploadés restent dans un dossier local ignoré (`uploads/` ou `medias/`).
4. **Requêtes SQL paramétrées uniquement** : utilisez systématiquement `PreparedStatement` avec JDBC. Aucune concaténation de chaînes dans du SQL n'est acceptée.
5. **Mots de passe hachés** : `mdp_user` ne doit jamais contenir un mot de passe en clair, ni en base ni dans les journaux (`logs`).
6. **Lisibilité et Javadoc** : documentez les classes et méthodes publiques avec un bloc Javadoc clair (`@param`, `@return`, `@throws`) et évitez les fichiers fourre-tout.
7. **Architecture modulaire et isolation des pannes** :
   - Le projet est structuré autour d'un micro-noyau `core/` et de modules fonctionnels indépendants `modules/<nom>/` (`auth`, `adminusers`, `sharing`, `media`, `smartimport`, `trash`, `categories`, `tags`, `reviews`, `stats`, `playlist`, `favorites`, `history`, `search`).
   - Un module dans `modules.<a_module>` **ne doit jamais importer directement** les vues, contrôleurs ou DAO d'un autre module `modules.<autre_module>` : toute communication inter-modules passe par `core.model`, `core.event.AppEventBus` ou un contrat du noyau `core/`.
   - Chaque panneau de module est encapsulé dans `SafeModulePanel` et pilotable via `FeatureFlags` (`app.properties`) afin qu'un bug éventuel reste confiné à son seul onglet sans jamais bloquer l'application ni le travail des trois autres membres.

## 5. Maîtrise individuelle du code (règle d'or du groupe)

Chaque membre de l'équipe doit **comprendre intégralement ce qu'il code et ce qu'il pousse sur GitHub** :

1. **Zéro copier-coller à l'aveugle** : il est interdit de pousser du code récupéré sur Internet ou généré par un outil sans l'avoir relu, testé et compris ligne par ligne.
2. **Capacité d'explication obligatoire** : pour chaque User Story livrée, son auteur doit pouvoir expliquer à l'équipe et à l'enseignant (en soutenance) le rôle de chaque classe, le parcours d'exécution (Vue -> Contrôleur -> Service/DAO -> PostgreSQL), les requêtes SQL exécutées et la gestion des erreurs.
3. **Revue par les pairs active** : lors d'une Pull Request, le relecteur vérifie non seulement que le code fonctionne, mais peut aussi demander à l'auteur de clarifier un passage complexe. Si personne dans le groupe ne comprend un bloc de code, il ne rentre pas dans `main`.
4. **Connaissance croisée minimale** : même si les User Stories sont réparties entre les 4 membres, chacun lit les PR des autres pour comprendre l'architecture globale du projet.

## 6. Checklist avant d'ouvrir une Pull Request

- [ ] Je comprends chaque ligne de code que j'ai écrite et je sais l'expliquer sans hésiter.
- [ ] Ma branche est synchronisée avec `origin/main` (`git pull --rebase origin main`).
- [ ] `mvn clean compile` (et `mvn test` dès que les tests sont présents) passe sans erreur.
- [ ] Aucun fichier personnel d'IDE (`.idea/`, `.classpath`, `.vscode/`), secret (`db.properties`) ou média lourd n'apparaît dans `git status`.
- [ ] Les règles de gestion associées à ma fonctionnalité (droits `MEMBRE` vs `ADMIN`, visibilité `PRIVE` par défaut, contraintes de suppression) sont respectées côté code et côté base.

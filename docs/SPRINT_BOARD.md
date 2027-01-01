# Tableau de Bord Sprint - Groupe 12 (Projet Java Avancé)

Ce document constitue le tableau de suivi agile pour l'application de gestion de contenu multimédia selon l'architecture modulaire à isolation des pannes.

## Informations Générales
- **Projet** : Application de gestion de contenu multimédia (Java / Swing / PostgreSQL)
- **Équipe** : 4 étudiants (Groupe 12)
- **Architecture** : Micro-noyau `core/` + modules indépendants `modules/<nom>/` avec `SafeModulePanel` et `FeatureFlags` (`app.properties`).
- **Priorités** : `P1` (Socle obligatoire, Sprints 0-2) et `P2` (Extensions isolées, Sprint 3).
- **Règle WIP** : Maximum 2 User Stories actives simultanément par membre.

---

## Suivi des User Stories par Lot et Statut

| Code US | Intitulé de la User Story | Poids | Priorité | Lot / Paquet | Branche Git Cible | Statut Actuel |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **US-00A** | Initialisation Maven & DDL 16 tables | 3 pts | P1 | Sprint 0 (`core/db`) | `feature/sprint0-db` | `TODO` |
| **US-00B** | Micro-noyau & SafeModulePanel | 3 pts | P1 | Sprint 0 (`core/kernel`) | `feature/sprint0-kernel` | `TODO` |
| **US-A1** | Inscription en ligne & MDP fort (`RG1`, `RG21`) | 3 pts | P1 | Lot A (`modules.auth`) | `feature/lot-a-us-a1` | `TODO` |
| **US-A2** | Connexion anti-brute-force & profil (`RG21`) | 3 pts | P1 | Lot A (`modules.auth`) | `feature/lot-a-us-a2` | `TODO` |
| **US-A3** | Administration comptes et cascade | 5 pts | P1 | Lot A (`modules.adminusers`) | `feature/lot-a-us-a3` | `TODO` |
| **US-A4** | Partage ciblé de média (`RG14`) | 5 pts | P2 | Lot A (`modules.sharing`) | `feature/lot-a-us-a4` | `TODO` |
| **US-A5** | Vérification OTP SMTP TLS & reset MDP (`RG21`) | 3 pts | P1 | Lot A (`modules.auth`) | `feature/lot-a-us-a5` | `TODO` |
| **US-B1** | Ajout transactionnel média (`RG9`) | 5 pts | P1 | Lot B (`modules.media`) | `feature/lot-b-us-b1` | `TODO` |
| **US-B2** | Consultation sécurisée & Event | 4 pts | P1 | Lot B (`modules.media`) | `feature/lot-b-us-b2` | `TODO` |
| **US-B3** | Corbeille logique & Restauration | 4 pts | P2 | Lot B (`modules.trash`) | `feature/lot-b-us-b3` | `TODO` |
| **US-B4** | Import Drag & Drop PDFBox/ImageIO | 4 pts | P2 | Lot B (`modules.smartimport`) | `feature/lot-b-us-b4` | `TODO` |
| **US-C1** | CRUD Catégories et blocage `RG12` | 4 pts | P1 | Lot C (`modules.categories`) | `feature/lot-c-us-c1` | `TODO` |
| **US-C2** | Association et gestion de tags | 4 pts | P1 | Lot C (`modules.tags`) | `feature/lot-c-us-c2` | `TODO` |
| **US-C3** | Évaluations, notes et modération | 4 pts | P2 | Lot C (`modules.reviews`) | `feature/lot-c-us-c3` | `TODO` |
| **US-C4** | Tableau de bord statistique | 4 pts | P2 | Lot C (`modules.stats`) | `feature/lot-c-us-c4` | `TODO` |
| **US-D1** | Playlists ordonnées (`RG7-8,11`) | 5 pts | P1 | Lot D (`modules.playlist`) | `feature/lot-d-us-d1` | `TODO` |
| **US-D2** | Recherche et filtrage multicritère | 5 pts | P1 | Lot D (`modules.search`) | `feature/lot-d-us-d2` | `TODO` |
| **US-D3** | Gestion des favoris en 1 clic | 3 pts | P2 | Lot D (`modules.favorites`) | `feature/lot-d-us-d3` | `TODO` |
| **US-D4** | Historique automatique via Bus | 3 pts | P2 | Lot D (`modules.history`) | `feature/lot-d-us-d4` | `TODO` |

---

## Légende des Statuts
- `TODO` : User Story prête (DoR validée), en attente de prise en charge.
- `IN_PROGRESS` : En cours de développement (respect strict de la limite WIP <= 2).
- `IN_REVIEW` : En cours de relecture croisée et validation de code.
- `DONE` : Validé, testé et fusionné (DoD respectée).

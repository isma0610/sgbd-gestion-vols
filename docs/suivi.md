# Suivi du projet – Gestion des vols et réservations

Ce fichier relie les conversations de travail : avancement, décisions, questions ouvertes et rétrospectives.
L'avancement détaillé des tâches se trouve aussi dans les issues et les milestones GitHub.

**Documents de référence**
- Règles de l'application : [cahier-des-charges.md](cahier-des-charges.md)
- Méthode, priorités et sprints : [methode-de-travail.md](methode-de-travail.md)
- Architecture de référence : [dépôt de démonstration du professeur](https://github.com/VFIBXL/SGBD2026_DemoRepo)

**Remise du projet : dimanche 30/05/2027 avant 23h sur Moodle (sources, analyse et script de la base de données).**

## Règles d'utilisation de ce fichier

- Je mets à jour ce fichier dans la pull request de chaque issue.
- Je récupère `main` avant de modifier ce fichier.
- Une issue finie est cochée : `- [x]`.
- Le code EF renvoie aux exigences du cahier des charges.

---

## Où on en est

**Sprint en cours :** sprint 1 (à partir du 4 janvier 2027).

**Prochaine action :** décrire les entités et faire le schéma E-A.

---

## Avancement des sprints

États possibles d'un sprint : à faire · en cours · fini.
Chaque ligne cochable correspond à une issue GitHub.

### Sprint 1 – I. Analyse et mise en place (P1) · 4 – 17 janvier
État : en cours

- [x] Compléter les règles CF du cahier des charges
- [ ] Décrire les entités et faire le schéma E-A
- [ ] Choisir le front, la base de données et l'accès aux données
- [ ] Créer la solution .NET en clean architecture, avec les projets de tests
- [ ] Écrire le script SQL v1
- [ ] Mettre en place GitHub Actions (tests + couverture) et protéger `main`

### Sprint 2 – A. Référentiel, C. Flotte (P1) · 18 – 31 janvier
État : à faire · Besoin du sprint 1

- [ ] Gérer les aéroports (EF-AD-001)
- [ ] Gérer les compagnies et leur rattachement aux aéroports (EF-AD-002)
- [ ] Gérer la flotte (EF-GC-001)
- [ ] Interface `IUtilisateurCourant` avec un faux utilisateur

### Sprint 3 – C. Lignes (P1) · 1 – 14 février (allégé)
État : à faire · Besoin du sprint 2

- [ ] Gérer les lignes, escales, coûts et supplément (EF-GC-002)

### Sprint 4 – D. Vols (P1) · 15 – 28 février
État : à faire · Besoin du sprint 3

- [ ] Planifier les vols du mois et leurs prix (EF-GC-003)
- [ ] Paramétrer la taxe et le prix des valises (EF-GC-006)

### Sprint 5 – D. Vols (P1) · 1 – 14 mars
État : à faire · Besoin du sprint 4

- [ ] Rechercher des vols, aller et retour (EF-VI-001)
- [ ] Tableau des arrivées et départs (EF-VI-002)

### Sprint 6 – E. Réservation (P1) · 15 – 28 mars
État : à faire · Besoin du sprint 5

- [ ] Vérifier les passagers : NIS et vols qui se chevauchent
- [ ] Réserver un vol pour 1 à 5 personnes, paiement simulé et GUID (EF-CL-001)
- [ ] Consulter sa réservation (EF-CL-002)
- [ ] Consulter le chiffre d'affaires d'un vol (EF-GC-007)

### Sprint 7 – F. Après réservation (P1) · 29 mars – 11 avril
État : à faire · Besoin du sprint 6

- [ ] Modifier sa réservation (EF-CL-003)
- [ ] Annuler sa réservation avec pénalités (EF-CL-004)

### Sprint 8 – G. Exploitation (P1) · 12 – 25 avril
État : à faire · Besoin du sprint 6

- [ ] Déclarer un retard ou une avance, cascade et remboursement (EF-GC-005)

### Sprint 9 – B. Comptes, G. Exploitation (P1, P2) · 26 avril – 9 mai
État : à faire · Besoin des sprints 2, 4 et 6

- [ ] Auth0 back et front avec les rôles Client, Gestionnaire, Admin (vraie version de `IUtilisateurCourant`)
- [ ] Désigner le gestionnaire d'une compagnie (EF-AD-002)
- [ ] Créer un compte (EF-VI-003)
- [ ] Remplacer un avion et appliquer le supplément (EF-GC-004)

### Sprint 10 – H. Valises, I. Livrables (P2, P3) · 10 – 23 mai
État : à faire · Besoin de tous les sprints

- [ ] Gérer ses valises : ajout et perte (EF-CL-005)
- [ ] Diagrammes d'état et d'activité
- [ ] Vérification complète analyse ↔ code
- [ ] Script SQL final
- [ ] Maquettes d'écrans (P3)
- [ ] Liste des endpoints (P3)

### Marge · 24 – 30 mai
- [ ] Remise sur Moodle avant le dimanche 30 mai, 23h
- [ ] Répétition de l'oral

---

## Ce que chaque fonctionnalité fournit aux suivantes

À compléter à la fin de chaque sprint : entités (champs) et endpoints de l'API.

- A. Référentiel :
- B. Comptes :
- C. Flotte et lignes :
- D. Vols :
- E. Réservation :
- F. Après réservation :
- G. Exploitation :
- H. Valises :

---

## Décisions

| Date | Décision | Raison |
| --- | --- | --- |
| 14/12/2026 | Pas d'acteur « agent d'aéroport » : le gestionnaire de compagnie déclare les retards | Un retard concerne un vol, et le vol appartient à la compagnie ; plus simple pour un projet seul |
| 15/12/2026 | Un aller-retour = deux réservations séparées | Une réservation = un vol, une classe, un GUID ; règles de modification et d'annulation vol par vol |
| 01/01/2027 | Structure du dépôt calquée sur le dépôt de démonstration du professeur, plus `docs/` | L'architecture doit suivre l'exemple du professeur |
| 01/01/2027 | Auth0 repoussé au sprint 9 ; faux utilisateur via `IUtilisateurCourant` en attendant | L'authentification n'est pas encore vue en cours ni présente dans le dépôt du professeur |
| 01/01/2027 | Un seul avion assure tout le vol, escales comprises | L’énoncé parle d’un avion par vol ; les places et la cascade des retards restent simples |
| 01/01/2027 | Le premier statut d’un vol s’appelle « À l’heure » (et non « Planifié ») | Même nom dans le tableau des vols et dans le diagramme d’état |
| 02/01/2027 | Les 30 minutes minimum au sol valent aussi pour les escales | Une seule formule de propagation pour les tronçons et les vols |
| 02/01/2027 | Les valises perdues s’affichent dans la consultation d’un vol (EF-GC-007) | Le gestionnaire doit pouvoir les voir, sans créer une nouvelle exigence |

Les autres interprétations de l'énoncé sont dans l'annexe du cahier des charges.

---

## Questions ouvertes pour le professeur

- [ ] Calcul des pénalités d'annulation (« perd 100 % et 20 % chaque semaine avant »)
- [ ] Arrondi des heures de retard pour le remboursement de 2 % par heure

---

## Rétrospectives

À la fin de chaque sprint : ce qui est fini, ce qui glisse, ce qui a pris plus de temps que prévu, ce qu'on change.

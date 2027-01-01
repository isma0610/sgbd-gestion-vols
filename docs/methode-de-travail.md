# Méthode de travail — Projet SGBD (gestion des vols)

Dernière mise à jour : 31 décembre 2026

Le projet est découpé en 9 fonctionnalités, puis en 10 sprints de 2 semaines du 4 janvier au 23 mai 2027, avec une dernière semaine de marge avant la remise du **dimanche 30 mai 2027 à 23h** sur Moodle. Chaque sprint livre un résultat qui fonctionne à l’écran. L’analyse détaillée (scénarios, règles, endpoints) se termine au début de chaque sprint, sur la base du cahier des charges déjà écrit.

## Principes

### Vocabulaire

| Mot | Question | Définition | Exemple |
| --- | --- | --- | --- |
| Fonctionnalité | Quelle partie ? | Une grande partie de l’application | E. Réservation |
| Work item (issue) | Quoi faire ? | Une tâche précise d’une fonctionnalité, liée à une exigence EF | Réserver un vol (EF-CL-001) |
| Sprint | Quand ? | Une période de 2 semaines | Sprint 6 |

Une fonctionnalité contient plusieurs work items, répartis dans un ou plusieurs sprints. Un work item renvoie toujours à une exigence (EF) et aux règles (CF) du cahier des charges.

### Déroulement d’un sprint

1. **Cadrer** : relire les scénarios des EF du sprint, compléter leurs règles CF et leurs endpoints dans le cahier des charges.
2. **Coder le back** : Domain, puis UseCase dans Application, puis Infrastructure et endpoint dans l’API.
3. **Tester le back** : un test par scénario alternatif et par règle CF.
4. **Coder le front** qui appelle l’endpoint.
5. **Mettre à jour** le cahier des charges (où chaque règle est implémentée), le script de la base de données et le fichier de suivi.

On ne commence pas un nouveau sprint tant que le sien n’est pas fini.

### Travail seul

Par rapport au projet web en groupe, trois choses changent :

- les sprints s’enchaînent l’un après l’autre, sans travail en parallèle : le planning doit donc être tenu, et la semaine de marge sert d’amortisseur ;
- il n’y a pas de relecteur : chaque pull request passe par une auto-relecture avec une liste de contrôle (section suivante) ;
- il n’y a pas d’échange à négocier entre coéquipiers : les dépendances se règlent par l’ordre des sprints.

### Priorités

- **P1, indispensable** : demandé par l’énoncé et au cœur du projet ; sans ça, l’oral n’est pas défendable.
- **P2, important** : demandé par l’énoncé, mais l’application tourne sans.
- **P3, bonus** : « pour faire plaisir » selon l’énoncé, ou finitions, seulement s’il reste du temps.

Tous les P1 passent avant les P2.

| Fonctionnalité | P1 | P2 | P3 |
| --- | --- | --- | --- |
| A. Référentiel | Aéroports, compagnies, rattachement compagnie ↔ aéroports | – | – |
| B. Comptes | Auth0 back et front, rôles Client / Gestionnaire / Admin, gestionnaire lié à sa compagnie | – | – |
| C. Flotte et lignes | Avions et places par classe, lignes directes ou avec escales, coût et supplément | – | – |
| D. Vols | Planification du mois, prix par classe, taxe de modification, recherche de vols, tableau des arrivées et départs | – | – |
| E. Réservation | Vérification des passagers (NIS, conflits), 1 à 5 personnes, paiement simulé, GUID, chiffre d’affaires | – | – |
| F. Après réservation | Modification (taxe, 5 jours), annulation (1 jour, pénalités) | – | – |
| G. Exploitation | Retards et avances, cascade, remboursement 2 %/h | Remplacement d’avion et supplément | – |
| H. Valises | – | Prix par valise et par personne, déclaration de perte | – |
| I. Analyse et livrables | Cahier des charges complet, schéma E-A, script de la base, tests et couverture | Diagrammes d’état et d’activité | Maquettes d’écrans, liste des endpoints |

## Organisation sur GitHub

L’énoncé exige de voir la définition des work items, leurs branches et les merge requests. Sur GitHub, un work item est une **issue** et une merge request est une **pull request**. Tout le code, back-end et front-end, ainsi que la documentation, se trouve dans un seul dépôt.

### Structure du dépôt

La structure suit le dépôt de démonstration du professeur ([SGBD2026\_DemoRepo](https://github.com/VFIBXL/SGBD2026_DemoRepo)). Seul le dossier `docs/` est ajouté.

| Dossier ou fichier | Contenu |
| --- | --- |
| Racine : le fichier de solution et un dossier par projet | Solution .NET : projets Domain, Application, Infrastructure, API et projets de tests, comme dans le dépôt du professeur |
| `<Projet>.Infrastructure/SQL/Schema/` | Script de création des tables et données de test |
| `<Projet>.Infrastructure/SQL/<Entité>/` | Les requêtes SQL d’une entité, une par fichier |
| Front-end | Windows Forms : un projet de la solution, comme le client du professeur. Angular : un dossier `frontend/` à la racine |
| `docs/cahier-des-charges.md` | Cahier des charges (exporté du document de travail) |
| `docs/methode-de-travail.md` | Ce document |
| `docs/suivi.md` | Fichier de suivi : avancement, décisions, prochaine action |
| `.github/workflows/tests.yml` | Exécution des tests et de la couverture de code sur chaque pull request |

### Règles

- **Issues** : une issue par work item. Son titre reprend l’exigence (« Réserver un vol »), sa description cite le code EF et les règles CF concernées, et elle est rangée dans le **milestone** de son sprint.
- **Branches** : une branche par issue, nommée `feature/<numéro>-<nom>`, par exemple `feature/12-reserver-vol`. Une correction prend `fix/<numéro>-<nom>`. Personne ne code directement sur `main`.
- **Commits** : petits, avec un message clair qui cite l’issue, par exemple `Ajoute la validation du NIS (#12)`.
- **Pull requests** : chaque branche entre dans `main` par une pull request qui ferme son issue (`Closes #12`). La vérification des tests est obligatoire sur `main` (« Require status checks to pass ») : une pull request dont les tests échouent ne peut pas être fusionnée.
- **Auto-relecture** : avant de fusionner, relire tout le diff de la pull request et cocher la liste de contrôle ci-dessous dans sa description.

### Liste de contrôle d’une pull request

- [ ] Je peux expliquer chaque ligne du code, y compris celle générée avec l’IA.
- [ ] Chaque règle CF concernée a au moins un test.
- [ ] Les tests passent et la couverture ne baisse pas.
- [ ] Le cahier des charges indique où chaque règle est implémentée.
- [ ] Le script de la base de données est à jour.
- [ ] Le fichier de suivi est à jour.

## Quand un sprint est fini

Un sprint est fini quand ces cinq conditions sont remplies :

1. le résultat fonctionne à l’écran, avec le bon rôle (simulé jusqu’au sprint 9, puis Auth0) ;
2. les tests du back-end passent dans GitHub Actions, avec un test par scénario alternatif et par règle CF ;
3. tout le code est dans `main`, entré par des pull requests qui ferment les issues du sprint ;
4. le cahier des charges est à jour : scénarios, règles CF avec leur emplacement dans le code, endpoints ;
5. le script de la base de données et le fichier de suivi sont à jour.

### Tests et couverture

- Les règles métier se testent dans **Domain** et **Application**, sans base de données : ce sont les tests les plus nombreux et les plus rapides.
- Le nom d’un test cite la règle qu’il vérifie, par exemple `Annuler_MoinsDUnJourAvantDepart_Refuse`.
- La couverture de code est mesurée à chaque pull request et affichée dans GitHub Actions. Objectif choisi : au moins 80 % sur Domain et Application.

### Lien entre l’analyse et le code

L’énoncé exige que ce qui est dans l’analyse se trouve dans le code, et inversement. Chaque lien se lit dans les deux sens :

| Dans l’analyse | Dans le code |
| --- | --- |
| Exigence EF-CL-001 | Classe `ReserverVolUseCase` et son endpoint |
| Règle CF | Méthode du Domain ou contrainte SQL indiquée dans la règle, et son test |
| Scénario alternatif | Erreur métier renvoyée par le use case, et son test |
| Entité du schéma E-A | Classe du Domain et table du script SQL |

## Planning

```mermaid
gantt
    title Planning des sprints 2027 (remise le 30 mai avant 23h)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section P1
    Sprint 1 · Analyse et mise en place   :s1, 2027-01-04, 2027-01-17
    Sprint 2 · Référentiel et flotte       :s2, 2027-01-18, 2027-01-31
    Sprint 3 · Lignes (allégé)             :s3, 2027-02-01, 2027-02-14
    Sprint 4 · Planification des vols      :s4, 2027-02-15, 2027-02-28
    Sprint 5 · Recherche et tableaux       :s5, 2027-03-01, 2027-03-14
    Sprint 6 · Réservation                 :s6, 2027-03-15, 2027-03-28
    Sprint 7 · Modifier et annuler         :s7, 2027-03-29, 2027-04-11
    Sprint 8 · Retards et cascade          :s8, 2027-04-12, 2027-04-25
    section P1 et P2
    Sprint 9 · Comptes Auth0 et remplacement :s9, 2027-04-26, 2027-05-09
    Sprint 10 · Valises et livrables       :s10, 2027-05-10, 2027-05-23
    section Remise
    Marge · remise et répétition de l’oral :m, 2027-05-24, 2027-05-30
    Remise sur Moodle                      :milestone, r, 2027-05-30, 0d
```

Les P1 métier sont finis le 25 avril. Les comptes Auth0 arrivent au sprint 9, parce que l’authentification n’est pas encore vue en cours ni montrée dans le dépôt du professeur. Si elle est vue plus tôt, le sprint Auth0 remonte dans le planning.

## Détail des sprints

Chaque ligne du contenu devient une issue GitHub, rangée dans le milestone du sprint. Le sprint 1 pose la base commune : il termine l’analyse globale dont tout le reste dépend (règles, entités, schéma E-A).

| Sprint | Dates | Fonctionnalité | Contenu | Priorité | A besoin des sprints |
| --- | --- | --- | --- | --- | --- |
| 1 | 4 – 17 janv. | I. Analyse, mise en place | Compléter les règles CF, les entités et le schéma E-A ; créer la solution .NET en clean architecture et les projets de tests ; script SQL v1 ; choisir le front, la base et l’accès aux données ; GitHub Actions avec tests et couverture, protection de `main` | P1 | – |
| 2 | 18 – 31 janv. | A. Référentiel, C. Flotte | Gérer les aéroports (EF-AD-001) ; gérer les compagnies et leur rattachement (EF-AD-002) ; gérer la flotte (EF-GC-001) ; interface `IUtilisateurCourant` avec un faux utilisateur | P1 | 1 |
| 3 | 1 – 14 févr. | C. Lignes | Gérer les lignes, escales, coûts et supplément (EF-GC-002). Sprint allégé : vacances la semaine du 1er février | P1 | 2 |
| 4 | 15 – 28 févr. | D. Vols | Planifier les vols du mois et leurs prix, affecter les avions avec 30 minutes de rotation (EF-GC-003) ; paramétrer la taxe et le prix des valises (EF-GC-006) | P1 | 3 |
| 5 | 1 – 14 mars | D. Vols | Rechercher des vols, aller et retour (EF-VI-001) ; tableau des arrivées et départs (EF-VI-002) | P1 | 4 |
| 6 | 15 – 28 mars | E. Réservation | Vérifier les passagers : NIS et vols qui se chevauchent ; réserver pour 1 à 5 personnes avec paiement simulé et GUID (EF-CL-001) ; consulter sa réservation (EF-CL-002) ; chiffre d’affaires d’un vol (EF-GC-007) | P1 | 5 |
| 7 | 29 mars – 11 avr. | F. Après réservation | Modifier sa réservation (EF-CL-003) ; annuler avec pénalités (EF-CL-004) | P1 | 6 |
| 8 | 12 – 25 avr. | G. Exploitation | Déclarer un retard ou une avance sur un tronçon, propagation en cascade, statut sur les tableaux, remboursement 2 %/h (EF-GC-005) | P1 | 6 |
| 9 | 26 avr. – 9 mai | B. Comptes, G. Exploitation | Auth0 back et front avec les rôles, vraie version de `IUtilisateurCourant`, désignation du gestionnaire d’une compagnie (EF-AD-002) ; créer un compte (EF-VI-003) ; remplacer un avion et appliquer le supplément (EF-GC-004) | P1, P2 | 2, 4 et 6 |
| 10 | 10 – 23 mai | H. Valises, I. Livrables | Gérer ses valises : ajout et perte (EF-CL-005) ; diagrammes d’état et d’activité ; vérification complète analyse ↔ code ; script SQL final ; puis P3 : maquettes, liste des endpoints, finitions | P2, P3 | Tous |
| Marge | 24 – 30 mai | – | Remise sur Moodle le dimanche 30 mai avant 23h ; répétition de l’oral (démo, défense du code, de l’analyse et de la base) | – | Tous |

### Gérer les dépendances seul

- **Fausses données en attendant** : si un écran a besoin de données d’un sprint suivant, on les insère à la main dans le script de données de test.
- **Faux utilisateur jusqu’au sprint 9** : les use cases qui ont besoin de l’utilisateur connecté passent par l’interface `IUtilisateurCourant`. Jusqu’au sprint 9, une fausse version renvoie un client ou un gestionnaire fixe ; au sprint 9, la vraie version lit l’utilisateur Auth0, sans changer les use cases.
- **Fusionner souvent** : dès qu’une issue est finie, elle entre dans `main`, même si le sprint n’est pas terminé.
- **Retard sur un sprint** : on termine d’abord ses P1. Si le retard dépasse une semaine, on déplace un P2 vers le sprint 10 et on note la décision dans le suivi.

## Conversations et suivi

Chaque sprint a sa propre conversation avec Claude. Une conversation de pilotage sert à l’avancement, aux priorités et aux décisions qui touchent plusieurs sprints.

Le fichier `docs/suivi.md` relie les conversations. On le colle au début de chaque conversation de sprint, et on le met à jour à la fin, dans la pull request de l’issue. Il contient :

- le sprint en cours et la prochaine action ;
- l’avancement par sprint, avec une case à cocher par issue et son code EF ;
- ce que chaque fonctionnalité fournit aux suivantes : entités et leurs champs, endpoints de l’API ;
- les décisions prises et leur raison ;
- les questions ouvertes pour le professeur (calcul des pénalités d’annulation, arrondi des heures de retard).

### Fin de sprint

À la fin de chaque sprint, quatre lignes dans le suivi : ce qui est fini, ce qui glisse au sprint suivant, ce qui a pris plus de temps que prévu, et ce qu’on change pour le prochain sprint.

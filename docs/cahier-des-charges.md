# Cahier des charges — Gestion des vols et réservations

Dernière mise à jour : 20 décembre 2026

## 1. Contexte

### 1.1 Cadre

Ce projet est réalisé dans le cadre du cours de Projet SGBD. Il doit démontrer la maîtrise de l’analyse, de la conception d’une base de données et du développement d’un back-end .NET en clean architecture.

La remise (sources, analyse et script de la base de données) se fait sur Moodle le **dimanche 30 mai avant 23h**. Elle conditionne l’accès à l’oral d’1h sur Teams : présentation du projet, défense du code, de l’analyse et de la base de données.

### 1.2 Projet

Le projet consiste à développer une application de **gestion des vols d’aéroports et de réservations**. Elle permet de gérer plusieurs aéroports dans différents pays, les compagnies aériennes qui y sont rattachées, leurs flottes, leurs lignes et leurs vols, ainsi que les réservations des clients.

L’énoncé original figure en annexe, avec les interprétations personnelles qui précisent les points ambigus.

Principe directeur : ce qui est dans l’analyse se trouve dans le code, et inversement. Chaque exigence (EF) et chaque règle (CF) de ce document indique où elle est implémentée.

## 2. Analyse métier

### 2.1 Solution envisagée

La solution est composée d’une **API back-end en .NET** (clean architecture, pattern use case) et d’une **application front-end** qui la consomme. L’authentification passe par **Auth0**, côté back-end et côté front-end. Un rôle Auth0 détermine ce que chaque utilisateur peut faire.

Les utilisateurs peuvent :

- rechercher des vols et consulter les tableaux des arrivées et départs d’un aéroport, sans compte ;
- réserver des vols pour 1 à 5 personnes, puis modifier ou annuler leurs réservations et gérer leurs valises ;
- gérer les flottes, lignes, vols, prix et retards d’une compagnie ;
- gérer les aéroports et les compagnies.

### 2.2 Intervenants

| Acteur | Connexion | Périmètre |
| --- | --- | --- |
| Visiteur | Non connecté | Recherche de vols, tableaux des arrivées et départs, création de compte |
| Client | Auth0, rôle Client | Ses propres réservations : réserver, consulter, modifier, annuler, valises |
| Gestionnaire de compagnie | Auth0, rôle Gestionnaire | Une seule compagnie : flotte, lignes, vols, prix, retards, remplacement d’avion, chiffre d’affaires |
| Administrateur | Auth0, rôle Admin | Global : aéroports, compagnies et rattachement des compagnies aux aéroports |

Systèmes externes : **Auth0** (authentification) et le **module de paiement simulé**.

Il n’y a pas d’acteur « agent d’aéroport » : un retard concerne un vol, et le vol appartient à la compagnie. C’est donc le gestionnaire de compagnie qui le déclare, et l’aéroport concerné l’affiche sur son tableau.

## 3. Fonctions attendues

### 3.1 Exigences fonctionnelles

Chaque exigence correspond à un use case du diagramme (section 5) et à une classe UseCase dans la couche Application. Le préfixe indique l’acteur : VI (visiteur), CL (client), GC (gestionnaire de compagnie), AD (administrateur).

| Code | Exigence | Acteur |
| --- | --- | --- |
| EF-VI-001 | Rechercher des vols disponibles (départ, destination, date aller, date retour) | Visiteur |
| EF-VI-002 | Consulter le tableau des arrivées et départs d’un aéroport | Visiteur |
| EF-VI-003 | Créer un compte | Visiteur |
| EF-CL-001 | Réserver un vol pour 1 à 5 personnes | Client |
| EF-CL-002 | Consulter sa réservation (GUID) | Client |
| EF-CL-003 | Modifier sa réservation | Client |
| EF-CL-004 | Annuler sa réservation | Client |
| EF-CL-005 | Gérer ses valises (ajout, déclaration de perte) | Client |
| EF-GC-001 | Gérer la flotte d’avions | Gestionnaire |
| EF-GC-002 | Gérer les lignes (direct ou escales) et leurs coûts | Gestionnaire |
| EF-GC-003 | Planifier les vols d’une ligne et leurs prix par classe | Gestionnaire |
| EF-GC-004 | Remplacer un avion indisponible | Gestionnaire |
| EF-GC-005 | Déclarer un retard ou une avance | Gestionnaire |
| EF-GC-006 | Paramétrer la taxe de modification et le prix des valises | Gestionnaire |
| EF-GC-007 | Consulter le chiffre d’affaires d’un vol | Gestionnaire |
| EF-AD-001 | Gérer les aéroports | Administrateur |
| EF-AD-002 | Gérer les compagnies et leur rattachement aux aéroports | Administrateur |

### 3.2 Exigences non fonctionnelles

| Code | Exigence |
| --- | --- |
| ENF-001 | Plusieurs aéroports dans des pays différents |
| ENF-002 | Authentification Auth0 sur le back-end et le front-end, accès par rôle |
| ENF-003 | Un gestionnaire n’accède qu’aux données de sa propre compagnie |
| ENF-004 | Les tests du back-end tournent dans le dépôt Git, avec mesure de couverture de code |
| ENF-005 | Chaque fonctionnalité est développée dans une branche liée à un work item, puis intégrée par merge request |
| ENF-006 | L’API expose des endpoints documentés (liste en section 12) |

## 4. Contraintes techniques

Ces contraintes sont imposées par l’énoncé. Les choix laissés libres sont tranchés en section 12.

| Domaine | Contrainte | Choix |
| --- | --- | --- |
| Back-end | Obligatoire, en .NET | API REST .NET |
| Architecture | Clean architecture obligatoire | Couches Domain, Application, Infrastructure, API |
| Couche Application | Pattern use case obligatoire | Une classe par exigence EF |
| Front-end | Libre : Windows Forms ou web | À décider (section 12) |
| Base de données | Libre | À décider (section 12) |
| Accès aux données | ADO.NET, Dapper ou Entity Framework | À décider (section 12) |
| Authentification | Auth0, back-end et front-end | Auth0 avec rôles Client, Gestionnaire, Admin |
| Gestion de sources | Git obligatoire : work items, branches, merge requests | Une branche par work item |
| Tests | Obligatoires pour le back-end, exécutés dans Git, avec couverture de code | Pipeline CI sur chaque merge request |
| Remise | Sources, analyse et script de la base de données | Moodle, dimanche 30 mai avant 23h |

## 5. Diagramme des cas d’utilisation

![Diagramme des cas d’utilisation : 4 acteurs, 17 use cases, 4 includes](images/cas-utilisation.png)

Système de gestion aéroportuaire\
Visiteur\
Client\
Gestionnaire · de compagnie\
Administrateur\
Rechercher des vols\
Consulter le tableau des vols\
Créer un compte\
Réserver un vol\
Consulter sa réservation\
Modifier sa réservation\
Annuler sa réservation\
Gérer ses valises\
Gérer la flotte\
Gérer les lignes et coûts\
Planifier les vols et prix\
Remplacer un avion\
Déclarer un retard / avance\
Paramétrer taxe et valises\
Consulter le CA d’un vol\
Gérer les aéroports\
Gérer les compagnies\
Vérifier les passagers\
Payer (simulation)\
Propager le retard\
Rembourser\
«include» : étape toujours exécutée par le use case d’origine · Généralisation : le Client peut faire tout ce que fait le Visiteur

Chaque ellipse correspond à une exigence EF et à une classe UseCase dans la couche Application. Les quatre étapes communes (en couleur) ne sont lancées par aucun acteur : le système les exécute pendant un autre use case, et elles deviennent des services réutilisés dans le code.

## 6. Scénarios des use cases — Visiteur et Client

Chaque scénario suit le même modèle : acteur, préconditions, scénario nominal, scénarios alternatifs, postconditions. Chaque scénario alternatif correspond à au moins un test unitaire.

### EF-VI-001 — Rechercher des vols

**Acteur :** Visiteur (ou Client).

**Scénario nominal :**

1. L’utilisateur saisit l’aéroport de départ, la destination, la date aller et, s’il le souhaite, une date retour.
2. Le système affiche les vols qui correspondent, avec pour chaque vol : horaires, escales, places restantes et prix par classe.
3. Pour un aller-retour, le système affiche deux listes : les vols aller et les vols retour.

**Alternatives :**

- **2a.** Aucun vol ne correspond : le système l’indique.
- **1a.** Date retour avant la date aller, ou date passée : recherche refusée.

**Note :** un aller-retour donne deux réservations séparées, une par vol.

**Règles :** CF-AA-002, CF-RV-021, CF-RC-010

### EF-VI-002 — Consulter le tableau des arrivées et départs

**Acteur :** Visiteur.

**Scénario nominal :**

1. L’utilisateur choisit un aéroport.
2. Le système affiche deux tableaux : les départs et les arrivées du jour. Chaque ligne indique le vol, la compagnie, la provenance ou la destination, l’heure prévue, l’heure estimée et le statut (À l’heure, Retardé, En avance, Parti, Arrivé).

**Règles :** CF-AA-003, CF-RS-025, CF-RC-011

### EF-VI-003 — Créer un compte

**Acteur :** Visiteur.

**Scénario nominal :**

1. Le visiteur s’inscrit via Auth0.
2. Le système crée le compte avec le rôle Client.

**Alternative :** **1a.** Adresse e-mail déjà utilisée : Auth0 refuse l’inscription.

**Règles :** CF-AA-007

### EF-CL-001 — Réserver un vol

**Acteur :** Client.

**Préconditions :** le client est connecté et le vol n’est pas encore parti.

**Scénario nominal :**

1. Le client choisit un vol et une classe (économie, affaires ou première).
2. Le système affiche le prix par personne pour cette classe.
3. Le client indique le nombre de passagers (1 à 5) et saisit le nom et le NIS de chacun.
4. Le système **vérifie les passagers** (include) : chaque NIS est valide et aucun passager n’est déjà sur un vol qui se chevauche.
5. Le système vérifie qu’il reste assez de places dans la classe choisie.
6. Le client ajoute éventuellement des valises (prix par valise et par personne).
7. Le système affiche le total : places plus valises.
8. Le client accepte et le système lance le **paiement simulé** (include).
9. Le système enregistre la réservation au nom du client, génère un GUID, occupe les places et ajoute le montant au chiffre d’affaires du vol.
10. Le système affiche le GUID.

**Alternatives :**

- **3a.** Plus de 5 passagers : refus.
- **4a.** NIS invalide : le système indique lequel et revient à l’étape 3.
- **4b.** Passager déjà sur un vol qui se chevauche : le système indique qui et sur quel vol, puis revient à l’étape 3.
- **4c.** Même NIS saisi deux fois : refus.
- **5a.** Pas assez de places : le système propose une autre classe ou un autre vol.
- **8a.** Refus du prix ou échec du paiement : rien n’est enregistré.

**Postconditions :** la réservation existe avec son GUID, les places sont occupées, le chiffre d’affaires du vol est à jour.

**Règles :** CF-AA-004, CF-RS-018 à 022, CF-RV-009 à 013, CF-RV-023, CF-RC-001 à 003, CF-RC-010

### EF-CL-002 — Consulter sa réservation

**Acteur :** Client.

**Scénario nominal :**

1. Le client ouvre la liste de ses réservations, ou en recherche une par son GUID.
2. Le système affiche le vol, les passagers, la classe, les valises, le montant payé, le statut du vol et, le cas échéant, les remboursements.

**Alternative :** **1a.** GUID inconnu ou réservation d’un autre client : le système répond « réservation introuvable ».

**Règles :** CF-AA-005, CF-AA-010

### EF-CL-003 — Modifier sa réservation

**Acteur :** Client.

**Préconditions :** la réservation appartient au client et le départ est dans **plus de 5 jours**.

**Scénario nominal :**

1. Le client choisit ce qu’il modifie : un autre vol (même compagnie, même trajet), une autre classe et/ou les passagers (5 maximum).
2. Le système **vérifie les passagers** (include).
3. Le système vérifie les places disponibles.
4. Le système calcule le montant à payer : la taxe de x % fixée par la compagnie, appliquée au montant de départ, plus la différence de prix si le nouveau tarif est plus cher.
5. Le client accepte et le système lance le **paiement simulé** (include).
6. Le système met à jour la réservation (même GUID), libère les anciennes places, occupe les nouvelles et met à jour le chiffre d’affaires des vols concernés.

**Alternatives :**

- **Pré.** Départ dans 5 jours ou moins : modification refusée.
- **2a, 3a.** Mêmes erreurs que pour la réservation.
- **5a.** Refus ou échec du paiement : rien ne change.

**Note :** si le nouveau tarif est moins cher, la différence n’est pas remboursée.

**Règles :** CF-AA-005, CF-RS-021, CF-RV-009 à 011, CF-RV-013 à 015, CF-RV-023, CF-RC-001, CF-RC-005, CF-RC-010

### EF-CL-004 — Annuler sa réservation

**Acteur :** Client.

**Préconditions :** la réservation appartient au client et le départ est dans **plus d’1 jour**.

**Scénario nominal :**

1. Le client demande l’annulation de sa réservation (toujours la réservation entière).
2. Le système calcule la pénalité selon le délai avant le départ et affiche le montant remboursé.
3. Le client confirme.
4. Le système annule la réservation, libère les places, enregistre le remboursement et retire ce montant du chiffre d’affaires du vol.

**Alternatives :**

- **Pré.** Départ dans 1 jour ou moins : annulation refusée.
- **3a.** Le client ne confirme pas : rien ne change.

**Pénalité d’annulation :**

| Délai avant le départ | Perte | Remboursé |
| --- | --- | --- |
| Moins de 7 jours | 100 % | 0 % |
| 7 à 13 jours | 80 % | 20 % |
| 14 à 20 jours | 60 % | 40 % |
| 21 à 27 jours | 40 % | 60 % |
| 28 à 34 jours | 20 % | 80 % |
| 35 jours ou plus | 0 % | 100 % |

**Règles :** CF-AA-005, CF-RV-016, CF-RV-017, CF-RC-006

### EF-CL-005 — Gérer ses valises

**Acteur :** Client.

**Préconditions :** la réservation appartient au client.

**Scénario nominal (ajout) :**

1. Le client choisit un passager de sa réservation et le nombre de valises à ajouter.
2. Le système calcule le prix : nombre de valises × prix par valise fixé par la compagnie.
3. Le client accepte et le système lance le paiement simulé.
4. Le système enregistre les valises, chacune avec un identifiant, et ajoute le montant au chiffre d’affaires du vol.

**Scénario nominal (perte) :**

1. Après l’arrivée du vol, le client déclare une valise perdue.
2. Le système passe la valise au statut « Perdue » et la déclaration devient visible pour le gestionnaire de la compagnie.

**Alternatives :**

- **1a.** Vol déjà parti : ajout de valise refusé.
- **P1a.** Vol pas encore arrivé : déclaration de perte refusée.
- **3a.** Refus ou échec du paiement : rien n'est enregistré.

**Règles :** CF-AA-005, CF-RS-023, CF-RV-013, CF-RV-018, CF-RV-019, CF-RC-002

## 7. Scénarios des use cases — Gestionnaire et Administrateur

Pour tous les use cases du gestionnaire, une précondition commune s’applique : le gestionnaire est connecté et l’objet concerné (avion, ligne, vol) appartient à sa compagnie. Sinon, le système refuse l’action.

### EF-GC-001 — Gérer la flotte

**Acteur :** Gestionnaire.

**Scénario nominal :**

1. Le gestionnaire ajoute, modifie ou retire un avion de sa compagnie.
2. Pour chaque avion, il saisit l’immatriculation, le modèle et le nombre de places en affaires, en première et en économie.
3. Le système enregistre l’avion.

**Alternatives :**

- **2a.** Immatriculation déjà utilisée, ou nombre de places négatif : refus.
- **1a.** Retrait d’un avion affecté à un vol futur : refus, il faut d’abord le remplacer sur ces vols (EF-GC-004).

**Règles :** CF-AA-006, CF-RS-007 à 009, CF-RV-003, CF-RV-004

### EF-GC-002 — Gérer les lignes et leurs coûts

**Acteur :** Gestionnaire.

**Scénario nominal :**

1. Le gestionnaire crée une ligne : aéroport de départ, aéroport d’arrivée et, s’il y en a, les escales dans l’ordre.
2. Il saisit le coût de la ligne et le pourcentage de supplément appliqué en cas de remplacement d’avion.
3. Le système enregistre la ligne et ses tronçons (un tronçon par étape : départ → escale 1 → … → arrivée).

**Alternatives :**

- **1a.** Un aéroport de la ligne n’est pas rattaché à la compagnie : refus.
- **1b.** Un même aéroport apparaît deux fois dans la ligne (départ, escales ou arrivée) : refus.
- **2a.** Coût ou supplément négatif : refus.

**Règles :** CF-AA-006, CF-RS-010 à 013, CF-RV-005, CF-RV-006, CF-RV-020

### EF-GC-003 — Planifier les vols et leurs prix

**Acteur :** Gestionnaire.

**Scénario nominal :**

1. Le gestionnaire choisit une ligne et un mois.
2. Il définit les horaires : jours et heures de départ, éventuellement plusieurs fois par jour, et l’heure prévue de chaque tronçon.
3. Il affecte un avion à chaque vol et fixe le prix par classe.
4. Le système crée les vols du mois. Les places disponibles de chaque vol reprennent celles de l’avion.

**Alternatives :**

- **3a.** L’avion est déjà affecté à un autre vol sur ce créneau (temps de rotation de 30 minutes compris) : refus pour ce vol.
- **3b.** Prix négatif : refus.
- **3c.** Escale prévue de moins de 30 minutes : refus.

**Règles :** CF-AA-006, CF-RS-014 à 017, CF-RV-007, CF-RV-020, CF-RV-024

### EF-GC-004 — Remplacer un avion

**Acteur :** Gestionnaire.

**Préconditions :** le vol n’est pas encore parti.

**Scénario nominal :**

1. Le gestionnaire choisit le vol et indique que son avion est indisponible.
2. Le système cherche les avions compatibles : même compagnie, au moins autant de places dans **chaque** classe, et libres sur ce créneau (temps de rotation de 30 minutes compris).
3. Le gestionnaire choisit un avion dans la liste.
4. Le système affecte le nouvel avion et applique le supplément : coût du vol = coût de la ligne × (1 + supplément %).
5. Les réservations existantes restent valables, sans changement de prix pour les clients.

**Alternative :** **2a.** Aucun avion compatible : le système l’indique (l’annulation d’un vol est hors du périmètre du projet).

**Exemple de compatibilité** pour un vol prévu avec 20 places affaires, 10 en première et 150 en économie :

| Avion | Affaires | Première | Économie | Compatible |
| --- | --- | --- | --- | --- |
| X | 24 | 12 | 160 | Oui : toutes les classes sont supérieures ou égales |
| Y | 30 | 8 | 200 | Non : 8 places en première, il en faut 10 |
| Z | 20 | 10 | 150 | Oui : identique |

**Règles :** CF-AA-006, CF-RV-007, CF-RV-008, CF-RV-022, CF-RC-004

### EF-GC-005 — Déclarer un retard ou une avance

**Acteur :** Gestionnaire.

**Scénario nominal :**

1. Le gestionnaire choisit un vol, puis le tronçon concerné.
2. Il saisit la nouvelle heure estimée (ou réelle) de départ ou d’arrivée.
3. Le système calcule l’écart avec l’heure prévue : retard ou avance.
4. Le système **propage le retard** (include) sur les tronçons suivants du même vol, puis sur les vols suivants du même avion dans la journée.
5. Les tableaux des aéroports concernés et les réservations affichent les nouvelles heures et le statut.
6. Quand le gestionnaire enregistre l’heure d’arrivée réelle du dernier tronçon, le vol passe au statut « Arrivé ».
7. Le système lance alors le **remboursement** (include) : 2 % du montant de chaque réservation par heure complète de retard à l’arrivée finale.

**Alternatives :**

- **3a.** Retard récupéré ou avance : le système recalcule la cascade. Les vols suivants reviennent à leur horaire prévu, jamais plus tôt.
- **7a.** Aucun retard à l’arrivée finale : pas de remboursement.

**Règle de propagation :** départ du tronçon ou du vol suivant = le plus tard entre son heure prévue et l’arrivée précédente + 30 minutes.

| Vol | Départ prévu | Arrivée prévue | Arrivée réelle | Départ suivant recalculé |
| --- | --- | --- | --- | --- |
| A | 08:00 | 10:00 | 11:00 (+1h) | 11:30 |
| B | 10:30 | 12:30 | 13:30 (+1h) | 14:00 |
| C | 13:00 | 15:00 | 16:00 (+1h) | — |

Sans marge entre les vols, le retard d’1h se propage en entier. Si le vol B était prévu à 13:00, le battement absorberait le retard du vol A.

**Règles :** CF-AA-006, CF-RS-025, CF-RC-007, CF-RC-008, CF-RC-011

### EF-GC-006 — Paramétrer la taxe de modification et le prix des valises

**Acteur :** Gestionnaire.

**Scénario nominal :**

1. Le gestionnaire saisit le pourcentage de taxe de modification et le prix par valise de sa compagnie.
2. Le système enregistre les valeurs. Elles s’appliquent aux modifications et aux ajouts de valises faits ensuite.

**Alternative :** **1a.** Valeur négative : refus.

**Règles :** CF-AA-006, CF-RS-024, CF-RV-020

### EF-GC-007 — Consulter le chiffre d’affaires d’un vol

**Acteur :** Gestionnaire.

**Scénario nominal :**

1. Le gestionnaire choisit un vol.
2. Le système affiche le chiffre d’affaires (réservations, taxes de modification et valises payées, moins les remboursements), le coût du vol (avec le supplément éventuel) et le nombre de places occupées par classe.
3. Le système affiche aussi les valises déclarées perdues sur ce vol (passager et identifiant de la valise).

**Règles :** CF-AA-006, CF-RC-004, CF-RC-009

### EF-AD-001 — Gérer les aéroports

**Acteur :** Administrateur.

**Scénario nominal :**

1. L’administrateur ajoute, modifie ou supprime un aéroport : code (par exemple BRU), nom, ville et pays.
2. Le système enregistre l’aéroport.

**Alternatives :**

- **1a.** Code d’aéroport déjà utilisé : refus.
- **1b.** Suppression d’un aéroport utilisé par une ligne : refus.

**Règles :** CF-AA-001, CF-RS-001, CF-RS-002, CF-RV-001

### EF-AD-002 — Gérer les compagnies

**Acteur :** Administrateur.

**Scénario nominal :**

1. L’administrateur crée ou modifie une compagnie : nom et code.
2. Il la rattache à un ou plusieurs aéroports.
3. Il désigne son gestionnaire (compte Auth0 avec le rôle Gestionnaire).
4. Le système enregistre la compagnie.

**Alternatives :**

- **1a.** Code de compagnie déjà utilisé : refus.
- **2a.** Aucun aéroport sélectionné : refus, une compagnie est rattachée à au moins un aéroport.
- **2b.** Retrait d’un aéroport utilisé par une ligne de la compagnie : refus.

**Règles :** CF-AA-008, CF-AA-009, CF-RS-003 à 006, CF-RV-002

## 8. Diagrammes d’état et d’activité

À compléter : diagrammes d’état du Vol (À l’heure → Retardé / En avance → Parti → Arrivé) et de la Réservation (Payée → Modifiée → Annulée), diagramme d’activité de la déclaration de retard avec la cascade.

## 9. Contraintes fonctionnelles

### 9.1 Règles d’accès et d’autorisation (CF-AA)

Ces règles disent qui a le droit de faire ou de voir quoi. Les emplacements sont prévus et seront confirmés pendant les sprints.

| Code | Règle | EF | Emplacement prévu |
| --- | --- | --- | --- |
| CF-AA-001 | Seul un administrateur peut ajouter, modifier ou supprimer un aéroport. | EF-AD-001 | API : rôle Admin |
| CF-AA-002 | Un visiteur peut rechercher des vols sans être connecté. | EF-VI-001 | API : accès public |
| CF-AA-003 | Un visiteur peut consulter le tableau des arrivées et départs sans être connecté. | EF-VI-002 | API : accès public |
| CF-AA-004 | Seul un utilisateur connecté avec le rôle Client peut réserver un vol. | EF-CL-001 | API : rôle Client |
| CF-AA-005 | Un client peut consulter, modifier et annuler uniquement ses propres réservations, et gérer uniquement leurs valises. | EF-CL-002 à 005 | Application : use cases |
| CF-AA-006 | Un gestionnaire peut gérer uniquement les avions, les lignes et les vols de sa propre compagnie. | EF-GC-001 à 007 | Application : use cases |
| CF-AA-007 | Toute personne qui crée un compte reçoit automatiquement le rôle Client. | EF-VI-003 | Auth0 |
| CF-AA-008 | Seul un administrateur peut désigner le gestionnaire d’une compagnie. | EF-AD-002 | API : rôle Admin |
| CF-AA-009 | Seul un administrateur peut créer ou modifier une compagnie et la rattacher à un ou plusieurs aéroports. | EF-AD-002 | API : rôle Admin |
| CF-AA-010 | Le système répond « réservation introuvable » si le GUID n’existe pas ou si la réservation appartient à un autre client. | EF-CL-002 | Application : erreur 404 |
| CF-AA-011 | L’API accède à la base de données uniquement via l’utilisateur SQL `UserApiVols`, qui n’a que les droits nécessaires. | Toutes | Script SQL et configuration de l’API |

### 9.2 Règles de structure (CF-RS)

Ces règles disent comment les données sont faites et reliées entre elles.

| Code | Règle | EF | Emplacement prévu |
| --- | --- | --- | --- |
| CF-RS-001 | Le code d’un aéroport est unique. | EF-AD-001 | DB : `UNIQUE` |
| CF-RS-002 | Un aéroport a obligatoirement un code, un nom, une ville et un pays. | EF-AD-001 | Domain · DB : `NOT NULL` |
| CF-RS-003 | Une compagnie est rattachée à au moins un aéroport. | EF-AD-002 | Domain |
| CF-RS-004 | Un gestionnaire s’occupe d’une seule compagnie. | EF-AD-002 | DB : `UNIQUE` |
| CF-RS-005 | Le code d’une compagnie est unique. | EF-AD-002 | DB : `UNIQUE` |
| CF-RS-006 | Une compagnie a obligatoirement un code et un nom. | EF-AD-002 | Domain · DB : `NOT NULL` |
| CF-RS-007 | L’immatriculation d’un avion est unique. | EF-GC-001 | DB : `UNIQUE` |
| CF-RS-008 | Un avion a obligatoirement une immatriculation, un modèle et un nombre de places en affaires, en première et en économie. | EF-GC-001 | Domain · DB : `NOT NULL` |
| CF-RS-009 | Un avion appartient à une seule compagnie. | EF-GC-001 | DB : clé étrangère obligatoire |
| CF-RS-010 | Une ligne a obligatoirement un aéroport de départ, un aéroport d’arrivée, un coût et un pourcentage de supplément en cas de remplacement d’avion. | EF-GC-002 | Domain · DB : `NOT NULL` |
| CF-RS-011 | Une ligne a zéro, une ou plusieurs escales, enregistrées dans l’ordre de passage. | EF-GC-002 | Domain · DB : numéro d’ordre |
| CF-RS-012 | Une ligne est composée d’au moins un tronçon. | EF-GC-002 | Domain |
| CF-RS-013 | Une ligne appartient à une seule compagnie. | EF-GC-002 | DB : clé étrangère obligatoire |
| CF-RS-014 | Un vol concerne une seule ligne, et une ligne peut avoir zéro ou plusieurs vols. | EF-GC-003 | DB : clé étrangère obligatoire |
| CF-RS-015 | Un vol est assuré par un seul avion, le même pour tous ses tronçons. | EF-GC-003 | DB : clé étrangère obligatoire |
| CF-RS-016 | Un vol possède un prix pour chaque classe (économie, affaires, première). | EF-GC-003 | Domain · DB : `NOT NULL` |
| CF-RS-017 | Chaque tronçon d’un vol a une heure prévue de départ et une heure prévue d’arrivée. | EF-GC-003 | Domain · DB : `NOT NULL` |
| CF-RS-018 | Une réservation est identifiée par un GUID unique. | EF-CL-001 | DB : clé primaire ou `UNIQUE` |
| CF-RS-019 | Une réservation concerne un seul vol et une seule classe. | EF-CL-001 | DB : clé étrangère obligatoire |
| CF-RS-020 | Une réservation appartient à un seul client. | EF-CL-001 | DB : clé étrangère obligatoire |
| CF-RS-021 | Une réservation contient de 1 à 5 passagers. | EF-CL-001, EF-CL-003 | Domain |
| CF-RS-022 | Un passager a obligatoirement un nom et un NIS. | EF-CL-001 | Domain · DB : `NOT NULL` |
| CF-RS-023 | Une valise a un identifiant unique et appartient à un seul passager. | EF-CL-005 | DB : clé primaire et clé étrangère |
| CF-RS-024 | Une compagnie possède un pourcentage de taxe de modification et un prix par valise. | EF-GC-006 | Domain · DB : `NOT NULL` |
| CF-RS-025 | Un vol a un seul statut à la fois : À l’heure, Retardé, En avance, Parti ou Arrivé. | EF-VI-002, EF-GC-005 | Domain : énumération · DB : `CHECK` |

### 9.3 Règles de validation (CF-RV)

Ces règles disent si une action est permise au moment où on la demande.

| Code | Règle | EF | Emplacement prévu |
| --- | --- | --- | --- |
| CF-RV-001 | Un aéroport utilisé par une ligne ne peut pas être supprimé. | EF-AD-001 | Application · DB : clé étrangère |
| CF-RV-002 | Un aéroport ne peut pas être retiré d’une compagnie s’il est utilisé par une de ses lignes. | EF-AD-002 | Application |
| CF-RV-003 | Un avion affecté à un vol futur ne peut pas être retiré de la flotte. | EF-GC-001 | Application |
| CF-RV-004 | Le nombre de places d’un avion ne peut être négatif dans aucune classe. | EF-GC-001 | Domain · DB : `CHECK` |
| CF-RV-005 | Une ligne utilise uniquement des aéroports rattachés à sa compagnie. | EF-GC-002 | Application |
| CF-RV-006 | Un même aéroport ne peut apparaître qu’une seule fois dans une ligne (départ, escales et arrivée). | EF-GC-002 | Domain |
| CF-RV-007 | Un avion ne peut pas être affecté à deux vols qui se chevauchent, 30 minutes de rotation comprises. | EF-GC-003, EF-GC-004 | Application |
| CF-RV-008 | Un avion de remplacement doit être de la même compagnie, avoir au moins autant de places dans chaque classe que l’avion prévu et être libre sur le créneau, 30 minutes de rotation comprises. | EF-GC-004 | Domain · Application |
| CF-RV-009 | Le NIS de chaque passager doit être un numéro de registre national belge valide : 11 chiffres, dont les 2 derniers sont le numéro de contrôle correct. | EF-CL-001, EF-CL-003 | Domain |
| CF-RV-010 | Un passager, titulaire ou accompagnant, ne peut pas être sur deux vols qui se chevauchent dans le temps. La vérification se fait par son NIS. | EF-CL-001, EF-CL-003 | Application |
| CF-RV-011 | Une réservation est acceptée uniquement s’il reste au moins autant de places que de passagers dans la classe choisie. | EF-CL-001, EF-CL-003 | Domain |
| CF-RV-012 | On peut réserver un vol uniquement s’il n’est pas encore parti. | EF-CL-001 | Domain |
| CF-RV-013 | Une réservation, une modification ou un ajout de valise est enregistré uniquement si le client accepte le prix et si le paiement simulé réussit. Sinon, rien ne change. | EF-CL-001, EF-CL-003, EF-CL-005 | Application |
| CF-RV-014 | Une réservation peut être modifiée uniquement si le départ est dans plus de 5 jours. | EF-CL-003 | Domain |
| CF-RV-015 | En cas de changement de vol, le nouveau vol doit être de la même compagnie et avoir le même aéroport de départ et d’arrivée. | EF-CL-003 | Domain |
| CF-RV-016 | Une réservation peut être annulée uniquement si le départ est dans plus d’1 jour. | EF-CL-004 | Domain |
| CF-RV-017 | Une annulation porte toujours sur la réservation entière. | EF-CL-004 | Domain |
| CF-RV-018 | Une valise peut être ajoutée uniquement si le vol n’est pas encore parti. | EF-CL-005 | Domain |
| CF-RV-019 | Une valise peut être déclarée perdue uniquement après l’arrivée du vol. | EF-CL-005 | Domain |
| CF-RV-020 | Un prix, un coût ou un pourcentage (supplément, taxe) ne peut pas être négatif. | EF-GC-002, EF-GC-003, EF-GC-006 | Domain · DB : `CHECK` |
| CF-RV-021 | La date aller d’une recherche ne peut pas être passée, et la date retour ne peut pas être avant la date aller. | EF-VI-001 | Application |
| CF-RV-022 | L’avion d’un vol peut être remplacé uniquement si le vol n’est pas encore parti. | EF-GC-004 | Domain |
| CF-RV-023 | Un même NIS ne peut apparaître qu’une seule fois dans une réservation. | EF-CL-001, EF-CL-003 | Domain · DB : `UNIQUE` |
| CF-RV-024 | Une escale est prévue pour durer au moins 30 minutes. | EF-GC-003 | Domain |

### 9.4 Règles de calcul (CF-RC)

Ces règles donnent les formules utilisées par l’application.

| Code | Règle | EF | Emplacement prévu |
| --- | --- | --- | --- |
| CF-RC-001 | Numéro de contrôle du NIS = 97 − (9 premiers chiffres mod 97). Pour une personne née à partir de 2000, on ajoute un 2 devant les 9 chiffres avant le calcul. | EF-CL-001, EF-CL-003 | Domain |
| CF-RC-002 | Prix des valises = nombre de valises × prix par valise fixé par la compagnie. | EF-CL-001, EF-CL-005 | Domain |
| CF-RC-003 | Total d’une réservation = (nombre de passagers × prix de la classe choisie) + prix des valises. | EF-CL-001 | Domain |
| CF-RC-004 | Coût d’un vol = coût de la ligne. Si l’avion a été remplacé, coût du vol = coût de la ligne × (1 + supplément %). | EF-GC-004, EF-GC-007 | Domain |
| CF-RC-005 | Montant à payer pour une modification = (taxe % × montant déjà payé) + différence de prix si le nouveau tarif est plus cher. S’il est moins cher, la différence n’est pas remboursée. | EF-CL-003 | Domain |
| CF-RC-006 | Remboursement d’une annulation = montant déjà payé × 20 % × nombre de semaines complètes avant le départ, avec un maximum de 100 %. | EF-CL-004 | Domain |
| CF-RC-007 | Remboursement d’un retard = montant déjà payé × 2 % × nombre d’heures complètes de retard à l’arrivée finale. | EF-GC-005 | Domain |
| CF-RC-008 | Départ du tronçon ou du vol suivant = le plus tard entre son heure prévue et l’arrivée précédente + 30 minutes. | EF-GC-005 | Domain |
| CF-RC-009 | Chiffre d’affaires d’un vol = montants payés (réservations, modifications et valises) − remboursements. | EF-GC-007 | Domain |
| CF-RC-010 | Places restantes dans une classe = places de l’avion dans cette classe − places occupées par les réservations non annulées. | EF-VI-001, EF-CL-001, EF-CL-003 | Domain |
| CF-RC-011 | Écart = heure estimée ou réelle − heure prévue. Positif : retard. Négatif : avance. | EF-GC-005, EF-VI-002 | Domain |

## 10. Description des entités

Une ligne est un trajet en général, un vol est un départ précis de cette ligne. De même, un **tronçon** est un morceau de la ligne, sans date, et une **étape** est ce tronçon réalisé par un vol précis, avec ses heures.

| Entité | Description | Attributs | Règles |
| --- | --- | --- | --- |
| Aéroport | Un aéroport où les vols partent et arrivent. | id, code, nom, ville, pays | CF-RS-001, CF-RS-002 |
| Compagnie | Une compagnie aérienne, avec ses réglages de prix. | id, code, nom, pourcentage de taxe de modification, prix par valise | CF-RS-003, CF-RS-005, CF-RS-006, CF-RS-024 |
| Utilisateur | Une personne qui a un compte Auth0. Le mot de passe reste chez Auth0. | id, identifiant Auth0, e-mail, nom, prénom, rôle (Client, Gestionnaire, Admin) | CF-RS-004, CF-RS-020 |
| Avion | Un avion de la flotte d’une compagnie. | id, immatriculation, modèle, places économie, places affaires, places première | CF-RS-007 à 009 |
| Ligne | Un trajet proposé par une compagnie. Son départ est celui du premier tronçon, son arrivée celle du dernier. | id, coût, pourcentage de supplément | CF-RS-010, CF-RS-013 |
| Tronçon | Un morceau d’une ligne entre deux aéroports, sans escale. | id, ordre de passage | CF-RS-011, CF-RS-012 |
| Vol | Un départ précis d’une ligne, avec un avion et des prix. | id, prix économie, prix affaires, prix première, statut, avion remplacé | CF-RS-014 à 016, CF-RS-025 |
| Étape | Un tronçon réalisé par un vol, avec ses heures. | id, départ prévu, arrivée prévue, départ estimé, arrivée estimée, départ réel, arrivée réelle | CF-RS-017 |
| Réservation | L’achat de places par un client sur un vol, dans une classe. | id (GUID), classe, montant payé, montant remboursé, statut (Payée, Modifiée, Annulée) | CF-RS-018 à 021 |
| Passager | Une personne dans une réservation. | id, NIS, nom, prénom | CF-RS-022 |
| Valise | Une valise d’un passager. | id, statut (Enregistrée, Perdue) | CF-RS-023 |

## 11. Schéma E-A et schéma relationnel

À compléter.

## 12. Analyse technique

À compléter : choix du front-end, de la base de données et de l’accès aux données ; détail des couches de la clean architecture ; liste des endpoints ; organisation Git et pipeline de tests.

## 13. Maquettes d’écrans

À compléter.

## Annexe — Interprétations personnelles de l’énoncé

L’énoncé laisse plusieurs points ouverts. Voici les choix retenus et leur justification.

| Sujet | Énoncé | Interprétation retenue |
| --- | --- | --- |
| Déclaration des retards | « L’aéroport cible devra indiquer les retards » | Le gestionnaire de la compagnie déclare le retard ; l’aéroport l’affiche sur son tableau. Pas d’acteur agent d’aéroport. |
| Réservations simultanées | « L’utilisateur ne peut pas faire 2 réservations en même temps » | Un passager (titulaire ou accompagnant) ne peut pas être sur deux vols qui se chevauchent dans le temps. Vérification par NIS. |
| NIS | « Chaque personne sera validée par un NIS valide » | Numéro de registre national belge (11 chiffres). Contrôle = 97 − (9 premiers chiffres mod 97), avec un 2 ajouté devant pour les personnes nées à partir de 2000. |
| Aller-retour | Recherche avec date aller et retour | Deux réservations séparées, une par vol. |
| Modification | Taxe de x % gérée par la compagnie ; interdite 5 jours avant le départ | Taxe appliquée au montant de départ, plus la différence si le nouveau tarif est plus cher. Pas de remboursement si moins cher. |
| Annulation | Interdite 1 jour avant ; « perd 100 % et 20 % chaque semaine avant » | Moins de 7 jours : perte de 100 %, puis 20 % de moins par semaine supplémentaire (0 % à partir de 35 jours). Toujours la réservation entière. |
| Chiffre d’affaires | Somme des réservations | Une réservation annulée ne laisse dans le CA que la pénalité retenue. |
| Escales | « Attention aux escales » | Un vol est composé de tronçons ; un retard se déclare sur un tronçon. |
| Cascade | Rotations à 30 minutes, retards en cascade | Départ suivant (tronçon ou vol) = le plus tard entre l’heure prévue et l’arrivée précédente + 30 minutes. Jamais plus tôt que l’heure prévue. Les 30 minutes valent aussi pour les escales. |
| Remboursement retard | 2 % par heure de retard | Calculé à l’arrivée réelle, sur le retard à la destination finale, en heures complètes (2h45 = 2h = 4 %). |
| « Prévenir » | Prévenir des retards et avances | Statut affiché sur les tableaux et dans les réservations ; pas d’envoi d’e-mails. |
| Remplacement d’avion | Mêmes caractéristiques ou plus ; supplément en % | Comparaison classe par classe. Pourcentage défini sur la ligne, payé par la compagnie (coût, pas prix). La position physique de l’avion n’est pas vérifiée (simplification volontaire). |
| Avion et escales | « Un avion pourra être mis à un vol » | Un seul avion assure tout le vol, escales comprises. Pas de changement d’avion entre deux tronçons. |

Points à confirmer avec le professeur : le calcul des pénalités d’annulation et l’arrondi des heures de retard.

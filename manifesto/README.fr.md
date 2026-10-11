[English](README.en.md) · [Italiano](README.it.md) · **Français** · [Español](README.es.md) · [Deutsch](README.de.md) · [Română](README.ro.md) · [Polski](README.pl.md)

> **État de la traduction :** traduction complète de la v0.2 ; relecture technique par une personne francophone demandée. Le [texte italien](README.it.md) fait foi jusqu’à cette relecture.

# R.AI.O.D.
**Research AI Open Source Developers**  
*Intelligence distribuée · Connaissance partagée · Open source*

## Manifeste et feuille de route préliminaire — v0.2

### La vision
R.AI.O.D. propose une initiative communautaire ouverte et sans but lucratif afin d’étudier la possibilité de construire une infrastructure d’IA distribuée avec des ressources informatiques existantes. Des ordinateurs inutilisés, stations de travail, petits serveurs et appareils hétérogènes pourraient contribuer volontairement tout en conservant le contrôle local des ressources et des données.

Il ne s’agit ni d’imiter un centre de données commercial ni de promettre une « IA mondiale », mais de tester par des expériences reproductibles une architecture fondée sur le calcul distribué, le partage des connaissances et, seulement si sa durabilité est démontrée, l’apprentissage coopératif. Hypothèses, prototypes et résultats vérifiés restent distincts. Sécurité, vie privée, énergie, gouvernance et utilité doivent être mesurées.

### Stratégie C — développement parallèle minimal
La v0.2 développe ensemble deux composants indissociables :

1. Un **worker minimal** n’exécutant que des tâches limitées, déclarées et reproductibles, avec consentement révocable, contrôle local et limites explicites de CPU, mémoire, stockage, réseau et durée.
2. Un **registre vérifiable des tâches** consignant identité, spécification, entrées, version logicielle, attribution, état, sorties, preuves de vérification et temps, sans données personnelles inutiles.

Sans registre, les résultats du worker seraient difficiles à auditer ; sans worker, le registre resterait théorique. Leur développement conjoint permet de tester tôt fiabilité, provenance et reproductibilité. Un coordinateur léger peut attribuer les tâches sans posséder les données locales ni devenir un point de confiance non documenté.

### Première expérience vérifiable
Le premier objectif n’est pas d’exécuter ou d’entraîner de grands modèles. Il faut montrer que quelques nœuds hétérogènes peuvent accomplir une tâche inoffensive et indépendante, s’arrêter et reprendre, produire des sorties identifiables et permettre une vérification indépendante. Spécification, empreintes des artefacts, versions et résultat de vérification doivent être enregistrés ; les journaux doivent être minimisés et exempts de secrets ou données personnelles.

## Feuille de route

### Phase 0 — Intérêt et recensement volontaires
- Publier le manifeste et recueillir des marques d’intérêt sans engagement.
- Recenser de manière anonyme ou pseudonyme matériel, compétences, connectivité, disponibilité et énergie.
- Définir métriques, modèle de menace, règles initiales de gouvernance et critères d’arrêt.

**Résultat attendu :** portrait réaliste des ressources et protocole expérimental révisable.

### Phase 1 — Worker minimal et registre vérifiable
- Spécifier protocole, format des tâches et états du registre.
- Construire worker et coordinateur expérimentaux avec isolation et limites.
- Gérer interruptions, duplication contrôlée, nœuds hors ligne et résultats invalides.
- Vérifier indépendamment les sorties et mesurer performances, réseau et énergie.

**Résultat attendu :** preuve reproductible qu’un petit groupe d’ordinateurs collabore de façon contrôlable.

### Phase 2 — Réseau distribué volontaire
- Admettre les nœuds distants de façon contrôlée avec communications authentifiées et chiffrées.
- Planifier selon capacités, disponibilité et préférences locales.
- Appliquer bac à sable, mises à jour vérifiables, révocation et réponse aux incidents.
- Étudier les nœuds non fiables, faux résultats et pannes.

**Résultat attendu :** réseau expérimental avec participants intermittents, sans sacrifier contrôle local ni vérifiabilité.

### Phase 3 — Mémoire et connaissance coopératives
- Garder la mémoire locale et ne partager les connaissances qu’explicitement et volontairement.
- Enregistrer provenance, consentement, versions, preuves et conditions de réutilisation.
- Valider et dédupliquer les contributions, permettre correction ou révocation si applicable.
- Évaluer l’intégration avec des modèles et outils d’IA ouverts.

**Résultat attendu :** base de connaissances coopérative sans centralisation automatique des données privées.

### Phase 4 — Recherche sur l’apprentissage distribué
- Évaluer l’apprentissage fédéré et les techniques compatibles avec le matériel disponible.
- Étudier agrégation, synchronisation, attaques, vie privée et protection des contributions.
- Comparer les bénéfices mesurés aux coûts énergétiques, informatiques et réseau.

**Résultat attendu :** preuves expérimentales des formes d’apprentissage coopératif utiles et durables.

La réussite d’une phase ne garantit pas la faisabilité de la suivante. Chaque phase peut se conclure par un résultat négatif documenté.

## Exigences indicatives du worker initial

| Ressource | Minimum expérimental | Recommandé |
|---|---|---|
| CPU | x86-64 ou ARM64, 2 cœurs | 4+ cœurs |
| RAM | 2 Go | 8 Go ou plus |
| Espace libre | 5 Go | 20 Go ou plus |
| Système | Linux 64 bits | Linux à jour |
| Réseau | connexion sortante | connexion stable |
| GPU | non requis | facultatif |
| Disponibilité | occasionnelle | quelques heures/jour |

Ces seuils visent des tâches initiales légères et indépendantes, pas de grands modèles de langage. Les tests pourront les modifier ; un matériel inférieur peut être signalé pour de futurs rôles de soutien.

## Principes fondamentaux
1. Participation libre, éclairée et révocable.
2. Code, protocoles et décisions documentés ouvertement ; licences explicites encore à choisir.
3. Propriété et contrôle locaux des ressources.
4. Minimisation des données et aucune collecte automatique de données personnelles.
5. Sécurité dès la conception, isolation, provenance et vérification indépendante.
6. Réemploi du matériel seulement si pertinent techniquement et énergétiquement.
7. Documentation publique, métriques lisibles et procédures reproductibles.
8. Aucune dépendance obligatoire à un fournisseur commercial unique d’IA.
9. Gouvernance transparente, contestable et résistante à la concentration du pouvoir.
10. Aucun résultat ou bénéfice revendiqué sans preuves proportionnées.

## Invitation
Nous accueillons les personnes intéressées par la recherche, le développement, la sécurité, la traduction, la gouvernance, l’expérimentation et l’évaluation critique. Aucun investissement, don de matériel ou installation n’est demandé à ce stade.

**Combien de ressources et de compétences pourrions-nous réunir volontairement afin de vérifier cette idée ?**

*R.AI.O.D. — De la puissance de calcul inutilisée à l’intelligence partagée.*

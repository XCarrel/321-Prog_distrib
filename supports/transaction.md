# Transactions

> **Fallacies :** 1 (fiabilité), 6 (plusieurs administrateurs).  
> **À retenir :** entre deux services indépendants on ne peut pas avoir d'atomicité « gratuite ». On obtient la cohérence **à terme** par des étapes **idempotentes** et des **compensations**. Le pire n'est pas l'échec, c'est le **résultat inconnu** (« a-t-il payé ou pas ? »).

Les transactions garantissent la **consistance** des données entre services. Elles sont **étroitement liées à [l'idempotence](idempotence.md)** : toutes deux visent à exécuter les opérations de façon fiable et cohérente malgré les défaillances.

## Qu'est-ce qu'une transaction ?

Une unité logique de travail composée d'une ou plusieurs opérations, selon les propriétés **ACID** :

1. **Atomicité** : tout réussit ou tout échoue, jamais de résultat partiel.
2. **Cohérence** : l'état du système reste valide avant et après.
3. **Isolation** : les modifications ne sont pas visibles par d'autres transactions avant validation (_commit_).
4. **Durabilité** : une fois validée, l'effet est permanent, même en cas de panne.

En architecture distribuée, plusieurs systèmes sont impliqués : c'est déjà difficile entre deux interlocuteurs (un client et un broker), et plus encore entre plusieurs microservices. On est dans un cas dit de **Transactions distribuées**.

Pour les traiter, il va falloir mettre en place des mécanismes qui garantissent la consistance des données.

Il y a deux options : le **Two-Phase Commit (2PC)** et les **Saga**

## Two-Phase Commit (2PC)

Le 2PC sert à obtenir une transaction distribuée **ACID** : plusieurs systèmes valident **tous** (_commit_) ou **aucun** (_abort_). Il fait intervenir deux rôles :

- un **coordinateur**, qui pilote la transaction et prend la décision ;
- des **participants**, qui gèrent chacun leurs propres données (une base de stock, une base de comptes…).

### Les deux phases

**Phase 1 : vote (_prepare_).** Le coordinateur demande à chaque participant s'il peut valider. Chaque participant **fait le travail sans le rendre définitif** :

- il vérifie ses règles (solde suffisant, place en stock…) ;
- il **verrouille** les données concernées ;
- il écrit `PREPARED` dans son **journal** (sur disque) ;
- il répond **OUI** (prêt) ou **NON**.

En répondant OUI, le participant **promet** de pouvoir valider quoi qu'il arrive, même après un crash. Il ne peut plus changer d'avis tout seul.

**Phase 2 : décision (_commit_ / _abort_).** Le coordinateur écrit sa décision dans **son** journal, puis l'envoie à tous :

- tous ont dit OUI → **COMMIT** ;
- au moins un NON, ou un participant qui ne répond pas avant le délai → **ABORT**.

Les participants appliquent la décision, libèrent leurs verrous et répondent **ACK**.

```
Coordinateur          Stock               Banque
     |--- PREPARE ------>|                   |
     |--- PREPARE -------------------------->|
     |<-- OUI -----------|                   |
     |<-- OUI -------------------------------|
  [journal: COMMIT]
     |--- COMMIT ------->|                   |
     |--- COMMIT --------------------------->|
     |<-- ACK -----------|                   |
     |<-- ACK -------------------------------|
```

Avec Alice : la Coopérative garde les croissants **en consigne**. Le stock prépare « +10 croissants », la banque prépare « −20 CHF Coop, +20 CHF Alice ». Si les deux disent OUI, les deux changements sont validés ensemble ; sinon on rend les croissants à Alice. Le cas « Alice payée mais stock pas à jour » ne peut pas se produire.

### Et si quelqu'un tombe en panne ?

| Panne                                            | Conséquence                                                                                                                                                       |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Un participant crashe **avant** d'avoir voté     | Le coordinateur ne reçoit pas de réponse : délai dépassé → ABORT                                                                                                  |
| Un participant crashe **après** avoir voté OUI   | La décision tient. Au redémarrage, il trouve `PREPARED` dans son journal (transaction **en doute**), remet ses verrous et **demande la décision** au coordinateur |
| Le coordinateur crashe **entre les deux phases** | Les participants qui ont voté OUI restent **bloqués** avec leurs verrous jusqu'à son retour                                                                       |

Ce dernier cas fait du 2PC un protocole **bloquant**.

### Comment le 2PC obtient l'ACID

| Propriété  | Mécanisme                                                                                    |
| ---------- | -------------------------------------------------------------------------------------------- |
| Atomicité  | Le vote unanime et la décision unique du coordinateur                                        |
| Cohérence  | Chaque participant vérifie ses règles en phase 1 et vote NON si elles ne sont pas respectées |
| Isolation  | Les verrous sont gardés jusqu'à la décision : personne ne voit d'état intermédiaire          |
| Durabilité | Les journaux (`PREPARED`, décision) survivent aux crashs                                     |

### Limites

- **Lent** : plusieurs allers-retours réseau, et des verrous gardés pendant tout ce temps.
- **Bloquant** : la panne du coordinateur paralyse les participants.
- **Exige la confiance** (fallacy 6) : chaque participant accepte de garder ses données verrouillées en attendant la décision d'un autre. Une banque n'acceptera jamais ça pour une coopérative qu'elle ne contrôle pas.

Le 2PC s'utilise donc surtout **à l'intérieur d'une même organisation** (plusieurs bases de données d'une même entreprise), rarement entre services indépendants.

<details>
<summary>Un participant a voté OUI, puis il reçoit une requête d'un autre client qui veut lire le compte d'Alice. Que se passe-t-il ?</summary>
La lecture attend : le compte est verrouillé tant que la décision n'est pas connue. C'est l'isolation, mais c'est aussi pour ça que le 2PC ralentit tout le système quand une transaction dure.
</details>

## Saga

Une saga remplace la grande transaction distribuée par une **suite de transactions locales**. Chaque service valide **sa** partie tout de suite, dans sa propre base. Si une étape échoue, on exécute des **compensations** qui annulent les étapes déjà faites.

| Étape | Action                                 | Compensation                                          |
| ----- | -------------------------------------- | ----------------------------------------------------- |
| 1     | Réserver 10 croissants dans le stock   | Libérer la réservation, rendre les croissants à Alice |
| 2     | Payer Alice 20 CHF                     | Rembourser : transférer 20 CHF d'Alice à la Coop      |
| 3     | Confirmer les croissants dans le stock | (dernière étape : rien à compenser)                   |

Si l'étape 2 échoue (« fonds insuffisants »), on exécute la compensation de l'étape 1. Les compensations s'exécutent **dans l'ordre inverse** des étapes.

Une compensation n'est **pas** un retour en arrière : c'est une **nouvelle opération métier** qui corrige l'effet de la précédente. Le premier virement a bien eu lieu, et il reste dans l'historique du compte.

### Deux façons d'organiser une saga

- **Orchestration** : un service central (l'orchestrateur, ici la Coopérative) appelle chaque étape et décide des compensations. Plus simple à suivre et à déboguer.
- **Chorégraphie** : pas de chef. Chaque service réagit aux événements des autres (par exemple sur un broker MQTT : `stock/reserve` → la banque paie → `banque/paye` → le stock confirme). Plus découplé, mais le déroulement est plus difficile à suivre.

### Rôle de l'idempotence

Le pire cas d'une saga n'est pas l'échec, c'est le **résultat inconnu** : la Coop envoie l'ordre de paiement, la banque l'exécute puis plante avant de répondre. La Coop ne sait pas si Alice a été payée.

La seule issue sûre est de **renvoyer le même ordre**, et ça ne marche que si l'étape est **[idempotente](idempotence.md)** :

- chaque saga a un **identifiant** (`t1`), repris dans chaque message (`transfer(id=t1)`) ;
- la banque mémorise les identifiants déjà traités et ne paie pas deux fois ;
- l'orchestrateur garde l'**état** de la saga (`en cours`, `payée`, `annulée`) dans son journal, pour reprendre là où il en était après un crash.

Les compensations aussi doivent être idempotentes : elles peuvent être renvoyées, elles aussi.

### Ce qu'on perd par rapport à l'ACID

| Propriété  | Dans une saga                                                                                                  |
| ---------- | -------------------------------------------------------------------------------------------------------------- |
| Atomicité  | Seulement **à terme** : grâce aux compensations, tout finit par être fait ou défait                            |
| Cohérence  | **À terme** (_eventual consistency_)                                                                           |
| Isolation  | **Aucune** : entre deux étapes, les autres voient l'état intermédiaire (stock réservé, Alice pas encore payée) |
| Durabilité | Oui, chaque transaction locale est durable                                                                     |

En échange, la saga ne bloque personne et chaque service reste maître de ses données. C'est la solution habituelle **entre services indépendants** (fallacy 6).

### 2PC ou saga ?

|                                                   | 2PC                     | Saga                                        |
| ------------------------------------------------- | ----------------------- | ------------------------------------------- |
| Garantie                                          | ACID                    | Cohérence à terme                           |
| États intermédiaires visibles                     | non                     | oui                                         |
| Verrous longs                                     | oui                     | non                                         |
| Panne du coordinateur                             | bloque les participants | l'orchestrateur reprend grâce à son journal |
| Services indépendants (plusieurs administrateurs) | difficile               | adapté                                      |
| Effort de conception                              | protocole standard      | il faut écrire chaque compensation          |

<details>
<summary>Pourquoi ne peut-on pas toujours écrire une compensation ?</summary>
Certaines actions ne se défont pas : un e-mail envoyé, des croissants mangés, un colis livré. Pour ces étapes, on les place <b>en dernier</b> dans la saga, une fois que toutes les étapes qui peuvent échouer ont réussi.
</details>

## Pour s'exercer

- Drill : [D06b](../activites/drills/D06b-transaction.md)

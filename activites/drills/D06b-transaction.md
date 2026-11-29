# D06 — Transaction : Fair Trade quand la banque plante

|            |                                                                                                                 |
| ---------- | --------------------------------------------------------------------------------------------------------------- |
| Thématique | [Transactions](../../thematiques/06-transactions.md)                                                            |
| Fallacy    | 1 (fiabilité), 6 (plusieurs administrateurs)                                                                    |
| Durée      | 25 min                                                                                                          |
| Matériel   | feuilles de papier A6 (ou post-it), stylos                                                                      |
| Théorie    | [Transaction](../../supports/transaction.md) : _Transactions compensatoires (Sagas)_ et _Rôle de l'Idempotence_ |

## But

Vivre une transaction distribuée sous forme de 2PC et de Saga

## Situation

Autour de la table, nous avons :

- un artisan
- l'administration de la coopérative
- le stock de la coopérative
- la banque (qui dispose des comptes de l'artisan et de la coopérative)

Tous peuvent communiquer entre au moyen de billets écrits. Les communications orales sont interdites (à moins qu'elles ne soient consignées par écrit).

Lorsqu'un billet transite entre deux acteurs, la réception du message est concrétisée par un check.

## Scénario de base, où tout va bien

- l'artisan prépare 10 croissants
- il les donne à la coopérative
- la coopérative donne à la banque un ordre de transfert de 20 Fr. de son compte à celui de l'artisan
- la banque effectue le transfert
- la banque donne une confirmation du transfert à la coopérative
- la coopérative donne à l'artisan une copie de la confirmation

### Debrief

Quels sont les évènements qui pourraient venir ternir l'exécution de ce scénario idyllique ?

<details><summary>Quelques réponses</summary>

- le destinataire d'un message ne check pas
- un des messages échangés au cours du scénario n'arrive pas à son destinataire
- un message est répété et le destinataire le ré-exécute
- un des messages échangés au cours du scénario est modifié - malicieusement ou pas - avant d'arriver à son destinataire
</details>

## Scénario Saga

Chaque acteur va préparer des actions compensatoires à chaque étape.

- la coopérative prépare le retour des croissants à l'artisan
- le stock prévoit de rendre les croissants à l'administration
- l'administration prévoit un ordre d'annulation

## Scénario 2PC

La coopérative fait office de coordinateur de la transaction. Les participants de la transaction sont le stock et la banque.

Recommencer le scénario mais cette fois en faisant voter le stock et la banque avant de committer la transaction

# TP3 — Estimation, risques et affectations

Remplacez chaque TODO par votre réponse. Gardez les titres et les en-têtes de tableau tels quels : la correction s'appuie dessus.

## TP3.1 Estimer

E = (O + 4M + P) ÷ 6, en jours-personne. Quand P dépasse le double de O, écrivez une hypothèse en une phrase. Sinon, écrivez « — ».

*Exemple résolu (site de mangues de la démonstration) : pour « Panier, commande et stocks », O vaut 7, M vaut 9 et P vaut 17, donc E vaut 10. P dépasse le double de O, d'où l'hypothèse : le calcul des frais de livraison selon le poids est encore flou.*

| id | tache | O | M | P | E | hypothese |
|---|---|---|---|---|---|---|
| T1 | Cahier des charges | 4 | 5 | 6 | 5 | _ |
| T2 | Maquettes des écrans | 3 | 4 | 5 | 8 | _ |
| T3 | Modèle des données | 2 | 3 | 4 | 6 | _ |
| T4 | Écran de commande | 6 | 8 | 10 | 10 | _ |
| T5 | Intégration du paiement | X | X | X | X | X |
| T6 | Envoi des commandes à l'entrepôt | 3 | 4 | 5 | 4 | _ |
| T7 | Mails de confirmation et historique | 2 | 3 | 10 | 4 | Mail de confirmation non envoyé |
| T8 | Recette | 4 | 5 | 12 | 8 | Retard d'Odile sur la recette |
| T9 | Installation en production | 1 | 2 | 3 | 2 | Problème lors de la mise en production |
| T10 | Formation de l'équipe de l'entrepôt | 1 | 2 | 3 | 4 | incompréhension de l'équipe, 2eme formation requise |
| PROV | provision |  |  |  | TODO(TP3.2-c) |  |


## TP3.2 Risques et provision

| id | risque | probabilite | impact | criticite | parade | responsable |
|---|---|---|---|---|---|---|
| R1 | TODO(TP3.2-a) |  |  | TODO(TP3.2-b) |  |  |
| R2 | TODO(TP3.2-a) |  |  | TODO(TP3.2-b) |  |  |
| R3 | TODO(TP3.2-a) |  |  | TODO(TP3.2-b) |  |  |

La provision est la ligne PROV du tableau « Estimation » : un tiers de la somme des P − E, arrondi au jour. On ne gonfle aucune tâche.

Probabilité et impact : 1 faible, 2 moyen, 3 fort.


## TP3.3 Affectations

Dans planning.gan, donnez à chaque tâche une personne du cas et sa part du temps (entre 0 et 100 %). Saisissez aussi la durée de chaque tâche (E ÷ affectation, en jours ouvrés), et ajoutez la tâche « PROV Provision » dans le lot Mise en service.


## Bonus

TODO(TP3.B1)

TP3.B2 (planning.gan) : TODO(TP3.B2)

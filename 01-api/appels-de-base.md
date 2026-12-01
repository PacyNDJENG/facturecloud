# Appels de base - API FactureCloud (S2)

| N°| Requête |Réponse attendue| Réponse obtenue et Verdict |
| 1 |`GET http://localhost:8080/sante`| Code :200 | un JSON qui indique que le service est opérationnel (`{"statut":"ok"}`). | vu lors de la démo de S1. |
| 2 |`GET http://localhost:8080/factures/FC-2026-000001` |Code :200| un JSON contenant les informations d'une facture existante (nom du client et montant total TTC, ex. `Atelier Mbarga` et `119250`).| observation lors des tests de la démo de S1.|
| 3 |`GET http://localhost:8080/factures/XXX`|Code :404| un message d'erreur JSON signalant que la facture n'existe pas (`FACTURE_INCONNUE`), sans faire planter le service.tire d'une hypothèse de bon sens / règle HTTP pour une ressource introuvable et test de S1.|

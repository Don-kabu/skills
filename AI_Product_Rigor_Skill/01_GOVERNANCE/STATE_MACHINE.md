# Machine d'état d'une fonctionnalité

## États

- `DRAFT` : spécification en cours.
- `READY_FOR_REVIEW` : spécification complète.
- `APPROVED` : autorisée pour implémentation.
- `IN_PROGRESS` : implémentation en cours.
- `IMPLEMENTED` : code produit.
- `TESTING` : vérification en cours.
- `VALIDATED` : critères satisfaits.
- `BLOCKED` : dépendance ou problème bloquant.
- `REJECTED` : ne correspond pas aux attentes.
- `DEPRECATED` : fonctionnalité remplacée ou abandonnée.

## Transitions autorisées

DRAFT → READY_FOR_REVIEW  
READY_FOR_REVIEW → APPROVED  
APPROVED → IN_PROGRESS  
IN_PROGRESS → IMPLEMENTED  
IMPLEMENTED → TESTING  
TESTING → VALIDATED  

Tout retour vers un état antérieur doit documenter la raison.

## Verrou principal

Une fonctionnalité ne peut pas passer à `IN_PROGRESS` si :

- ses dépendances obligatoires ne sont pas validées ;
- ses critères d'acceptation sont absents ;
- son périmètre est insuffisamment défini.

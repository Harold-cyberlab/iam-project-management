# Organisation Jira — Projet IAM

## Méthodologie
Projet géré en **Scrum** sur Jira : le travail est découpé en **Epics**, déclinées en **User Stories** et **Tâches**, planifiées dans des **sprints de 2 semaines**.

## Epics
| Clé | Epic | Objectif |
|-----|------|----------|
| IAM-E1 | Cadrage & architecture | Définir l'architecture IAM et valider le cadrage |
| IAM-E2 | Socle Entra ID & annuaire | Mettre en place le socle d'identités |
| IAM-E3 | Intégration SSO | Intégrer les applications en authentification unique |
| IAM-E4 | MFA & accès conditionnel | Déployer le MFA et les politiques d'accès |
| IAM-E5 | Conduite du changement | Communiquer, former, accompagner l'adoption |
| IAM-E6 | Recette & mise en production | Valider et déployer en production |
| IAM-E7 | Transition vers le Run (ITIL) | Transférer l'exploitation aux équipes support |

## Workflow des tickets
```
À faire  →  En cours  →  En revue  →  En test (recette)  →  Terminé
```

## Rituels Scrum
- **Sprint planning** (début de sprint) : sélection des stories.
- **Daily** (15 min/jour) : avancement et blocages.
- **Sprint review** (fin de sprint) : démonstration aux parties prenantes.
- **Rétrospective** : amélioration continue de l'équipe.

## Indicateurs Jira suivis
- **Burndown chart** par sprint (avancement).
- **Vélocité** de l'équipe (story points par sprint).
- Nombre de tickets ouverts / en retard.

> Le fichier `backlog-jira-import.csv` est **directement importable dans Jira** (Paramètres → Système → Importer des données externes → CSV).

# Note de cadrage — Projet IAM

## Enjeux
- **Sécurité** : réduire la surface d'attaque liée aux mots de passe faibles et réutilisés.
- **Conformité** : répondre aux exigences RGPD et à la politique de sécurité du groupe.
- **Productivité** : simplifier l'accès (un seul identifiant) et réduire la charge du support.

## Approche
Projet mené en **deux temps** :
1. **Build (Agile/Scrum, Jira)** : architecture, socle Entra ID, intégrations SSO, MFA, accès conditionnel.
2. **Run (ITIL)** : exploitation, supervision, gestion des demandes et incidents.

## Organisation de l'équipe
| Rôle | Responsabilité |
|------|----------------|
| Chef de projet | Pilotage, planning, risques, budget, reporting |
| Architecte sécurité | Conception de l'architecture IAM, politiques d'accès |
| Ingénieurs IAM (x2) | Configuration Entra ID, intégrations SSO, MFA |
| Référent conduite du changement | Communication, formation, adoption |
| Référents métier | Tests et recette des applications |

## Facteurs clés de succès
- Implication des référents métier dès le cadrage.
- Communication régulière et formation des utilisateurs.
- Déploiement progressif par vagues (pilote puis généralisation).

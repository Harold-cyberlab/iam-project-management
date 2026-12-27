# Projet IAM — Déploiement SSO & MFA (Gestion de projet)

> **Cas pratique de gestion de projet IT** réalisé dans le cadre de ma montée en compétences en pilotage de projet. Le contexte (entreprise, chiffres) est fictif mais réaliste, et suit les méthodes utilisées en grand groupe.

## Contexte
**Groupe Noventis** (entreprise fictive, secteur services, ~3 000 collaborateurs, 40 applications métier) souhaite renforcer la sécurité des accès et simplifier l'authentification. Le projet vise à déployer une solution **IAM (Identity & Access Management)** centralisée reposant sur **Microsoft Entra ID**, avec :
- **SSO** (authentification unique, SAML 2.0 / OIDC) sur les applications métier,
- **MFA** (authentification multifacteur),
- **Accès conditionnel** (politiques basées sur le risque, l'appareil, la localisation).

## Mon rôle
**Chef de projet IT.** Pilotage de bout en bout : cadrage, planification, coordination des équipes (ingénieurs IAM, architecte sécurité, référent conduite du changement), suivi des risques et du budget, reporting à la DSI, et transition vers le Run.

## Objectifs
- Sécuriser l'accès à 40 applications via SSO + MFA.
- Réduire les incidents liés aux mots de passe.
- Améliorer l'expérience utilisateur (un seul identifiant).
- Respecter les exigences de conformité (RGPD, politique de sécurité interne).

## Méthodes & outils
- **Agile / Scrum** (sprints de 2 semaines) pour la phase de build — suivi dans **Jira**.
- **ITIL 4** pour la transition et l'exploitation (Run).
- Outils : **Jira** (backlog, sprints, suivi), diagramme de Gantt (planning macro), Confluence (documentation), Microsoft Entra ID (solution IAM).

## Contenu du dépôt
| Fichier | Description |
|---------|-------------|
| `01-charte-projet.md` | Charte de projet (objectifs, périmètre, jalons) |
| `01-note-de-cadrage.md` | Note de cadrage (enjeux, approche, organisation) |
| `02-planning-gantt.md` | Planning macro (Gantt) et jalons |
| `02-matrice-RACI.md` | Matrice des responsabilités (RACI) |
| `03-registre-des-risques.csv` | Registre des risques (probabilité, impact, mitigation) |
| `04-budget.md` | Budget prévisionnel et suivi |
| `05-jira-organisation.md` | Organisation Jira (epics, workflow, rituels Scrum) |
| `05-jira-backlog-import.csv` | Backlog **importable dans Jira** (epics, user stories, sprints) |
| `05-jira-sprint-planning.md` | Planification des 8 sprints |
| `06-bilan-REX.md` | Bilan de projet et retour d'expérience |
| `06-kpi.md` | Tableau de bord des indicateurs (KPI) |

## Import du backlog dans Jira
Dans Jira : **Paramètres → Système → Importer des données externes → CSV**, puis charger `05-jira-backlog-import.csv`. Les tickets (epics, user stories, story points, sprints) sont créés automatiquement.

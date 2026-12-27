# Charte de projet — Déploiement IAM (SSO & MFA)

| Élément | Description |
|---------|-------------|
| **Nom du projet** | Déploiement d'une solution IAM — SSO & MFA |
| **Sponsor** | Directeur des Systèmes d'Information (DSI) |
| **Chef de projet** | Harold WOUAGAM |
| **Date de début** | Janvier 2027 |
| **Durée** | 6 mois |
| **Budget estimé** | 250 000 € |

## 1. Contexte et justification
Le Groupe Noventis gère aujourd'hui les accès de manière décentralisée : chaque application possède ses propres identifiants, ce qui multiplie les mots de passe, augmente le risque de compromission et génère un volume important de tickets de réinitialisation. Le projet vise à centraliser la gestion des identités et des accès pour améliorer la sécurité et l'expérience utilisateur.

## 2. Objectifs (SMART)
- Intégrer **40 applications** en SSO d'ici la fin du projet.
- Atteindre un **taux d'adoption du MFA > 95 %** sur le périmètre cible.
- Réduire de **40 %** les tickets liés aux mots de passe en 3 mois après la mise en production.
- Déployer des **politiques d'accès conditionnel** sur 100 % des applications critiques.

## 3. Périmètre
**Inclus :** annuaire Entra ID, SSO (SAML/OIDC), MFA, accès conditionnel, conduite du changement, formation.
**Exclus :** refonte des applications métier, gestion des accès physiques, PAM (comptes à privilèges — phase 2).

## 4. Parties prenantes
DSI (sponsor), RSSI, équipes IT, référents métier, utilisateurs finaux, prestataire intégrateur.

## 5. Jalons principaux
1. Cadrage & architecture validés
2. Socle Entra ID opérationnel
3. SSO déployé (lot pilote)
4. MFA & accès conditionnel généralisés
5. Mise en production & transition Run

## 6. Contraintes
Budget plafonné, aucune interruption de service en production, respect RGPD, échéance de 6 mois.

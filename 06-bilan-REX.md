# Bilan de projet & Retour d'expérience (REX)

## Résultats obtenus (fin de projet)
- **40 applications** intégrées en SSO.
- **Taux d'adoption du MFA > 95 %** sur le périmètre cible.
- **Réduction de ~40 %** des tickets liés aux mots de passe en 3 mois.
- **Accès conditionnel** actif sur 100 % des applications critiques.
- Projet livré **dans les délais** (6 mois) et **dans le budget** (~250 k€).

## Ce qui a bien fonctionné
- Déploiement **progressif par vagues** (pilote puis généralisation) : limitation des risques.
- Implication des **référents métier** dès le cadrage.
- Communication et formation en amont du MFA : bonne adoption.

## Points d'amélioration
- Qualité initiale de l'annuaire sous-estimée → prévoir plus de temps de nettoyage.
- Certaines applications anciennes ont nécessité un proxy d'authentification non prévu.

## Recommandations pour la suite
- **Phase 2** : gestion des comptes à privilèges (PAM).
- Étudier les solutions **sans mot de passe** (passwordless, FIDO2).
- Mettre en place une revue périodique des accès (recertification).

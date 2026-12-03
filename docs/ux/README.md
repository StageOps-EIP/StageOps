# Tests externes des parcours Web

Ce dossier complète le [protocole du round 1](https://github.com/StageOps-EIP/StageOps-web-app/blob/docs/41-protocole-test-ux/docs/ux/protocole-round1.md) préparé dans [la PR Web #10](https://github.com/StageOps-EIP/StageOps-web-app/pull/10). Ce protocole est la **seule référence pour les consignes, tâches, durées et critères de réussite** du round 1 de [l'issue #41](https://github.com/StageOps-EIP/StageOps/issues/41). La [fiche de test Web](https://github.com/StageOps-EIP/StageOps-web-app/blob/docs/41-protocole-test-ux/docs/ux/fiche-test-template.md) recueille les observations de chaque session.

Ce dossier traite uniquement le recrutement, le consentement et la publication des résultats. Il ne décrit pas un second scénario de test. L'existence de ces documents ne signifie pas qu'un test a eu lieu.

## Avant la première session

1. Faire relire et intégrer le protocole Web. Figer **un commit exact** de l'application à tester dans le protocole et la fiche ; `main` seul ne suffit pas. Pour la V1 Rideau, le candidat actuel est `97ad1c3`. Si les PR Web #8 et #9 sont intégrées avant les tests, actualiser la version et les consignes avant de commencer.
2. Corriger la règle de classement de l'aide dans le protocole Web : le même indice ne peut pas produire à la fois « non réussi » et « réussite partielle ». Garder le résultat brut par étape et noter toute aide séparément.
3. Vérifier l'accès à la version et aux données fictives, puis remettre le scénario à zéro entre deux sessions. Ne demander aucun mot de passe personnel.
4. Inviter des personnes extérieures à l'équipe, proches des métiers du spectacle. Une invitation n'est ni une réponse ni un test effectué.

## Consentement et suivi privé

- Demander l'accord pour des notes anonymisées **avant** les tâches. La personne peut arrêter à tout moment. Si elle refuse les notes, ne pas les prendre.
- L'enregistrement de l'écran ou de la voix est **facultatif** et demande un accord distinct. Une citation exacte, même anonymisée, demande aussi un accord distinct sur son usage. Un refus n'empêche pas un test sans enregistrement.
- Conserver noms, coordonnées, messages, réponses, accords et fiches individuelles dans le suivi privé. Le [modèle de suivi](suivi-participants-modele.md) sert à séparer les états et les consentements ; ses copies remplies ne vont pas dans ce dépôt public.
- Publier dans le wiki public uniquement des nombres vérifiés, des enseignements anonymisés et les liens publics vers les issues. Compter séparément invitations, réponses, entretiens planifiés et tests terminés.

Après chaque session, relever la version testée, les tâches effectivement tentées et les résultats dans la fiche Web. Créer une issue ciblée pour une difficulté observée, avec son impact et la version concernée. Ne clôturer l'issue #41 qu'après de vrais tests documentés.

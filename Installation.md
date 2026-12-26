# Installer Sentinel et le garder à jour

**Windows 10 et 11 x64 (Intel ou AMD).** Aucun serveur Node, PowerShell ou moniteur de capteurs supplémentaire n’est requis pour utiliser l’application Rust.

## Première installation

**Édition GitHub 6.1.0** · [Setup Windows x64](https://github.com/mathmart-AI/Sentinel/releases/download/v6.1.0/Sentinel-Setup-6.1.0-x64.exe) · [ZIP avec le même Setup](https://github.com/mathmart-AI/Sentinel/releases/download/v6.1.0/Sentinel-6.1.0-Windows-x64.zip) · [Guide de test sur PC](https://github.com/mathmart-AI/Sentinel/wiki/Verifier-la-6-1). La distribution du diagnostic Microsoft Store est séparée.

1. Depuis la [dernière version stable](https://github.com/mathmart-AI/Sentinel/releases/latest), ouvrir **Assets** et choisir **Sentinel-Setup-X.Y.Z-x64.exe**. Le ZIP Windows contient ce même installateur : extraire d’abord le ZIP. Les liens *Source code* ne contiennent pas le Setup.
2. Comparer le résultat de `Get-FileHash .\Sentinel-Setup-X.Y.Z-x64.exe -Algorithm SHA256` avec **SHA256SUMS.txt** en remplaçant X.Y.Z par la version téléchargée. En cas de différence arrêter. La provenance GitHub est distincte d’une signature de l’éditeur Windows : Windows peut indiquer « Éditeur inconnu ». Ne pas désactiver les protections.
3. Fermer Sentinel si nécessaire, installer puis cocher l’ouverture de Sentinel à la fin de l’assistant. Le Setup seul ne lance aucun nettoyage.
4. Lancer **Vue d’ensemble → Lancer le bilan**. Une autorisation Windows permet de réutiliser les droits pendant la session. Si elle est refusée, les fonctions disponibles en lecture restent accessibles.

## Apparence

Depuis la [6.0.1](https://github.com/mathmart-AI/Sentinel/releases/tag/v6.0.1), en bas du menu à gauche, ouvrez **Thème**. Choisissez **Clair**, **Sombre** ou **Système** pour suivre la préférence des applications Windows. Le choix reste local et ne change ni les paramètres de Windows ni les profils de maintenance.

Sur [mathmart.ch](https://mathmart.ch/sentinel/), le sélecteur **Thème** se trouve en haut de page. Son choix est indépendant de l’application et conservé dans ce navigateur si le stockage local est autorisé.

Le Setup et le ZIP sont l’édition complète. Le paquet Microsoft Store de diagnostic, préparé séparément, ne fait pas partie de cette distribution.

## Trois mécanismes différents

| Que mettre à jour ? | Quand ? | Action |
| --- | --- | --- |
| Sentinel | Au démarrage, ou sur demande via **Mises à jour → Vérifier la version de Sentinel** | Accepter la proposition ou choisir **Plus tard**. Le Setup vérifié relance Sentinel à la fin d’une mise à niveau intégrée réussie. |
| Catalogue des logiciels et pilotes | À l’ouverture et toutes les six heures depuis la 5.7 | Rafraîchissement des fiches signées, sans installation de logiciel ni de pilote. |
| Windows, applications et pilotes du PC | Sur demande dans **Mises à jour** | **Actualiser**, puis **Tout mettre à jour** ou **Installer la sélection**. Vérifier la liste et les accords. |

Ouvrez Sentinel normalement depuis son raccourci, sans « Exécuter en tant qu’administrateur ». L’assistant de maintenance peut demander des droits pour la session. Le Setup peut nécessiter une autorisation Windows distincte.

Depuis la 5.7, il n’est pas nécessaire d’installer chaque version intermédiaire : vérifiez la version de Sentinel puis acceptez la dernière stable. Les préversions ne sont pas proposées automatiquement. Si vous préférez installer manuellement, utilisez le Setup et vérifiez ses [empreintes et sa provenance](https://github.com/mathmart-AI/Sentinel/blob/main/docs/publication.md).

Une nouvelle version stable n’est pas une notification instantanée vers un PC déjà ouvert. Une application à jour peut encore avoir un catalogue temporairement inaccessible, et inversement.

**Depuis les versions 5.4 et 5.5 :** après le renommage du dépôt, effectuer une mise à niveau manuelle unique par le Setup. Depuis la 5.6, Sentinel consulte le dépôt par son identifiant GitHub.

[Comprendre le catalogue et ses limites](https://github.com/mathmart-AI/Sentinel/blob/main/docs/catalogue.md) · [Dépannage](https://github.com/mathmart-AI/Sentinel/wiki/Diagnostic)

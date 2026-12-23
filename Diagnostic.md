# Comprendre un résultat et signaler un problème

**Avant un changement** : lancer un bilan ou **Diagnostics → Diagnostic complet**. Ces relevés n’appliquent aucune correction. **Tout corriger** et **Tout mettre à jour** sont deux opérations différentes ; lire les effets indiqués avant de confirmer.

## Où trouver les journaux ?

1. Ouvrir **Historique → Ouvrir le dossier**. On peut aussi utiliser **Win + R** et saisir `%LOCALAPPDATA%\SentinelMaintenance`.
2. Repérer le fichier `operation-*.log` de la bonne heure et, si nécessaire, le `bilan-*.json` associé. Sentinel conserve jusqu’à 30 traces et 30 bilans. Une trace sans fin ne prouve pas une réussite.
3. Pour un [ticket public](https://github.com/mathmart-AI/Sentinel/issues/new/choose), indiquer uniquement version, édition de Windows, page, action, résultat attendu et message expurgé. **Ne pas joindre l’archive complète**, les noms de comptes, chemins personnels, identifiants matériels, jetons ou captures non relues.

Depuis la 5.8, **Historique → Détails → Préparer un ZIP** crée un résumé à relire avant enregistrement. L’archive reste locale. En 6.0, les lots de réparation et de retrait de logiciels ont aussi un bilan ; le ZIP de diagnostic ne reprend pas les noms des produits concernés.

## Questions courantes

- **Pourquoi certaines applications restent-elles visibles ?** Une installation peut être interactive, reportée, demander un redémarrage ou ne pas avoir été confirmée par un nouvel inventaire. Chercher son motif avant de relancer un lot. Le catalogue ne garantit pas la couverture de chaque logiciel ou révision matérielle.
- **L’analyse Defender prend du temps.** Laisser Windows gérer le travail. Réduire Sentinel ou consulter une autre page : une seule opération de maintenance à la fois. Utiliser **Voir le suivi** pour revenir à l’analyse.
- **Puis-je annuler un profil ?** **Profils → Restaurer**, avec le même compte. Pour une entrée de lancement compatible, **Démarrage → Gérables → Restaurer**. Restaurer les réglages souhaités avant une désinstallation. Le nettoyage des caches est définitif.
- **Comment signaler un problème de sécurité ?** Utiliser le [formulaire privé](https://github.com/mathmart-AI/Sentinel/security/advisories/new), pas une issue publique. Ne transmettre aucun secret.

[Diagnostics en détail](https://github.com/mathmart-AI/Sentinel/blob/main/docs/diagnostics.md) · [Guide des pilotes](https://github.com/mathmart-AI/Sentinel/blob/main/docs/pilotes.md) · [Guide d’installation](https://github.com/mathmart-AI/Sentinel/wiki/Installation)

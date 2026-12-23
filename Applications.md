# Applications · 6.0

Pour voir les logiciels installés, ouvrez **Applications**. Pour actualiser les versions, utilisez **Mises à jour**. L’inventaire regroupe les fiches Windows de bureau, les paquets MSIX du compte et les références WinGet. Les filtres se recoupent : une fiche WinGet peut aussi être une installation de bureau. Un **(?)** indique une version ou un rapprochement incertain.

- **Détails** affiche l’éditeur, la portée, la version et l’emplacement quand ils sont connus. **Mesurer le dossier** utilise le moteur Stockage pour les dossiers locaux compatibles. La taille mesurée n’est pas un gain garanti.
- **Ajouter un portable** lit un fichier .exe local sans l’exécuter. Son retrait de la liste de session ne supprime pas le fichier.
- **Modifiables** limite la vue aux produits Windows Installer reconnus. Cochez au plus 20 produits, utilisez **Ma sélection**, puis **Réparer…** ou **Désinstaller…**. Le récapitulatif reprend tous les produits cochés même ceux masqués par le filtre.
- Fermez les logiciels concernés et sauvegardez vos données. Une désinstallation peut retirer des paramètres et s’applique à tous les comptes. Changez de page ou annulez pour abandonner avant confirmation. Après démarrage, l’arrêt se fait entre deux produits.
- Le bilan est consultable dans **Historique**. Les dossiers potentiellement restants sont affichés séparément dans **Applications**, jamais effacés automatiquement par Sentinel.

Les installations non vérifiables restent en lecture seule. [Guide détaillé et limites](https://github.com/mathmart-AI/Sentinel/blob/v6.0.0/docs/applications.md) · [Version 6.0](https://github.com/mathmart-AI/Sentinel/releases/tag/v6.0.0).

## Repères visuels

Exemple avec deux applications fictives. **Ma sélection** permet de vérifier tous les éléments cochés, y compris ceux d’une autre page.

![Inventaire et sélection de produits dans Sentinel 6.0](https://raw.githubusercontent.com/wiki/mathmart-AI/Sentinel/images/applications-6.0.png)

**Désinstaller…** ouvre cet aperçu. Pour tester l’interface sans toucher aux logiciels, choisissez **Annuler**.

![Avertissement, liste des produits, annulation et confirmation](https://raw.githubusercontent.com/wiki/mathmart-AI/Sentinel/images/confirmation-6.0.png)

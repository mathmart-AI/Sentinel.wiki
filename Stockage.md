# Stockage et entretien

## Voir ce qui prend de la place · 5.8

1. Dans **Stockage**, choisissez un disque ou un dossier local puis **Analyser**. Vous pouvez faire une pause, arrêter, réduire ou changer de page. Vérifiez le compteur des éléments exclus avant de conclure.
2. Repérez les dossiers volumineux sur la carte, filtrez le **Top 100** ou comparez deux analyses du même emplacement dans **Évolution**. **Doublons** vérifie le contenu sans retirer de fichier.
3. Pour un fichier personnel compatible, vérifiez une dernière fois son chemin. **Déplacer** reste sur le même volume sans écrasement. **Corbeille** ne supprime pas définitivement si le recyclage est indisponible. Les suppressions dans l’Explorateur et le vidage de la Corbeille relèvent de Windows.

Exemple de carte dans Sentinel 6.0, avec des volumes et des fichiers de démonstration. La surface de chaque rectangle représente la taille logique de son contenu. Les petits éléments sont regroupés sous **Autres**.

![Carte des dossiers, tailles logiques et allouées](https://raw.githubusercontent.com/wiki/mathmart-AI/Sentinel/images/stockage-6.0.png)

[Guide et exclusions](https://github.com/mathmart-AI/Sentinel/blob/v5.8.0/docs/stockage.md)

## Bibliothèques de jeux et estimation des caches · 6.1

Utilisez **Stockage → Parcourir… → Analyser → Jeux** sur une bibliothèque locale. L’onglet regroupe les dossiers et les indices de lanceur. Il ne lance ni ne déplace un jeu. Pour comparer l’espace restant sur un autre disque, cliquez sur **Actualiser** avant de lire l’estimation. [Voir le parcours illustré](https://github.com/mathmart-AI/Sentinel/wiki/Verifier-la-6-1).

Dans **Entretien**, choisissez **Estimer l’espace**. Les trois seuils de 7, 30 et 90 jours sont des alternatives : ne les additionnez pas. Changer de seuil réinitialise la sélection. Pour vérifier les résultats sans modifier le PC, arrêtez-vous à l’estimation.

## Nettoyer des caches · depuis la 5.9

Dans **Entretien**, cliquez sur **Estimer l’espace**. Les catégories Temp, Chrome, Edge, Firefox, Brave et Vivaldi sont décochées. Choisissez les catégories, fermez les navigateurs concernés et relisez le récapitulatif. Contrairement à Stockage, il s’agit ici d’une **suppression définitive** de fichiers admissibles d’au moins sept jours.

Un navigateur encore actif, un fichier remplacé, verrouillé ou lié peuvent empêcher le nettoyage. Les écarts d’espace libre du volume incluent les autres programmes. Relancez une estimation pour vérifier ce qui reste.

[Guide du nettoyage ciblé](https://github.com/mathmart-AI/Sentinel/blob/v6.1.0/docs/nettoyage.md)

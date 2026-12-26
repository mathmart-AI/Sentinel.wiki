# Tester Sentinel 6.1.0 sur PC

[Setup Windows x64](https://github.com/mathmart-AI/Sentinel/releases/download/v6.1.0/Sentinel-Setup-6.1.0-x64.exe) · [ZIP avec le même Setup](https://github.com/mathmart-AI/Sentinel/releases/download/v6.1.0/Sentinel-6.1.0-Windows-x64.zip) · [Empreintes SHA-256](https://github.com/mathmart-AI/Sentinel/releases/download/v6.1.0/SHA256SUMS.txt)

Ce parcours concerne l’édition GitHub complète sur Windows 10 et 11 x64. Il n’installe pas le diagnostic Microsoft Store. Une fois Sentinel installé, tous les essais ci-dessous fonctionnent sans lancer de mise à jour des pilotes, de nettoyage ou de réparation. Les illustrations proviennent de l’interface 6.1.0 avec des données fictives.

## 1. Vérifier la mise à niveau

- Depuis la **6.0.1 GitHub**, acceptez l’offre à l’ouverture ou allez dans **Mises à jour → Vérifier la version de Sentinel**. N’utilisez pas « Tout mettre à jour » pour ce test : ce bouton concerne le PC.
- Pour une installation manuelle, le **Setup seul** suffit. Le ZIP n’est pas une édition portable. L’éditeur Windows peut apparaître comme inconnu : la provenance GitHub ne remplace pas Authenticode. [Vérifier et installer](https://github.com/mathmart-AI/Sentinel/wiki/Installation).
- Après la relance, vérifiez **v6.1.0** en bas à gauche, le thème et l’historique précédent. Une nouvelle vérification ne doit pas proposer la même version.

## 2. Observer la charge et comparer deux passages

Ouvrez **Moniteur**, sélectionnez **1 min**, puis survolez les courbes. Vérifiez que l’heure et les pics avancent. Essayez **Pause**, puis **Reprendre**. Comparez les valeurs au Gestionnaire des tâches sur le même intervalle. Des écarts sont possibles selon les compteurs ; une mesure indisponible n’est pas un zéro. HWiNFO n’est pas requis.

![Vue du moniteur en thème sombre, courbes CPU, RAM, GPU et disque](https://raw.githubusercontent.com/wiki/mathmart-AI/Sentinel/images/live-1150-dark-tiny-skia.png)

Cliquez sur **Comparer → Lancer A · 1 min**. Réduisez Sentinel, effectuez un parcours dans un jeu puis revenez dans le moniteur. Relancez le même parcours avec **Lancer B**. La mesure chronométrée continue fenêtre réduite. Les résultats décrivent **la charge du PC entier**, pas les FPS du jeu. Ils restent en mémoire uniquement : notez vos observations avant de fermer.

## 3. Trouver les jeux volumineux

Dans **Stockage → Parcourir…**, choisissez une bibliothèque locale, puis cliquez sur **Analyser**. Testez le changement de page et la réduction de la fenêtre. Après l’analyse, allez dans **Jeux** et cliquez sur un dossier. Vérifiez sa taille, ses plus gros fichiers et, si plusieurs disques sont disponibles, l’estimation de place sur un autre disque. Une analyse incomplète peut masquer cette estimation. Un indice Steam, Epic, GOG ou Xbox ne prouve pas qu’un jeu est installé. L’onglet ne déplace rien.

![Onglet Jeux avec bibliothèque fictive, filtre et estimation sur un second disque](https://raw.githubusercontent.com/wiki/mathmart-AI/Sentinel/images/games-1150-false-tiny-skia.png)

## 4. Estimer les caches

Dans **Entretien → Estimer l’espace**, comparez les seuils **7 j**, **30 j** et **90 j**. Les totaux ne s’additionnent pas. Sélectionnez une catégorie puis changez de seuil : elle doit se décocher. Pour tester sans rien supprimer, arrêtez-vous ici.

## Si un résultat paraît anormal

Notez la version de Windows (`winver`), la page, l’heure, l’action, les étapes de reproduction et le nombre d’autorisations demandées. Pour le moniteur, indiquez aussi le modèle du GPU et si le PC est fixe ou portable. Masquez comptes, chemins, numéros de série et informations privées. Aucun journal brut dans un ticket public. [Dépannage](https://github.com/mathmart-AI/Sentinel/wiki/Diagnostic).

[Recette Windows détaillée](https://github.com/mathmart-AI/Sentinel/blob/v6.1.0/docs/validation-windows.md) · [Mesures et limites](https://github.com/mathmart-AI/Sentinel/blob/v6.1.0/docs/moniteur.md) · [Ancien guide 6.0.1](https://github.com/mathmart-AI/Sentinel/wiki/Verifier-la-6-0)

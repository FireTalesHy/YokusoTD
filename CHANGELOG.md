# Journal des modifications

Les changements notables de YokusoTD, du plus récent au plus ancien.

## 1.6.0 · 1er décembre 2026

### Ajouté

- **Porte des Oni au bout de chaque chemin** : les Oni disparaissent sous son arche, ses lanternes s'allument la nuit.
- **Tracés à plusieurs entrées** : 2 entrées qui se rejoignent (Rizières, Col d'automne, Glycines, Château de Himeji, Dunes), 2 entrées face à face avec la porte au centre (Village de Kōga, Porte des Oni, Sources de Hakone, Mont Osore) et 3 entrées (Monts enneigés, Yomi). Les Oni se répartissent entre les entrées.
- **Nouveaux sens de parcours** : de droite à gauche (Forêt de bambous, Théiers d'Uji, Glaces d'Ezo), depuis l'horizon en zigzag (Gorges de Kiso), serpentin de gauche à droite (Côte de Suma).

### Modifié

- **Terrains redessinés avec deux chartes de pixel art** : village féodal pour le monde 1, Japon fantastique pour le monde 2. Sol, chemins, eau, ciels, nuages, arbres, bâtiments, lanternes et décors en viennent. Chaque niveau a ses éléments (maisons et échoppes au village, château à Himeji, pagode aux glycines, cascade dans les gorges, cristaux dans la forêt des kodama…). La neige, le volcan, les marais, la Porte des Oni, le mont Osore et Yomi gardent leurs couleurs.
- La Vallée des cerisiers profite aussi du décor enrichi.
- Résistance des Oni réajustée aux niveaux 7, 8, 10, 18, 19 et 20 pour garder la difficulté avec les nouveaux tracés.

## 1.5.0 · 1er décembre 2026

### Ajouté

- **Déplacer un personnage pour 50 pièces** : bouton « Déplacer » dans sa fiche. Un fantôme suit le doigt ou la souris avec sa portée, vert si l'emplacement est libre, rouge sinon. Le personnage garde son niveau, sa voie et sa valeur de revente. Échap, clic droit ou toucher le personnage lui-même annule.

### Modifié

- **Interface en jeu refaite**, en laque, or et washi :
  - plaque de vague avec sceau et barre de progression ;
  - boutons ronds en laque en haut à droite, jauge d'encre du pinceau lumineuse ;
  - « Prochaine vague » dans un bandeau washi, les Oni en médaillons (le boss en rouge et or) ;
  - vies et pièces sur des plaques dorées, qui tremblent en rouge quand un Oni passe et s'illuminent quand on gagne des pièces ;
  - cartes d'équipe teintées par rareté, bouton de vague en tambour taiko ;
  - fiche de personnage avec portrait en médaillon, statistiques en pastilles et voies en cartes ;
  - barre de boss avec portrait et graduations, bannières de vague sur un coup de pinceau, panneau de pause en washi.

## 1.4.3 · 29 novembre 2026

### Équilibrage

- **Mode infini, vague 40** : c'est la première vague avec deux boss en même temps, et elle était presque impossible à passer (Ura y avait environ 150 000 PV). Ses boss ont maintenant 60 % d'armure en moins et 2 fois moins de PV. Le bot la passe désormais au terrain 1 dès le rang 3, et au terrain 10 au rang 6.

## 1.4.2 · 28 novembre 2026

### Corrigé

- Sur les téléphones très allongés, les menus gardaient un format 16:9 avec des bandes noires : ils occupent maintenant tout l'écran (le décor est recadré). En partie, la barre des cartes s'élargit pour remplir l'écran.
- Le sous-titre du bouton Jouer (prochain niveau) ne déborde plus.

### Ajouté

- Dans le navigateur intégré d'une appli (Snapchat, Instagram, TikTok…), qui bloque le plein écran, un bandeau propose « Ouvrir dans Chrome » (Android) ou explique comment passer par Safari (iPhone).

## 1.4.1 · 28 novembre 2026

### Ajouté

- **Plein écran automatique sur mobile** : au premier toucher, le jeu passe en plein écran et se verrouille en paysage (Android). Désactivable dans Réglages.
- **Jeu installable comme une appli** (manifeste, icône, service worker) : ajouté à l'écran d'accueil, il s'ouvre en plein écran sans aucune barre du navigateur. Bouton « Installer l'appli » dans Réglages quand le navigateur le propose, sinon la marche à suivre.

## 1.4.0 · 28 novembre 2026

### Ajouté

- **Mode infini séparé**, accessible depuis le bouton « Mode infini » sous Jouer : choisis un terrain déjà débloqué et tiens le plus longtemps possible, sans dernière vague. Un record par terrain.
- **Un coffre toutes les 10 vagues, de plus en plus rare** : bois (vague 10), pierre (20), marbre (30), rubis (40), puis légendaire à chaque palier à partir de la vague 50. Les koban par vague arrivent après la 20e.

### Corrigé

- En portrait (interface pivotée), on ne pouvait pas faire défiler les listes, par exemple les personnages de l'écran Équipe. Le défilement au doigt marche maintenant partout, avec un élan au lâcher.

## 1.3.1 · 28 novembre 2026

### Corrigé

- Fiche d'amélioration : « Vendre » et « ✕ » passent tout en haut de la fiche, à l'opposé des boutons « Choisir » et « Améliorer » (en bas). Plus aucun risque de toucher le mauvais bouton.

## 1.3.0 · 28 novembre 2026

### Ajouté

- **Mode portrait sur téléphone** : l'interface pivote d'elle-même et le jeu remplit tout l'écran, même avec la rotation automatique bloquée. Le glisser-déposer, la fiche des personnages et les coffres suivent la rotation.
- **Réglages** : musique et effets sonores séparés (mémorisés), plein écran (avec verrouillage en paysage sur Android), effacement de la progression en deux étapes, crédits et numéro de version.
- **Terrains enrichis (niveaux 2 à 20)** : une vingtaine d'éléments de décor propres à chaque thème (épouvantails et gerbes de riz, jizō, puits, barques sur la plage, bannières nobori, tombes, moulinets d'Osorezan, bonshommes de neige, roches de lave, kodama, champignons, feux follets…), des bosquets, une lisière de végétation en haut et en bas du terrain, des détails au sol et un gazon plus nuancé. Le niveau 1 ne change pas.

### Modifié

- **Menu principal** clarifié : un seul dock centré, Équipe et Coffres à gauche, le bouton Jouer (avec le prochain niveau) au milieu, Livre des Oni et Réglages à droite. Les kanji des boutons sont remplacés par des icônes en pixel art (casque, coffre, masque d'Oni, engrenage, haut-parleur).
- Fiche d'amélioration plus compacte sur les petits écrans : la zone des voies défile au lieu de déborder, et les boutons sont plus grands au doigt.

### Corrigé

- **Sur mobile, toucher « Choisir » ou « Améliorer » pouvait vendre le personnage** : sur les écrans peu hauts, le bouton Vendre recouvrait les boutons d'amélioration. Il est maintenant toujours sous les voies, demande une confirmation (deuxième toucher), et un toucher trop rapide juste après l'ouverture ou une amélioration est ignoré.

## 1.2.0 · 27 novembre 2026

### Ajouté

- **5 nouveaux coffres** dessinés en pixel art, chacun en version fermée et ouverte : bois, pierre, marbre, rubis et légende.
- **Ouverture de coffre animée** : chute et rebond, rayons à la couleur du coffre, tremblement, éclair, colonne de lumière, pluie de pièces et cartes qui se retournent une à une. Un nouveau personnage a sa grande carte, un halo de sa rareté et un sceau « Nouveau ! ».
- **Amélioration des personnages** : les coffres donnent des cartes en double. Avec ces cartes et des koban, un personnage monte jusqu'au rang 10 (+10 % de dégâts par rang).
- **Écran de fin de combat** refait : sceau, étoiles qui apparaissent une à une, statistiques (vies, vagues, Oni vaincus, durée) et butin illustré avec un bouton pour ouvrir chaque coffre. En cas de défaite, il montre les Oni qui ont percé les défenses, avec un conseil et un lien vers leur fiche.
- Un coffre toutes les 10 vagues en mode infini, de plus en plus rare.
- Nouvelle icône de koban et nouvelle illustration de la monnaie dans les récompenses.

### Modifié

- **Plus de boutique** : les coffres se gagnent uniquement en jouant. Les koban servent à améliorer les personnages et à l'offrande au sanctuaire.
- **Menu Coffres** refait : grand coffre sélectionné, étagère avec les 5 types, offrande et rappel des façons d'en gagner. La liste des personnages n'y figure plus.
- **Menu Équipe** : personnages triés du plus rare au moins rare, débloqués et verrouillés séparés par un trait.
- **Menus plus simples** : le bouton retour de chaque écran ramène au menu principal. La carte n'a plus qu'un bouton Menu et une flèche pour passer à l'autre carte.
- Les coffres des anciennes sauvegardes sont convertis (laque en marbre, or en rubis), et les rangs déjà gagnés sont conservés.

### Corrigé

- Lancer une partie juste après l'ouverture du jeu pouvait charger un autre niveau que celui choisi.
- Le bouton « Niveau suivant » manquait à partir du niveau 10.

## 1.1.1 · 27 novembre 2026

### Modifié

- Sur l'écran titre, les héros se tiennent sur une étagère en bois laqué (plateau clair, filet doré, volutes et ornement central) à la place de la dalle de pierre. Elle s'adapte au nombre de personnages de l'équipe.

## 1.1.0 · 27 novembre 2026

### Ajouté

- **10 nouveaux personnages**, chacun avec une recrue et 2 voies d'évolution :
  - Hawacha (salves de fusées) : Hawacha ardent, Hawacha de siège.
  - Prêtresse shintō (ofuda qui touchent les spectres) : Miko du sanctuaire, Kitsune.
  - Kunoichi (kunaï empoisonnés) : Kunoichi écarlate, Kunoichi au masque.
  - Guerrier onmyōji (sceaux en zone) : Maître des sceaux, Invocateur de shikigami.
  - Lancier sōhei (longue allonge) : Sōhei, Naginata lourde.
  - Chevalier français (anti-boss) : Paladin, Chevalier à la lance.
  - Mousquetaire (tir lourd) : Mousquetaire du roi, Bretteur.
  - Courtisane (repousse les Oni) : Danseuse à l'éventail, Oiran.
  - Condottiere (butin sur chaque Oni achevé) : Capitaine mercenaire, Lansquenet.
  - Troubadour (renforce les alliés) : Ménestrel, Barde de guerre.
- **Nouvelles capacités** : toucher les spectres, poison, percer l'armure, bonus contre les boss, repousser les Oni, butin, pièces gagnées par le charme, chant qui augmente les dégâts ou la cadence des alliés proches.
- **Deuxième carte du pays, « Au-delà de la Porte »**, débloquée en scellant la Porte des Oni. Elle compte 10 nouveaux niveaux de 20 vagues : jardin des glycines, théiers d'Uji, gorges de Kiso, château de Himeji, sources de Hakone, forêt des kodama, dunes de Tottori, glaces d'Ezo, mont Osore et Yomi.
- **Nouveau boss final** : Sōjōbō, roi des tengu (niveau 20). Il vole, se régénère et appelle des corbeaux.
- **Livre des Oni** : une page par Oni et par boss, avec ses statistiques, ses capacités, son niveau de première apparition et des conseils pour le battre. Les Oni pas encore rencontrés restent en silhouette.
- **Sons d'interface** sur les boutons des menus (pack SoundWeaver, licence MIT).
- Outil `tools/sprites/build2.py` pour découper la deuxième planche de personnages.

### Modifié

- **Menu principal refait** : boutons disposés comme dans un jeu de tower defense mobile (gros bouton « Jouer » au centre, raccourcis dans les coins), en laque, feuille d'or et sceaux.
- Ura, roi des Oni, devient le boss du niveau 15. Les sauvegardes existantes débloquent dans le livre les Oni des niveaux déjà gagnés.
- Le compteur d'étoiles et la progression de l'écran titre tiennent compte des 20 niveaux.

## 1.0.0

- Carte du pays illustrée en pixel art pour choisir les niveaux.
- 20 vagues par niveau, mode infini après la 20e vague et raretés des personnages.
- Version à 10 personnages avec 2 voies d'évolution chacun, et publication sur GitHub Pages.
- Première version du jeu, d'abord appelée « Kimon · La Porte des Oni ».

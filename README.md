# Rogues Exiles

Un auto-battler roguelike qui se joue dans le navigateur, entièrement à la souris. Tu incarnes un des quatre Rogues et tu pilles un donjon de cinq étages au fil de combats automatiques en 1 contre 1. Tu choisis ton chemin, tes compétences, tes objets et tes reliques, puis tu décides : ressortir vivant avec le butin, ou descendre plus bas.

## Jouer

> ⚠️ **Pre-release : version de test.** Le jeu n'est pas terminé. Il reste des bugs, l'équilibrage n'est pas fixé, et une version suivante pourra effacer ta sauvegarde.

### ▶ [Jouer dans le navigateur](https://marwanetoury.github.io/rogue-exiles-public/)

Version en ligne : 0.1.0-beta.18 (pre-release). Rien à installer. Le jeu se joue mieux dans Chrome, Edge ou Firefox, sur ordinateur, en plein écran (F11). Ta sauvegarde reste dans ton navigateur ; connecte-toi avec Discord (Paramètres, depuis le Repaire) pour la garder aussi sur ton compte et la retrouver sur un autre appareil.

**Hors ligne :** télécharge `RoguesExiles-0.1.0-beta.18.zip` dans la [release](https://github.com/MarwaneToury/rogue-exiles-public/releases/tag/v0.1.0-beta.18), extrais tout le dossier, puis double-clique sur `Jouer.bat` (Windows). Le fichier `LISEZMOI.txt` de l'archive explique comment faire sur Mac et Linux. Cette version a sa propre sauvegarde, distincte de celle du jeu en ligne.

## Donner ton avis

Après quelques runs, envoie tes impressions dans un message : ce qui t'a plu, ce qui t'a gêné, les bugs rencontrés.

## Notes de version

### 0.1.0-beta.18 (pre-release)

- Insaisissable : trois nouveaux Passifs Légendaires. Au-delà de l’éclipse (Ombre) : +5 % d’esquive ; toutes les 12 s, pendant 1 s plus 0,5 s par compétence d’Ombre au-delà de 8, tous tes coups sont des Embuscades et toutes les attaques ennemies sont esquivées. Au-delà de la volée (Lames) : +5 % de critique ; chaque Embuscade lance 1 dague par compétence de Lames au-delà de 8, à 40 % des dégâts. Au-delà du cocktail (Venin) : +20 PV max ; ton Poison inflige +10 % de dégâts par altération différente sur la cible, par compétence de Venin au-delà de 8.
- Au-delà du plafond est réservé à l’Écorcheur.
- Écorcheur : Au-delà du sang est refait. +30 PV max ; +0,3 % de dégâts par % de PV perdu, par compétence de Lames au-delà de 8 ; tes Saignements te rendent 5 % de leurs dégâts en PV.
- Perfide : Double peine ne déclenche plus qu’une Rupture.
- Exécuteur de l’ombre : dégâts ramenés à 0,5 % des PV max (au lieu de 3 %).
- Dans l’offre de compétences, un Au-delà arrive en vortex : la lumière de la fenêtre est aspirée en une boule qui s’ouvre en carte. Le prendre joue l’éveil du Rogue, mis en scène selon son type.
- En combat, les Au-delà ont leurs animations : dagues de la volée, dissolution en vapeur, fioles de l’incision, gouttes du cocktail, silhouettes rouges du sang, âmes du pardon. Plus tu as de compétences au-delà de 8, plus l’effet est grand.
- Nouvelles icônes pour les Au-delà ; animation d’Aguerri.

### 0.1.0-beta.17 (pre-release)

- Apothicaire : nouveau Passif Légendaire de Lames, Au-delà de l’incision. +5 % de critique ; chaque critique a 10 % de chances par compétence de Lames au-delà de 8 de faire tiquer aussitôt tout le Poison de la cible, sans retirer de cumul ni raccourcir sa durée.
- Apothicaire : nouveau Passif Légendaire d’Ombre, Au-delà des vapeurs. +5 d’armure ; chaque esquive empoisonne l’attaquant (2 cumuls par compétence d’Ombre au-delà de 8) et le Ralentit 1 s.
- Les crapauds d’Au-delà du marais regardent enfin le monstre.

### 0.1.0-beta.16 (pre-release)

- Écorcheur : nouveau Passif Légendaire de Venin, Au-delà de la fièvre. +5 % de vitesse d’attaque ; chaque fois que le Poison de la cible franchit 10, 20, 30… cumuls, il entre en fièvre : +10 % de vitesse d’attaque par compétence de Venin au-delà de 8, pendant 3 s. Au-delà du plafond lui est aussi proposé.
- Nouveau Passif de Lames, Aguerri (Commune) : tous les 6 coups qui touchent, +1 dégât jusqu’à la fin du combat.
- Frénésie (Écorcheur) redevient une hausse de vitesse d’attaque : +20/+25/+30 % pendant 4 s, recharge 13/12/11 s.
- Remède amer (Apothicaire) : la potion qu’il fait boire apparaît dans ta fiche pendant le combat.
- Les Techniques sont carrées, les Passifs ronds : dans le Carnet, le Build et à la montée de niveau. Les icônes des Passifs sont refaites pour le rond.
- Repaire : l’œil des cierges de corruption s’ouvre davantage dès le premier niveau, et son blanc jaunit à mesure que la corruption monte.

### 0.1.0-beta.15 (pre-release)

- L’étal du Receleur garde la même taille quand tu achètes ou vends, même une fois ton sac vidé.

### 0.1.0-beta.14 (pre-release)

- Coffre ouvert : le coffre, l’or et le trésor tiennent sur une ligne au-dessus des objets à choisir. Plus besoin de défiler.

### 0.1.0-beta.13 (pre-release)

- Compteur de dégâts à la place du journal de combat, entre les deux fiches : chaque source avec son icône, son nombre de déclenchements et ses dégâts. Trois onglets : Infligés, Subis et Divers (soins, esquives, armure, altérations posées). Au survol du Poison ou du Saignement, ce qui les a posés. Le bouton « Dégâts » l'affiche ou le cache.
- Chrono du combat, en secondes, qui suit la vitesse choisie.
- Bouton « Build » en combat (ou touche B) : ton build s'ouvre et le combat se met en pause.
- Fin de combat sans fenêtre : gains, butin et « Continuer » sous la bannière Victoire ; cause de la défaite et « Voir le récap » sous la bannière Défaite.
- Cartes d'étage plus larges et plus variées : 5 chemins au lieu de 4, jamais de passage obligé par une seule salle, des bifurcations qui proposent deux salles différentes, et une carte bien répartie sur l'écran.
- Le Receleur a son portrait et ses répliques. Il propose 1 potion et 2 reliques (une Commune à 100 or, une Rare à 150 or).
- Reliques : le Sceau du maître-voleur donne le passif d'un monstre ; le Miroir des Exilés renvoie à l'ennemi les 3 premières altérations de chaque combat ; la Fiole du chaos inflige une altération au hasard à chaque Technique ; la Lanterne du bourreau donne +40 % de tes dégâts de toutes sources ; le Boulet du geôlier marche aussi sur les Ralentis ; le Cœur d'airain agit toutes les 12 s.
- Équilibrage : Frénésie (Écorcheur) donne +1/+2/+4 dégâts jusqu'à la fin du combat, cumulables (recharge 12/11/10 s) ; Lames (2) passe à +10 % de critique ; l'Écorcheur commence avec 2 d'armure, l'Insaisissable avec 18 % d'esquive, l'Apothicaire avec 280 PV.
- Nouveau son des coups critiques, plus sourd.
- Nouvelles icônes des salles de la carte et de la barre du butin ; panneau du Build plus lisible (Passifs en icônes, synergies sans défilement).
- Écran de reprise : « Nouvelle run » à gauche, « Reprendre la run » à droite.

### 0.1.0-beta.12 (pre-release)

- Connexion avec Discord (Paramètres, depuis le Repaire) : ta progression et ta run en cours te suivent d'un appareil à l'autre. Si ton navigateur et ton compte ont chacun avancé de leur côté, le jeu te montre les deux et tu choisis celle que tu gardes.
- Les mécaniques des monstres deviennent des passifs : une ligne chacun dans la fiche du combat, et une case sous le monstre qui s'allume quand il agit.
- À la première rencontre d'un monstre, ses passifs te sont présentés, puis expliqués la première fois qu'ils agissent. Réglage « Revoir les présentations » dans les Paramètres.
- Bestiaire dans le Carnet du Receleur : chaque monstre affronté, avec ses passifs.
- Fiches de combat plus lisibles : Critique et Dégâts critiques séparés, plus de PV max (déjà sur la barre de vie).
- Plein écran dans les Paramètres (« Affichage »).
- Des piliers décorés dans les bandes sur les côtés, quand la fenêtre est plus large que le jeu.
- « Copier les stats » est retiré des Paramètres.
- En anglais, le Roi-Liche s'appelle The Lich King.

### 0.1.0-beta.11 (pre-release)

- Le jeu continue en arrière-plan (Alt+Tab, fenêtre cachée), son compris.
- Le Kraken des Abysses a un nouveau dessin.

### 0.1.0-beta.10 (pre-release)

- Les niveaux de corruption 5 à 10 sont adoucis : Élites du Donjon peuplé, Rage du gardien et Frénésie frappent moins fort.

### 0.1.0-beta.9 (pre-release)

- Le jeu est traduit en anglais : choix Français / English dans les Paramètres, langue du navigateur au premier lancement.
- Au-delà du pardon a son animation : des chaînes violettes qui se tendent sur la cible.
- Le Prisme du Golem de cristal étourdit 0,2 s au lieu de 0,1 s.

### 0.1.0-beta.8 (pre-release)

- Le jeu en ligne installe les nouvelles versions tout seul, sur la carte, sans perdre la run.
- La Gargouille frappe encore moins fort et moins vite.

### 0.1.0-beta.7 (pre-release)

- Au-delà du sang a son animation : des filets de sang qui rejoignent l'Écorcheur.
- La Gargouille frappe 15 % moins fort.

### 0.1.0-beta.6 (pre-release)

- Compétences Légendaires : un passif « Au-delà » par Rogue, proposé à partir de 8 compétences de son type.
- Lames dans le noir, nouvelle Technique de l'Insaisissable.
- Contre-attaque : 80 % de chance de riposter avec une attaque critique. Esquive acrobatique : 2 % des PV max par esquive.
- Une run en cours reprend sans être effacée.

### 0.1.0-beta.5 (pre-release)

- Chaque étage a au moins une Planque sur chaque chemin avant le Trésor du milieu, avec un peu moins de Rencontres.
- Malus des objets nettement allégés ; quelques-uns coûtent de l'armure.
- L'étage s'affiche avec le total pendant la run (« Étage 2/5 »).
- Une run en cours reprend sans être effacée.

### 0.1.0-beta.4 (pre-release)

- Remède amer (Apothicaire) : il boit une potion du jeu au hasard, sauf une potion déjà active. La Potion de soin rend 35 % des PV max, les autres donnent leur effet jusqu'à la fin du combat. Le rang raccourcit la recharge.
- Peau de crapaud (Apothicaire) devient un Gonflement : pendant 4 s, les coups reçus ne font que la moitié de leurs dégâts, puis il recrache la réserve sur l'ennemi, en dégâts directs et en Poison.
- Une run en cours reprend sans être effacée.

### 0.1.0-beta.3 (pre-release)

- Les objets Rares, Épiques et Légendaires ont maintenant un prix : en plus de leurs bonus, chacun fait baisser une autre stat (en rouge sur la carte). Un Rare coûte un peu, un Épique davantage, un Légendaire beaucoup. Il faut donc choisir ses objets selon son Rogue, au lieu de tout prendre. Les PV et l’armure ne baissent jamais.
- Une run en cours reprend avec les nouvelles stats de ses objets.

### 0.1.0-beta.2 (pre-release)

- Correctif : sous Firefox et les navigateurs qui en dérivent (Zen, LibreWolf…), le jeu se figeait en entrant dans un combat juste après le précédent.

### 0.1.0-beta.1 (pre-release)

Première version de test :

- 4 Rogues : l'Insaisissable, l'Apothicaire, l'Écorcheur et le Perfide. Les trois derniers se débloquent par des Hauts faits.
- Un donjon de 5 étages, chacun avec ses monstres, ses Élites et son boss. Le Grand Casse se joue au dernier étage.
- Des compétences (Techniques et Passifs), des objets, des reliques, des potions, des trésors, des Rencontres et le Receleur.
- Au Repaire : Reliquaire, Carnet du Receleur, Hauts faits, et 10 niveaux de corruption à débloquer.

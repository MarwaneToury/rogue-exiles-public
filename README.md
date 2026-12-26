# Rogue Exiles

Un auto-battler roguelike qui se joue dans le navigateur, entièrement à la souris. Tu incarnes un des trois Rogues (un quatrième est en préparation) et tu pilles un donjon de dix étages au fil de combats automatiques en 1 contre 1. Tu choisis ton chemin, tes compétences, tes objets et tes reliques, puis tu décides : ressortir vivant avec le butin, ou descendre plus bas.

## Jouer

> ⚠️ **Pre-release : version de test.** Le jeu n'est pas terminé. Il reste des bugs, l'équilibrage n'est pas fixé, et une version suivante pourra effacer ta sauvegarde.

### ▶ [Jouer dans le navigateur](https://marwanetoury.github.io/rogue-exiles-public/)

Version en ligne : 0.1.0-beta.46 (pre-release). Rien à installer. Le jeu se joue mieux dans Chrome, Edge ou Firefox, sur ordinateur en plein écran (F11), ou sur téléphone tenu à l’horizontale. Sur téléphone, tu peux aussi l’installer comme une appli (Paramètres, ligne « Application »). Ta sauvegarde reste dans ton navigateur ; connecte-toi avec Discord (Paramètres, depuis le Repaire) pour la garder aussi sur ton compte et la retrouver sur un autre appareil.

**Hors ligne :** télécharge `RogueExiles-0.1.0-beta.46.zip` dans la [release](https://github.com/MarwaneToury/rogue-exiles-public/releases/tag/v0.1.0-beta.46), extrais tout le dossier, puis double-clique sur `Jouer.bat` (Windows). Le fichier `LISEZMOI.txt` de l'archive explique comment faire sur Mac et Linux. Cette version a sa propre sauvegarde, distincte de celle du jeu en ligne.

## Donner ton avis

Après quelques runs, envoie tes impressions dans un message : ce qui t'a plu, ce qui t'a gêné, les bugs rencontrés.

**Statistiques anonymes :** le jeu note chaque partie lancée, finie ou abandonnée (Rogue, corruption, étage atteint), pour m'aider à régler la bêta. Aucune donnée personnelle : un identifiant tiré au hasard par navigateur, et ton pseudo Discord seulement si tu es connecté.

## Notes de version

### 0.1.0-beta.46 (pre-release)

Une version pour les téléphones : le jeu chauffait et ramait, il travaille maintenant beaucoup moins.

- **Téléphone qui chauffe.** Le jeu redessinait tout l'écran jusqu'à 120 fois par seconde, même quand rien ne bougeait. Sur téléphone, il se limite à 30 images par seconde hors combat et 60 en combat.
- **Carte bien plus légère.** C'était l'écran le plus lourd du jeu : son dessin demande quatre fois moins de travail, sur téléphone comme sur ordinateur.
- **Appuis plus vifs.** Les boutons répondent plus vite, le processeur n'étant plus occupé en continu.
- **Jeu en arrière-plan.** Sur téléphone, le jeu et la musique s'arrêtent quand tu changes d'appli ou verrouilles l'écran, et reprennent au retour.
- **Build et arbre ouverts.** Le jeu caché derrière ne tourne presque plus.
- **Coup fatal.** L'image ne se fige plus un instant quand le monstre tombe.

Si ton téléphone chauffe encore, dis-moi sur quel écran : c'est le genre de retour qui m'aide le plus.

Ta sauvegarde, tes déblocages et ta run en cours sont gardés. L'équilibrage bouge encore : tes retours sont les bienvenus.

Les notes des versions précédentes sont sur la page des [releases](https://github.com/MarwaneToury/rogue-exiles-public/releases).

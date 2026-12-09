# Rogues Exiles

Un auto-battler roguelike qui se joue dans le navigateur, entièrement à la souris. Tu incarnes un des quatre Rogues et tu pilles un donjon de cinq étages au fil de combats automatiques en 1 contre 1. Tu choisis ton chemin, tes compétences, tes objets et tes reliques, puis tu décides : ressortir vivant avec le butin, ou descendre plus bas.

## Jouer

> ⚠️ **Pre-release : version de test.** Le jeu n'est pas terminé. Il reste des bugs, l'équilibrage n'est pas fixé, et une version suivante pourra effacer ta sauvegarde.

**Dernière version :** [0.1.0-beta.1 (pre-release)](https://github.com/MarwaneToury/rogue-exiles-public/releases/tag/v0.1.0-beta.1)

1. Télécharge `RoguesExiles-0.1.0-beta.1.zip` dans la release, puis extrais tout le dossier.
2. Sous Windows, double-clique sur `Jouer.bat`. Le jeu s'ouvre dans ton navigateur. Garde la petite fenêtre noire ouverte pendant que tu joues.
3. Sur Mac ou Linux, ouvre un terminal dans le dossier `jeu` et lance `python3 -m http.server 8765`, puis va sur http://localhost:8765/.

Le jeu se joue mieux dans Chrome, Edge ou Firefox, en plein écran (F11). Le fichier `LISEZMOI.txt` de l'archive explique tout ça en détail.

## Donner ton avis

Après quelques runs, ouvre les Paramètres (l'engrenage en bas à droite, ou Échap), clique sur « Copier les stats », puis colle le texte dans un message. Il contient le détail de tes runs terminées : tes choix, tes combats et ton build.

## Notes de version

### 0.1.0-beta.1 (pre-release)

Première version de test :

- 4 Rogues : l'Insaisissable, l'Apothicaire, l'Écorcheur et le Perfide. Les trois derniers se débloquent par des Hauts faits.
- Un donjon de 5 étages, chacun avec ses monstres, ses Élites et son boss. Le Grand Casse se joue au dernier étage.
- Des compétences (Techniques et Passifs), des objets, des reliques, des potions, des trésors, des Rencontres et le Receleur.
- Au Repaire : Reliquaire, Carnet du Receleur, Hauts faits, et 10 niveaux de corruption à débloquer.

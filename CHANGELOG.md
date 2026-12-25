# Journal des modifications

Les versions précédentes restent toutes dans l'historique GitHub (onglet « Commits ») : on peut revenir à n'importe laquelle.

## v51

- **Plus de tour bloqué quand on allume (ou éteint) la lampe de la cible pendant un tour** (« Retire les fléchettes pour
  continuer » qui ne part plus). L'image « cible vide » ne correspondait plus du tout, donc le retrait n'était jamais
  reconnu : vu sur la vidéo REC de Nathan (25 s bloqué en vrai, bloqué jusqu'à la fin en relecture). Maintenant : si on
  attend le retrait, qu'une grande partie de la cible a changé (lumière) et que l'image est stable sans main depuis 2,5 s
  après le passage d'une main, le retrait est validé et les images de référence sont reprises.
- `tscore.py` : note une relecture en appariant chaque vraie fléchette (instant + score) à la détection la plus proche.

## v50

- **Pointe mieux trouvée sur les fléchettes à fût bagué et pointe sombre** (les fléchettes de Nathan). Réglé sur la vidéo
  REC d'une vraie partie (24 fléchettes, rejouée dans l'appli comme une caméra) :
  - le suivi fin ne s'arrête plus au milieu du fût quand une bague sombre se confond avec le fond : s'il retrouve la
    fléchette un peu plus loin dans l'axe (≈ 15 mm), il continue ;
  - quand l'image est peu détaillée (moins de 1,2 px par mm, cible petite dans l'image), le fût paraît plus fin qu'il
    n'est : la règle « pointe pas vue → bout du fût + longueur de pointe » s'applique dès 3 mm de fût vu (au lieu de 5).
  - Vidéo de la partie : 15,6 justes sur 24 en v49 (moyenne de 5 passages) → 17,5 en v50. Banc (mêmes lancers que v49) :
    classiques 19/20 contre 14/20, Winmau-like 16/19 contre 15/19, noires 12/19 contre 11/19.
- Outil de test : `replay.py` rejoue une vidéo REC de l'appli comme si c'était la caméra.

## v49

- **Plus de 0 comptés tout seuls quand un doigt reste devant la cible** après le retrait des fléchettes. L'image
  « cible vide » n'est plus prise tant qu'il reste quelque chose devant la cible (comparée à la dernière cible vide sûre ;
  un objet laissé immobile plus de 6 s est accepté). Avant : le départ du doigt comptait comme une fléchette (souvent un 0)
  et le tour suivant pouvait rester bloqué. Banc avec doigt : 3 fantômes et 16 fléchettes manquées sur 3 parties → 0 et 0.
- **Pointe mieux suivie quand le suivi fin s'arrête au bout du fût** : si la pointe n'est qu'en partie vue, on ajoute la
  longueur de pointe apprise ; si le suivi fin n'a presque rien trouvé, on garde le suivi grossier quand il va plus loin.
  Comparaison sur les mêmes lancers (200 fléchettes, 5 modèles dont vertes et toutes noires) : 124 justes contre 122 en v48.
- **20-5-1 et 1-1-1 : « Andouille ! »** (fichier Voix_test1 de Nathan). Le « D'oh ! » reste sur les autres volées en 5 et 1.
- Banc d'essai : fléchettes vertes et toutes noires, scénario « doigt resté devant la cible » (`doigt=rim|in`),
  lancers identiques d'un essai à l'autre.

## v48

- **Carillon quand la volée contient un triple 20** (son fourni par Nathan), joué à la fin de l'annonce, une seule fois
  par volée (même avec plusieurs T20 ou un 180). Aussi sur une partie gagnée, pas sur un bust. Même interrupteur dans Partie.
- **Nouveau « D'oh ! »** (son fourni par Nathan) à la place de l'ancien.

## v47

- **« T'es nul ! » sur un 1-1-1** (son fourni par Nathan) à la place du « D'oh ! ». Les autres volées (20-5-1, 5-5-5,
  mélanges de 5 et de 1) gardent le « D'oh ! ». Même interrupteur dans Partie.

## v46

- **« D'oh ! » aussi quand toute la volée finit dans le 5 et le 1** (les voisins du 20) : 5-5-5, 1-1-1, 5-5-1, 5-1-1…
  en plus du 20-5-1. Toujours en simple uniquement.

## v45

- **« D'oh ! » sur un 26** : quand les 3 fléchettes du tour sont 20, 5 et 1 en simple (dans n'importe quel ordre),
  la voix annonce la fléchette normalement puis joue un « D'oh ! » de dessin animé (généré avec ElevenLabs, intégré à l'appli :
  fonctionne sans internet et dans l'appli Android). Interrupteur dans Partie → « Bruitage D'oh ! ».

## v44

- **Page d'accueil redessinée**, style moderne et épuré : fond sombre uni, cible dessinée au trait, gros bouton
  « Nouvelle partie », cartes Joueurs / Statistiques / Réglages avec icônes. Une partie en cours s'affiche dans une carte
  avec le score de chaque joueur et le bouton « Reprendre la partie ».

## v43

- **Page d'accueil** au lancement : Reprendre la partie (si une partie est en cours), Nouvelle partie, Joueurs, Statistiques, Réglages.
- **Bouton maison** en haut à gauche pendant la partie : Pause (retour à l'accueil, la partie reste à reprendre),
  Abandonner (enregistrée « non finie » dans les statistiques) ou Continuer à jouer. Rien n'est compté pendant qu'on est sur l'accueil.
- **Pointes en acier foncé** (fléchettes Winmau MvG de Nathan) : la caméra prenait la pointe pour l'ombre de la fléchette et
  s'arrêtait au bout du fût (~2 cm trop court). Si la zone juste après le fût est devenue plus sombre, la longueur de la pointe est ajoutée.
  Banc d'essai avec ces fléchettes (empennages jaunes, noirs, tige verte) : ~44 % justes en v42 → ~67 % (erreur typique 1-3 mm au lieu de 7-18 mm).
  Les fléchettes à pointe claire ne sont pas touchées par ce changement.

## v42

- **Score annoncé plus vite** : une fléchette bien visible part en analyse dès la première image (avant : 2 images),
  et l'appli attend 100 ms d'immobilité au lieu de 150. Sur le banc d'essai, entre l'impact et le score : ~0,65 s au lieu de ~0,95 s.
- **Analyse de la pointe ~10 fois moins coûteuse** : la comparaison fine n'est calculée que là où la pointe est cherchée
  (avant : sur toute la zone). C'était la partie la plus lente sur téléphone.
- **Moins de calcul au calme** (téléphone moins chaud, donc moins de ralentissement au fil des parties) : les images pleine
  résolution ne sont gardées que pendant l'analyse d'une fléchette.
- **Voix** : la voix n'est plus coupée/relancée quand elle ne parlait pas (sur certains téléphones, ça ajoutait un temps mort).
- **Diagnostic** : Partie → Détection et diagnostic affiche le temps entre le moment où la fléchette est vue et celui où elle est comptée.

## v41

- **Caméra fluide** : l'aperçu est maintenant la vidéo de la caméra elle-même, affichée par la carte graphique. Il garde la
  cadence de la caméra (30 images/s) même pendant l'analyse ; avant, l'image était recopiée par l'appli et tombait à ~5 images/s.
- **Caméra** : au moins 24 images/s demandées ; si le téléphone n'y arrive pas en 4K, l'appli passe toute seule en 1440p puis 1080p.
  La cadence réelle et le temps d'analyse sont affichés dans Partie → Détection et diagnostic.
- **Plus rapide** : une seule lecture de l'image par étape (découpe faite par la carte graphique), analyse toutes les ~70 ms au lieu
  de 100 ms, fléchette comptée après 150 ms d'immobilité au lieu de 200 ms.
- **Détection** :
  - l'image moyennée pour trouver la pointe ne prend plus que des images où la fléchette est déjà immobile (une fléchette qui
    vibrait encore laissait un « fantôme » et faussait la pointe) ;
  - pointe noire ou invisible sur le fond : toute la longueur de la pointe est ajoutée au bout du fût (avant : 5 mm seulement),
    et la longueur de pointe est apprise sur tes fléchettes ;
  - la pointe ne part plus dans l'ombre de la fléchette (elle s'arrêtait jusqu'à 2 cm trop loin).
- **Cricket** : un numéro qui ne compte pas (1 à 14) s'affiche et s'annonce « Passe ». Le clavier de correction du cricket
  ne montre que 15 à 20, 25, Bull, Passe et Raté.
- **Grand écran** : le tableau complet reste affiché en grand (toutes les marques au cricket, tous les joueurs et leur score sinon),
  les boutons sont en haut.
- **Corrections en haut de l'écran** : les fléchettes, Annuler / Tour suivant et le clavier de correction sont en haut ;
  la caméra passe en bas en portrait (on n'a pas besoin de la toucher).

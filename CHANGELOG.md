# Journal des modifications

Les versions précédentes restent toutes dans l'historique GitHub (onglet « Commits ») : on peut revenir à n'importe laquelle.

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

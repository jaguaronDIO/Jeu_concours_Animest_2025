# Mots croisés — Jeu concours Anim'Est 2025

Petite page web pour aider les visiteurs de la convention à remplir les mots croisés du jeu concours et à trouver le mot mystère.

## Principe du jeu

Tanu a caché des mots dans toute la convention :

- La grille comporte **12 mots numérotés de 1 à 12**, répartis en **paires** (1 et 2, 3 et 4, etc.).
- Pour chaque paire, un mot est à deviner grâce à une énigme, et l'autre est caché à proximité (à moins de 2 mètres).
- Les zones correspondantes sont indiquées dans la section **« Énigmes & Zones »** de la page (Hall 3, amphi 300, amphi 850, Maid café, 2ème étage, et deux activités à réaliser).
- Une fois tous les mots trouvés, les lettres **en or brillant** de la colonne verticale forment le **mot mystère**.
- Pour participer, il suffit de remplir le [Google Form du concours](https://docs.google.com/forms/d/e/1FAIpQLSesocR1ZPn3eeKloBcPPvLjRrGTOEK_N7Robkq5R95WX2wSIQ/viewform?usp=dialog) avec sa réponse. La page ne valide pas les réponses automatiquement : c'est le formulaire qui fait foi.

## Utilisation

Aucune installation ni serveur n'est nécessaire :

1. Ouvrez `crossword_fil_rouge.html` dans un navigateur (double-clic sur le fichier).
2. Cliquez sur une case et tapez une lettre : le passage à la case suivante est automatique.
3. Utilisez les flèches du clavier pour naviguer et `Retour arrière` pour effacer (la case vidée puis le retour en arrière permettent de corriger).
4. Cliquez sur **« Reset Grille »** pour effacer toutes les lettres saisies.
5. Sur mobile, la saisie tactile est prise en charge et l'affichage s'adapte à l'écran.

## Fonctionnement technique

- Le projet se résume à **un seul fichier HTML** contenant le style (CSS) et la logique (JavaScript) : pas de dépendance, pas de build.
- La grille est générée côté navigateur à partir de deux tableaux dans le script :
  - `gridStructure` : la forme de la grille (`0` = case vide, `"A"` = case à remplir) ;
  - `wordStarts` : les positions des numéros de 1 à 12.
- Les cases du mot mystère sont définies par `ismotsseecretCell()` et mises en évidence en doré.
- Les lettres saisies sont converties en majuscules ; seules les lettres A-Z sont acceptées.
- La page est responsive : animations et motifs de fond désactivés sur mobile, et la grille est reconstruite lors d'un changement d'orientation.

## Modifier la page

- **Énigmes et zones** : modifier les blocs `.enigma-item` dans le HTML.
- **Forme de la grille / numérotation** : modifier `gridStructure` et `wordStarts` dans le script.
- **Mot mystère** : ajuster la liste de positions dans `ismotsseecretCell()`.
- **Charte graphique** : couleurs et animations dans la balise `<style>`.
- **Formulaire de participation** : mettre à jour le lien dans la section « Instructions ».

## Publication

Le fichier sera hébergé sur le serveur d'AnimEst. Le Qr Code avec le lien sera disponible à l'accueil et sur des fiches résumant le jeu un peu partout dans la convention.

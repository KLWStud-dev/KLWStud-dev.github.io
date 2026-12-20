# Pas Fini, la page des jeux

En ligne : https://klwstud-dev.github.io/

## Ajouter un jeu

1. Crée un dossier à la racine, par exemple `garden-panic`. Son nom devient l'adresse du jeu : `klwstud-dev.github.io/garden-panic/`.
2. Mets le jeu dedans. La page de départ doit s'appeler `index.html`.
3. C'est tout : une ou deux minutes après, le jeu apparaît sur l'accueil.

Pour une belle carte, ajoute dans le dossier une image 16/9 et un fichier `jeu.json` :

```json
{
 "nom": "Garden Panic",
 "date": "2027-01-15",
 "image": "image.jpg",
 "joueurs": "1-4",
 "support": "PC",
 "texte": { "en": "One short sentence.", "fr": "Une phrase courte." }
}
```

Le jeu avec la date la plus récente passe en grand, en premier.

Pour un jeu qui a son propre dépôt (comme Déblai), crée un dossier avec seulement `jeu.json` et l'image, et ajoute `"lien": "/nom-du-depot/"`.

GitHub refuse les fichiers de plus de 100 Mo.

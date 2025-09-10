# Landing Page
Landing page de Mauria

## Technologies utilisées

- Next.js `v14.0.2`
- Tailwind CSS
- TypeScript `v5.5.2`
- Docker

## Structure du projet

Nous avons séparé le projet en plusieurs dossiers :
- `app` : contient le code de l'application
- `components` : contient les composants réutilisables dans l'application
- `hooks` : contient les hooks réutilisables dans l'application
- `theme` : contient le CSS, les assets et les polices

## SVG

### Bibliothèque d’icônes

Nous utilisons le pack d'icônes [Iconly Pro](https://iconly.pro/). Celles-ci sont payantes. Vous pouvez contacter [Louis Lecouturier](https://discordapp.com/users/louistiti_) pour avoir les icônes de ce pack.
Il est préférable d'utiliser les icônes de ce pack pour garder une cohérence de design sur le site et l'application Mauria.

### Utilisation dans le code
Nous utilisons la bibliothèque [@svgr/cli](https://react-svgr.com/) pour transformer les **SVG** en **composants React**.
Pour exporter une icône `.svg` en un composant React, il faut :

1. Mettre votre fichier SVG dans le dossier `src/theme/assets/icons/svg`
2. Exécuter la commande suivante : 
    > pnpm svgr
3. Votre icône est alors exportée dans le dossier `src/theme/assets/icons/svg` et utilisable dans votre code :
    ```tsx 
   import { IconName } from "@icons";
   // ...
   <IconName className={"some tailwind classnames"}/>
   ```
> ### La commande `pnpm svgr` modifie également les choses suivantes sur le fichier :
> - Retire les dimensions (attributs `width` et `height` du svg)
> - Remplace la couleur `#000` par `currentColor`, pour changer la couleur de l'icône, passer par la classe `text-votreCouleur` (ex: `text-red-500`)
> - Remplace la `viewBox` égale à `0 0 24 25` par `0 0 24 24`, cela est dû à certaines incohérences dans les svg d'[Iconly Pro](https://iconly.pro/)

## Installation

### Prérequis

- Node.js `v20+`
- pnpm
- TypeScript `v5+`

### Installation

1. Cloner le repo
2. Se placer dans le dossier du projet : `cd app`
3. Installer les dépendances : `pnpm i`
4. Lancer le projet : `pnpm dev`
5. Le projet est accessible à l'adresse suivante : `http://localhost:3000`


## Déploiement
Nous utilisons GitHub Actions pour déployer le projet sur notre serveur. 
Le déploiement est automatique à chaque push/pull request sur la branche `main`.


## Contribution

Pour contribuer au projet, il faut faire un fork du repo à partir de la branche `main`.
Une fois votre fork créé, vous pouvez travailler dessus.
Pour proposer vos changements, vous devez faire une pull request sur la branche `main` du repo principal.

Si votre contribution est acceptée, elle sera déployée automatiquement ! 🤩

## Licence
Ce projet est sous licence GNU GPL v3. Pour plus d'informations, voir le fichier `LICENSE` à la racine du projet.

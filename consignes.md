---
tags:
  - btech
  - btech-web-dev
  - btech-web-dev-51-lil
  - exercise
date: 2026-12-03
---

# Projet solo final

Pendant quatre jours, vous créez **seul** un site complet, **de zéro**. Le cinquième jour, vous le présentez à un jury, et au reste du groupe.

C'est le moment de montrer **tout ce que vous savez faire**, et surtout ... que vous savez l'**expliquer** !

> ⚠️ Avant de coder quoi que ce soit, lisez ces consignes en entier. Mal partir, c'est difficilement bien arriver.

## Le socle obligatoire

C'est la checklist de votre projet : chaque point **doit** être présent.

- [ ] **3 pages** minimum, avec une **navigation commune** (le même menu sur chaque page)
- [ ] une **arborescence propre** : un dossier `css/`, un dossier `img/`, des fichiers bien nommés
- [ ] du **HTML sémantique** (`header`, `nav`, `main`, `footer`, ...), et un `alt` sur chaque image
- [ ] du CSS **externe** uniquement, avec des **classes** bien nommées, et **sans répétition** d'un fichier à l'autre
- [ ] **Flexbox** pour l'en-tête et le pied de page, **et** sur au moins **2** autres zones **différentes** du site
- [ ] au moins **1 composant** réutilisé (un bouton, une carte, ...), avec sa base et ses variantes si besoin
- [ ] un site **responsive** : une version ordinateur et une version mobile (au moins **1** point de rupture)
- [ ] des couleurs **accessibles** : un contraste de niveau **AAA** pour **tous** les textes

```
projet-solo-prenom/
├── index.html
├── page-2.html          (choisissez des noms clairs !)
├── page-3.html
├── css/
│   └── style.css
├── img/
│   └── ...
└── maquettes/
    └── ...
```

> ℹ️ La charte des exercices (jour 11) peut vous servir de modèle pour vos espacements et vos tailles de texte.

### Quelques précisions

**Le CSS**, deux options :

1. Un seul fichier suffit, à condition qu'il soit propre et bien organisé (notamment avec des commentaires).
2. En utiliser plusieurs, à condition qu'une même règle ne soit **jamais écrite deux fois**. Par exemple, un fichier `commun.css` (les styles partagés par toutes les pages) et un fichier `menu.css`, liés tous les deux dans chaque page :
   ```html
   <link rel="stylesheet" href="css/commun.css" />
   <link rel="stylesheet" href="css/menu.css" />
   ```

**Flexbox** :

- L'**en-tête** et le **pied de page** sont **obligatoirement** organisés avec Flexbox.
- **En plus**, au moins **deux autres mises en page différentes**, sur l'ensemble du site. Par exemple :
  - une rangée de cartes, ou une mosaïque (`flex-wrap`) ;
  - une page en deux colonnes : le contenu, et une barre latérale ;
  - une image à côté de son texte ;
  - une liste de tarifs, d'horaires, de membres d'une équipe, ...

L'en-tête et le pied de page ne comptent **pas** dans ces deux mises en page. Et une même mise en page, répétée sur plusieurs pages, ne compte qu'**une seule fois**.

**Le responsive** : vous avez le choix de l'approche (desktop-first ou mobile-first).

**Les couleurs** : vérifiez chaque association "texte + fond" dans l'inspecteur (jour 12) : un contraste de **7** pour le texte normal, de **4.5** pour les grands textes (de `24px` et plus). Pour gagner du temps, choisissez une palette dans `palettes.md` : ses associations sont déjà vérifiées !

## Les bonus

Les bonus ne sont accessibles **qu'une fois votre socle validé par le formateur**. Un socle complet vaut mieux qu'un site "presque fini" avec des bonus.

Quelques idées : une page en plus, un formulaire, des transitions, CSS Grid, la mise en ligne, ...

> ℹ️ Ces notions n'ont pas toutes été vues en cours : il faudra chercher sur [MDN Web Docs](https://developer.mozilla.org/fr/).

## Sujet et maquette

Choisissez ensuite un thème (ex. le sport), puis un type de site web (ex. un magasin en ligne) et enfin le public visé (ex. les enfants) : vous avez votre sujet (ex. un magasin en ligne de sport pour enfants) !

Vous devrez ensuite préparer des maquettes à faire valider au formateur **avant** de commencer à coder !

> ⚠️ **Le formateur a le dernier mot.**
>
> Selon votre niveau et votre projet, il peut vous orienter vers un autre point de départ. Ce n'est pas une punition : son rôle est de vous aider à **réussir** votre projet.

## Le calendrier

Chaque jour a son **objectif** : un résultat à atteindre **avant la fin de la journée**.

| Jour    | Au programme                                                                           | L'objectif du jour                  |
| ------- | -------------------------------------------------------------------------------------- | ----------------------------------- |
| Jour 13 | Lancement, maquette, arborescence, pages vides avec juste leurs liens, dépôt GitHub    | **Le projet est en place**          |
| Jour 14 | Structure HTML de toutes les pages, contenu (placeholders), styles globaux, composants | **Tout le contenu est en place**    |
| Jour 15 | Flexbox et responsive                                                                  | **Le site tient sur mobile**        |
| Jour 16 | Finitions, validation W3C, nettoyage du code, dernier dépôt Github                     | **Le site est rendu, à 16h00 pile** |
| Jour 17 | Matin : préparation et répétition ; Après-midi : soutenance                            |                                     |

> 💡 En retard sur un objectif ? Revenez au socle, et laissez les bonus de côté.

> ℹ️ **La validation W3C** : copiez votre HTML dans [le validateur du W3C](https://validator.w3.org/#validate_by_input), puis corrigez les erreurs qu'il signale, une par une.

## Le rituel de fin de journée

**Chaque jour, de 16h00 à 16h30**, trois choses à faire, dans l'ordre :

1. **Relecture avec votre binôme** (choisi par le formateur, pour tout le projet)
   - chacun montre son site à l'autre, et où il en est de son objectif du jour ;
   - chacun relit le site de l'autre, avec la checklist du socle ;
   - chacun donne **un point fort** et **un point à améliorer**.
2. **Dépôt sur GitHub** : votre travail du jour, avec un message explicite.
3. **Bilan sur Discord**, à envoyer au formateur :

   ```
   Aujourd'hui, j'ai fait ...
   Demain, je fais ...
   Je bloque sur ...
   Mon binôme m'a conseillé ...
   ```

> ⚠️ Le **jour du rendu**, pas de rituel : seulement un dépôt à **midi**, puis le dernier à **16h00 pile**.

Votre binôme ne code **jamais** à votre place, et vous non plus : vous relisez, vous conseillez. Relire le code d'un autre, c'est aussi apprendre : on découvre d'autres solutions, et on repère plus facilement ses propres erreurs !

> ⚠️ Ce rituel **n'est pas facultatif**. Le formateur le vérifie **chaque jour**, et votre **implication** fait partie du bilan de fin de session, pas seulement le résultat. En cas de soucis, le formateur prendra un moment avec vous, pour comprendre ce qui se passe.

## GitHub

### Le jour du lancement

1. Créez un dépôt **privé**, nommé `projet-solo-prenom` (avec votre prénom).
2. Ajoutez le formateur comme **collaborateur** : dans le dépôt, onglet **"Settings"**, puis **"Collaborators"**.

### Chaque jour

Un dépôt est **obligatoire** le soir (pendant le rituel), et **conseillé** le midi. Le message ("commit") dit **ce que vous avez fait** :

| ❌ À éviter | ✅ Explicite                                    |
| ----------- | ----------------------------------------------- |
| `update`    | `ajout de la page contact`                      |
| `modif`     | `menu responsive sur mobile`                    |
| `fichiers`  | `composant carte utilisé sur la page d'accueil` |

### Le rendu : jeudi 10, 16h00 pile

Le formateur récupère votre dépôt **tel qu'il était à 16h00**. Chaque dépôt sur GitHub est daté à la seconde près : ce qui est déposé après 16h00 n'est **pas** pris en compte.

> ℹ️ **La mise en ligne est facultative** : il faut passer le dépôt en public, puis activer GitHub Pages. C'est possible après la soutenance, ou en bonus, avant 16h00.

## Un projet "fait main"

Ce projet montre **ce que vous avez appris**. Tout le code doit donc être écrit **par vous**.

| ✅ Permis                                                                                                                                                | ❌ Interdit                             |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Les cours, les exercices et leurs solutions, **réécrits** et compris                                                                                     | Copier-coller du code trouvé en ligne   |
| MDN (ou un site du même genre : W3Schools, freeCodeCamp, ...), pour comprendre une propriété                                                             | Du code **généré par une IA**           |
| Un exemple de MDN (ou d'un site du même genre), **adapté** à votre site, **sans** les parties inutiles, et que vous pouvez expliquer **ligne par ligne** | Du code écrit par **quelqu'un d'autre** |
| Demander une explication à votre binôme ou au formateur                                                                                                  |                                         |

> ⛔ **L'IA est interdite pendant tout le projet**, même pour expliquer un message d'erreur ou une notion. Cela comprend les fonctions d'IA de VS Code (désactivées ensemble au lancement), et les réponses générées par l'IA en haut des moteurs de recherche. Vous avez vos cours, vos camarades et le formateur : demandez-leur !

**Si du code n'est pas le vôtre** :

- la partie concernée ne compte **pas** dans le socle (ni dans les bonus) ;
- si **l'essentiel** du projet n'est pas de vous, vous ne présentez pas votre site en soutenance, et c'est noté dans votre bilan.

### Vérifications techniques

**Durant le projet**, le formateur peut venir vous retrouver **seul à seul**, pendant quelques minutes, pour vous demander un petit changement en direct (et temporaire) dans votre code, à faire devant lui. Ce n'est pas un piège : c'est même simple, **si** vous connaissez votre code ...

## La soutenance

Le jury n'est pas tojours composé que de développeurs : il regarde si votre site est **clair**, **agréable**, **facile à utiliser**, et si **vous** êtes clair en le présentant. Parlez-lui comme à un client !

## Les pièges à éviter

- **Le projet trop ambitieux** : 3 pages bien faites valent mieux que 6 pages à moitié faites. Vous avez une idée en plus ? Notez-la pour les bonus.
- **Le design avant la structure** : on ne choisit pas les couleurs d'une page qui n'existe pas encore. D'abord le HTML, ensuite le CSS.
- **Le manque de contenu** : un site sans textes ni images est difficile à mettre en page. Préparez votre contenu **tôt**, même provisoire (placeholders).
- **Les détails avant l'essentiel** : une heure sur une bordure ou une couleur, c'est une heure de moins pour le socle. Le socle d'abord, puis les finitions.

## Quand vous bloquez

1. Relisez vos cours, et cherchez sur [MDN Web Docs](https://developer.mozilla.org/fr/).
2. Demandez à votre binôme de relecture.
3. Après 15 minutes maximum : appelez le formateur.

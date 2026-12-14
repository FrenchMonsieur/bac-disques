# Bac à disques – Bac de vinyles virtuel

Page web qui imite un bac de vinyles chez un disquaire : 40 albums classés en 4 styles, à filtrer avec un menu, animés avec **GSAP** et son module **Flip**.
Projet personnel de mon portfolio de BTS SIO option SLAM (septembre 2026).

**Site en ligne :** https://bac-disque.netlify.app/

## Fonctionnalités

- Grille de 40 albums (pochette, titre, artiste, pastille de style)
- 4 styles avec leur couleur : hip-hop, rock, RnB, métal
- Animation d'arrivée : chaque style entre par un côté différent en tournant
- Filtre par style avec un menu déroulant
- Animation du filtre : les cartes glissent vers leur nouvelle place, partent ou reviennent une par une
- Affichage adapté au mobile (2 colonnes)

## Technologies

| Technologie | Rôle |
| --- | --- |
| HTML / CSS | Structure, thème sombre, grille adaptative |
| JavaScript (sans framework) | Gestion du menu et du tri |
| GSAP + Flip | Animations |
| Netlify | Hébergement, relié à GitHub : le site se met à jour à chaque `git push` |

## Fonctionnement

1. On choisit un style dans le menu.
2. `Flip.getState` mémorise la position de chaque carte.
3. La classe `cache` est ajoutée aux cartes des autres styles : la grille se réorganise.
4. `Flip.from` anime chaque carte de son ancienne place vers la nouvelle. Les cartes qui partent tombent et s'effacent, celles qui reviennent descendent du haut.

Fichiers :

- `index.html` : la page et les 40 cartes
- `css/style.css` : le style (couleurs par genre dans des variables CSS)
- `js/trie.js` : les animations d'entrée et le filtre
- `libs/` : la bibliothèque GSAP (seuls `gsap.min.js` et `Flip.min.js` sont utilisés)

## Lancer le projet en local

Aucune installation : cloner le dépôt et ouvrir `index.html` dans un navigateur.

```bash
git clone https://github.com/FrenchMonsieur/bac-disques.git
```

## Pistes d'amélioration

- Remplacer les images aléatoires par de vraies pochettes
- Respecter le réglage « réduire les animations » (`prefers-reduced-motion`)
- Ne garder que les deux fichiers GSAP utiles dans `libs/`
- Générer les cartes depuis un tableau JavaScript ou un fichier JSON

---

Auteur : Bou – [Portfolio](https://boundy-portfolio.netlify.app/) · [GitHub](https://github.com/FrenchMonsieur)

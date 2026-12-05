<div align="center">

<img src="public/favicon.svg" width="96" alt="Logo Motif">

# Motif

**Choisis la direction artistique de ton projet sur des aperçus réels, et donne-la à Claude Code en un seul fichier.**

Motif fait choisir, pour chaque élément d'interface, parmi des variantes rendues en vrai avec ta
palette, ta typographie et ta forme. On ne compose pas de pages : on définit le style. À la fin,
Motif écrit un `DESIGN.md` que Claude Code suit pour construire chaque écran.

![React 18 + TypeScript](https://img.shields.io/badge/interface-React%2018%20%2B%20TypeScript-c8f04a)
![Vite](https://img.shields.io/badge/outil-Vite%206-646cff)
![100 % statique](https://img.shields.io/badge/h%C3%A9bergement-100%20%25%20statique-5fa04e)
![DESIGN.md](https://img.shields.io/badge/export-DESIGN.md%20pour%20Claude%20Code-d97757)

[Fonctionnalités](#fonctionnalités) · [Architecture](#architecture) · [Développer](#développer) ·
[Déployer](#déployer-sur-coolify)

<br>

<img src="docs/images/kits.jpg" alt="Page « Kits de départ » de Motif" width="900">

</div>

---

## Pourquoi Motif

Décrire une direction artistique avec des mots à un agent de code donne rarement ce qu'on avait en
tête. Motif renverse l'ordre : on choisit à l'œil, puis l'outil écrit les règles.

- **Choisir sur pièce.** Chaque variante est un vrai composant, rendu avec tes choix de couleur, de
  typographie et de forme, en clair comme en sombre.
- **Contraste vérifié.** Les 18 palettes passent le contraste AA en clair et en sombre. Une palette
  créée à partir de ta couleur de marque est vérifiée de la même façon, et l'accent est ajusté en
  sombre s'il le faut.
- **Cohérence mesurée.** Chaque variante est décrite par sa forme, son relief et son énergie ; un
  score signale celles qui détonnent avec le reste de ton style.
- **Un seul fichier.** Le `DESIGN.md` exporté (en anglais) contient la mise en place selon la stack,
  l'ADN du style, les jetons, les composants choisis avec leurs règles, l'accessibilité, une
  « definition of done », et en annexe `tokens.css` et `components.css`.

## Fonctionnalités

| | |
|---|---|
| **Kits de départ** | 16 styles complets (Atelier SaaS, Presse, Brutaliste, Terminal, Suisse…) : palette, typographie, forme et une variante par famille. Un clic pour l'appliquer, puis tout s'affine élément par élément. |
| **Couleurs** | 18 palettes prêtes, ou ta propre palette à partir d'une couleur d'accent : fonds, textes, bordures, états et mode sombre sont générés. Quatre teintes de neutres, mode monochrome. |
| **Typographie** | 12 associations de polices (Schibsted Grotesk, Fraunces + Figtree, Plex Mono + Plex Sans…). |
| **Forme** | Arrondis, bordures, relief, densité et mouvement. |
| **Composants** | 249 variantes dans 29 familles : boutons, champs, onglets, modales, tableaux, navbar, hero, tarifs, FAQ, témoignages… CSS et HTML de chaque variante copiables. |
| **Aperçu sur une page** | Tes choix assemblés en vraie page (landing, tableau de bord, connexion) pour juger l'ensemble, pas composant par composant. |
| **Export** | Nom du projet, type de produit et stack (HTML + CSS, Tailwind CSS, React + CSS, Next.js). Aperçu, copie ou téléchargement du `DESIGN.md`. |
| **Au quotidien** | Recherche `⌘ K` (composants, palettes, polices), favoris, thème clair ou sombre, style sauvegardé dans le navigateur. |

<p align="center"><img src="docs/images/couleurs.jpg" alt="Page « Couleurs » de Motif : création d'une palette à partir d'une couleur d'accent" width="900"></p>
<p align="center"><sub>Création d'une palette : aperçu clair et sombre, contraste AA vérifié</sub></p>

## Architecture

Motif est une application React entièrement statique. Le catalogue et le moteur sont en JavaScript
pur (`.mjs`), testables avec Node seul :

```mermaid
flowchart LR
    subgraph APP["Interface · React 18"]
        V["Vues : kits, couleurs, typo, forme, familles"] <--> S[("store.ts, persisté en localStorage")]
        P["preview.ts : aperçus isolés"]
    end
    subgraph LIB["JavaScript pur, testé avec Node"]
        D["Catalogue : 29 familles, 16 kits, thèmes, typos"]
        E["Moteur : contraste, jetons, cohérence"]
        X["Export"]
    end
    D --> P
    E --> P
    S --> E
    S --> X
    D --> X
    X --> O["DESIGN.md, avec tokens.css et components.css en annexe"]
```

- **Le catalogue** (`src/lib/data/`) : une famille par fichier, avec ses variantes, leur CSS et le
  HTML de démonstration. Le contrat d'écriture est dans [`docs/CATALOG.md`](docs/CATALOG.md).
- **Les jetons** : tout style de variante passe par des variables CSS (`var(--accent)`,
  `--r-control`…), jamais par une couleur en dur. C'est ce qui permet d'appliquer n'importe quelle
  palette ou forme à n'importe quelle variante.
- **Les aperçus** : le CSS de chaque variante est isolé sous une classe propre, et ses media queries
  deviennent des container queries pour s'adapter à la taille de l'aperçu. À l'export, ce
  cloisonnement est retiré.

```
src/
  components/         interface React : vues, barre du haut et latérale, dialogues, palette ⌘K
  store.ts            état global, persisté en localStorage
  lib/preview.ts      rendu HTML des démos (isolation, mise à l'échelle, kits)
  lib/data/           familles de composants, kits, thèmes, typographies, forme
  lib/engine/         couleur (contraste AA), jetons, cohérence, export DESIGN.md
test/                 tests du catalogue et du moteur
deploy/               Dockerfile et configuration nginx
```

## Développer

**Prérequis** : [Node.js](https://nodejs.org) 20 ou plus récent.

```bash
git clone https://github.com/IbrahimKo95/Motif.git
cd Motif
npm install
npm run dev            # http://localhost:5173
```

**Tests et vérifications** :

```bash
npm test               # catalogue et moteur, sans navigateur
npx tsc --noEmit
npm run build          # -> dist/
```

## Déployer sur Coolify

Motif est un site statique : aucun serveur applicatif, aucune variable d'environnement.

- **Nixpacks « static »** (recommandé) : install `npm ci`, build `npm run build`, dossier publié
  `/dist`, option SPA activée, port `80`.
- **Dockerfile** : emplacement `/deploy/Dockerfile`, port `80`. Un nginx Alpine sert `dist/` avec
  repli SPA et cache long sur les fichiers hachés.

Détails dans [`docs/DEPLOY.md`](docs/DEPLOY.md). Le style de chaque utilisateur reste dans son
navigateur (`localStorage`) : rien à sauvegarder côté serveur.

## Travailler avec Claude Code

Ouvre le dossier avec `claude` : [`CLAUDE.md`](CLAUDE.md) donne le contexte et les règles du
projet.

- [`docs/CATALOG.md`](docs/CATALOG.md) : le contrat des familles et des variantes, à lire avant de
  toucher au catalogue.
- `.claude/commands/` : `/add-variant`, `/add-family` et `/check` (tests, typage, build et
  captures).
- `scripts/shot.py` : capture d'écran Playwright d'une famille, en clair ou en sombre.

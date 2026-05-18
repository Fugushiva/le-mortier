<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# Animations — Framer Motion imposé

Toute animation dans ce projet **doit** utiliser **Framer Motion** (`motion` / `framer-motion`). Pas de CSS keyframes maison, pas de `react-spring`, pas de GSAP, sauf justification explicite documentée dans le code.

## Cas d'usage couverts
- Transitions de page (Next.js App Router → `motion.div` + `AnimatePresence`).
- Apparition au scroll (`whileInView`, `viewport`).
- Hover/tap interactions (`whileHover`, `whileTap`).
- Animations de liste (stagger via `variants` + `staggerChildren`).
- Modales, drawers, accordéons, menus (entrée/sortie via `AnimatePresence`).
- Animations de chargement, transitions d'état.
- Parallax, effets de scroll (`useScroll`, `useTransform`).
- Drag & drop (`drag`, `dragConstraints`).

## Règles
1. Vérifier la présence de `framer-motion` dans `package.json` (sinon : `npm install framer-motion`).
2. Consulter la documentation officielle à jour avant d'utiliser une API peu familière — l'API évolue régulièrement.
3. Préférer `motion.*` aux composants HTML bruts dès qu'une animation est prévue sur l'élément.
4. Respecter `prefers-reduced-motion` via `useReducedMotion`.
5. Toute animation > 400ms doit être justifiée (perception fluide humaine).
6. Aucun effet "wow" gratuit qui dégrade la performance ou l'accessibilité.
7. Pas de mélange `framer-motion` + `react-spring` sur un même composant.

# Skills — workflow design centré sur impeccable

Toute tâche de design / UI / composant **passe par le skill `impeccable`**. Il porte l'identité du projet via `PRODUCT.md` et `DESIGN.md` et garantit cohérence + qualité sur la durée.

## Bootstrap obligatoire

Avant tout travail de design, vérifier que `PRODUCT.md` et `DESIGN.md` existent à la racine du projet.
- `PRODUCT.md` manquant ou < 200 chars → exécuter `/impeccable teach`
- `DESIGN.md` manquant → exécuter `/impeccable document` (analyse le code existant)

## Commandes principales par cas d'usage

| Cas | Commande |
|-----|----------|
| Construire une nouvelle section / page | `/impeccable craft [section]` |
| Planifier l'UX avant de coder | `/impeccable shape [section]` |
| Critiquer une UI existante | `/impeccable critique [target]` |
| Audit technique (a11y, perf, responsive) | `/impeccable audit [target]` |
| Finition avant ship | `/impeccable polish [target]` |
| Ajouter motion (via Framer Motion) | `/impeccable animate [target]` |
| Améliorer typographie / hiérarchie | `/impeccable typeset [target]` |
| Renforcer couleur | `/impeccable colorize [target]` |
| Adapter responsive multi-écrans | `/impeccable adapt [target]` |
| Distiller / simplifier une UI surchargée | `/impeccable distill [target]` |
| Production-ready (errors, edge cases) | `/impeccable harden [target]` |
| Variantes visuelles en browser | `/impeccable live` |

Liste complète : invoquer `/impeccable` sans argument.

## Règles non négociables (impeccable shared design laws)

- Couleurs en **OKLCH**, jamais `#000` ou `#fff` ; neutres teintés vers la couleur de marque (chroma 0.005–0.01)
- Pas de **gradient text**, pas de **side-stripe borders**, pas de **glassmorphism décoratif**
- Pas d'**em dash** dans la copy (`—` interdit, utiliser virgule / deux-points / parenthèses)
- **Cards** = solution paresseuse, à éviter par défaut ; jamais de cards imbriquées
- **Match implementation complexity to aesthetic vision** : minimalisme → précision, maximalisme → élaboration

## Autres outils (non gérés par impeccable)

- **Docs framework** (Next.js 16, Tailwind v4, Framer Motion API) → MCP `context7`
- **Inspiration data-driven ponctuelle** (palette, typo, checklist UX) → `ui-ux-pro-max`, à appeler manuellement quand utile
- **Navigation code + mémoire persistante** → MCP `token-savior` (déjà global)

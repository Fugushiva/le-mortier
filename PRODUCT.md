# PRODUCT.md — Le Mortier

## Register

**brand** — design IS product. Le site est l'identité.

## Product Purpose

Site vitrine d'une table méditerranéenne haut de gamme tenue par un chef voyageur. Pas un outil de réservation : une extension de l'expérience du restaurant, un carnet de bord qui donne envie de franchir la porte. Objectif unique : convertir un visiteur curieux en client qui se déplace et consulte le menu.

**Note projet** : vitrine fictive destinée à servir de démonstration commerciale auprès de restaurateurs prospects. Doit donc être transposable (ville/pays anonymisés, brand kit reproductible sur d'autres établissements).

## Users

### Persona principal — Le voyageur curieux

Touriste ou résident de passage, 30-55 ans, passionné de cuisine et de découverte. Cherche une expérience qui sort du circuit balisé. Lit, voyage, suit des récits de chefs. Décide en mobile, dans la rue, entre deux visites. Refuse les pièges à touristes et les cartes plastifiées.

### Persona secondaire — Le restaurateur prospect (B2B démo)

Restaurateur qui visite la démo. Doit comprendre en 10 secondes que le site sait raconter, vendre une ambiance, et qu'il pourrait être adapté à son propre établissement.

### Action #1

Voir le menu et venir au restaurant (itinéraire, horaires). Pas de réservation en ligne : la table se mérite, on passe la porte.

## Brand

### Concept central — The Nomad Soul

Le Mortier est la table d'un chef baroudeur qui a longé les côtes méditerranéennes (Cyclades, Pouilles, Burano, Sicile, Crète) et poussé jusqu'aux temples de Bali. Le restaurant condense ces escales dans une cuisine méditerranéenne élargie, racontée comme un carnet de voyage.

Le site est ce carnet. Pas un menu en ligne. Un récit.

### Chef

**Elio Marenghi.** Origine italo-grecque, formé entre Naples et Athènes, dix ans à courir les ports. Le Mortier est son retour à terre.

### Trois mots

Chaleureux. Réconfortant. Incontournable.

### Positionnement prix

Table chef voyageur, 54-80 € le couvert. Pas de mention de prix en hero. Information disponible, jamais mise en avant.

### Direction aesthetic — Mediterranean Nomad Chronicle

Carnet de voyage éditorial, photographique, narratif. Le site se lit comme on tourne les pages d'un journal de bord taché de sel.

- **Palette** : terracotta brûlée, turquoise égéen profond, sable chaud, craie blanche cassée, bleu nuit Burano. OKLCH only. Neutres tintés vers terracotta.
- **Color strategy** : Committed. Une couleur saturée (turquoise égéen ou terracotta selon section) porte 30-60% de la surface.
- **Typographie** : serif éditorial déliée pour les titres (style carnet, légèrement old-style), sans humaniste pour le corps. Hiérarchie agressive, ratio ≥ 1.33.
- **Layout** : scrollytelling, photo plein cadre, marges asymétriques façon magazine, ruptures de rythme. Cards bannies sauf nécessité forte.
- **Motion** : Framer Motion uniquement. Parallax doux (vague, sable qui dérive), transitions latérales évoquant le tournage de page, stagger sur entrées. Respect strict de `prefers-reduced-motion`.
- **Matière** : grain photographique, texture papier subtile, jamais glassmorphism, jamais gradient text.

### Theme

**Light**, dominante sable chaud + craie blanche cassée. Scène physique : voyageur consulte le site à midi sur la terrasse d'un bistrot, lumière directe, écran qui doit rester lisible au soleil. Pas de dark mode : le carnet se lit le jour.

## Tone

- Vouvoiement systématique.
- Voix narrative à la première personne (Elio) ou troisième proche (le carnet du Mortier). Décision section par section, jamais mélange dans un même bloc.
- Registre éditorial-baroudeur : phrases courtes, image concrète, sensorielle (odeurs, lumière, bruit). Pas de jargon gastro, pas de superlatifs creux. Les mots "incontournable" et "exceptionnel" sont interdits dans la copy : on les montre, on ne les dit pas.
- Pas d'emoji. Pas d'em dash (`—` interdit, virgule / deux-points / parenthèses à la place). Pas de tutoiement.
- Capacité à laisser le silence : un titre court vaut mieux qu'un paragraphe.

**Anti-tone** : institutionnel ("notre établissement vous accueille"), marketing influenceur, chef-étoilé compassé, copy générée IA non éditée.

## Anti-references

### Esthétiques interdites (reflex-reject)

- Taverne grecque cliché : lettrage faux-grec, colonnes, drapeau bleu et blanc.
- Trattoria italienne cliché : nappe vichy rouge et blanc, parchemin, "mamma".
- Farm-to-table sépia rustique américain.
- SaaS-cream landing : background blanc cassé générique, sans-serif neutre, cards arrondies identiques.
- Glassmorphism luxe (hôtel cinq étoiles qui abuse des blurs).
- Hero-metric template (grand chiffre, petit label, gradient accent).
- Dashboard sombre tech-bro.
- Crypto-neon, brutalism tech-bro, editorial-magazine déjà saturé.

### Comportements interdits

- "Découvrez notre carte" / "Réservez maintenant" comme CTA.
- Section "Notre histoire" générique.
- Témoignages clients placardés.
- Prix affichés en hero.
- Stock photos. Photographie cohérente (vraie ou IA contrôlée et retouchée), traitée uniformément.
- Carrousels automatiques, musique d'ambiance auto-play, popups newsletter agressifs.
- PDF du menu téléchargeable. Menu intégré, lisible en HTML, partageable par lien direct.

## Strategic principles

1. **Le site est un récit, pas une fiche.** Chaque section avance l'histoire. Bloc qui n'avance rien : dégage.
2. **Mobile-first sans concession.** 80% du trafic attendu en mobile. Le desktop amplifie, n'est pas la cible primaire.
3. **Multilingue FR/EN dès la v1.** Architecture i18n native (next-intl ou équivalent App Router), jamais un patch.
4. **Transposable.** Site réutilisable pour d'autres restaurateurs prospects : tokens et composants pensés brand-kit, contenu remplaçable sans casser le design.
5. **Performance = ambiance.** Image haute qualité oui, Lighthouse mobile ≥ 90. Lazy loading systématique, AVIF/WebP, motion GPU-only (`transform` / `opacity`).
6. **Accessibilité non négociable.** WCAG AA minimum. Contrastes vérifiés sur la palette terracotta/turquoise. `prefers-reduced-motion` respecté via `useReducedMotion`.
7. **Le menu se voit, ne se télécharge pas.** Pas de PDF.
8. **L'expérience prime sur la conversion mesurable.** Pas d'analytics intrusif, pas de pop-up cookies surchargée. La conversion est : le visiteur se déplace.

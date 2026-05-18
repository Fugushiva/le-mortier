---
name: Le Mortier
description: Carnet de voyage éditorial pour une table méditerranéenne nomade
colors:
  terracotta-burnt: "oklch(0.55 0.14 35)"
  terracotta-deep: "oklch(0.42 0.13 32)"
  aegean-deep: "oklch(0.45 0.10 210)"
  aegean-shallow: "oklch(0.62 0.09 205)"
  burano-night: "oklch(0.25 0.08 245)"
  warm-sand: "oklch(0.88 0.05 75)"
  warm-sand-shadow: "oklch(0.80 0.05 72)"
  chalk-bone: "oklch(0.96 0.012 50)"
  ink-stone: "oklch(0.22 0.02 50)"
  ink-mute: "oklch(0.42 0.018 50)"
  rule-line: "oklch(0.78 0.022 55)"
typography:
  display:
    fontFamily: "Fraunces, 'EB Garamond', Georgia, serif"
    fontSize: "clamp(2.5rem, 6vw, 5rem)"
    fontWeight: 300
    lineHeight: 1.02
    letterSpacing: "-0.015em"
    fontVariation: "'opsz' 144, 'SOFT' 50"
  headline:
    fontFamily: "Fraunces, 'EB Garamond', Georgia, serif"
    fontSize: "clamp(1.75rem, 3.5vw, 2.75rem)"
    fontWeight: 350
    lineHeight: 1.12
    letterSpacing: "-0.01em"
    fontVariation: "'opsz' 96, 'SOFT' 40"
  title:
    fontFamily: "Fraunces, 'EB Garamond', Georgia, serif"
    fontSize: "clamp(1.25rem, 2vw, 1.5rem)"
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: "normal"
  body:
    fontFamily: "'DM Sans', 'Source Sans 3', system-ui, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: "0.005em"
  label:
    fontFamily: "'DM Sans', 'Source Sans 3', system-ui, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: "0.12em"
rounded:
  none: "0"
  sm: "2px"
  md: "4px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "32px"
  xl: "64px"
  2xl: "128px"
  3xl: "192px"
components:
  button-primary:
    backgroundColor: "{colors.terracotta-burnt}"
    textColor: "{colors.chalk-bone}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "18px 32px"
  button-primary-hover:
    backgroundColor: "{colors.terracotta-deep}"
    textColor: "{colors.chalk-bone}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink-stone}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "16px 0"
  link-editorial:
    textColor: "{colors.ink-stone}"
    typography: "{typography.body}"
---

<!-- SEED: scaffold issu de PRODUCT.md. Re-run `/impeccable document` une fois 3+ sections implémentées pour capturer les composants réels et les tonal ramps. -->

# Design System: Le Mortier

## 1. Overview

**Creative North Star: "Mediterranean Nomad Chronicle"**

Le site est le carnet de bord d'un chef baroudeur qui a longé les ports égéens, les Pouilles, Burano, la Crète, puis Bali. Pas une vitrine de restaurant : un récit photographique tenu à la première personne, qu'on tourne comme on tourne une page collée de sel. La lecture se fait au soleil de midi, en mobile, dans la rue. Tout choix visuel doit servir cette scène : lisibilité plein soleil, photographie qui respire, typographie qui ralentit le lecteur, motion qui évoque le tournage de page plutôt que la transition d'app.

Le système rejette frontalement le taverne grec cliché (lettrage faux-grec, drapeaux bleu et blanc), la trattoria nappée vichy, le farm-to-table sépia, et toute la famille SaaS-cream (background blanc cassé générique, sans-serif neutre, cards arrondies identiques). Refuse aussi le hero-metric template, le glassmorphism luxe hôtelier, le dashboard sombre tech-bro. La référence à imiter n'est pas un site de restaurant : c'est un magazine éditorial sur le voyage, un carnet relié main, une revue gastronomique au papier mat.

**Key Characteristics:**
- Palette committed : une couleur saturée (turquoise égéen ou terracotta brûlée) porte 30 à 60% de la surface d'une section donnée.
- Hiérarchie typographique agressive, ratio 1.333, serif éditorial italien old-style en display.
- Layout asymétrique magazine, marges décalées section par section, jamais centré bête.
- Photographie plein cadre traitée uniformément, grain léger, jamais stock photo.
- Motion choreographed mais sobre, Framer Motion uniquement, parallax GPU-only, respect strict de `prefers-reduced-motion`.
- Light theme exclusif, dominante sable chaud sur craie. Pas de dark mode.

## 2. Colors: The Carnet Palette

Palette construite pour la lumière directe (lisibilité midi terrasse) et pour évoquer les escales : terre brûlée des Pouilles, eaux profondes de la mer Égée, sable chaud des plages, papier vieilli du carnet, nuit pigmentée de Burano. Toutes les couleurs sont déclarées en OKLCH, doctrine projet. Les neutres sont teintés vers la terracotta (chroma 0.01 à 0.02) pour éviter le gris générique.

### Primary
- **Terracotta Burnt** (`oklch(0.55 0.14 35)`) : accent narratif principal. Utilisé sur les titres de chapitre, les liens éditoriaux survolés, les ornements de section (filets, capitales ornées, numéros d'escale). Jamais en aplat couvrant plus de 30% d'un viewport mobile.
- **Terracotta Deep** (`oklch(0.42 0.13 32)`) : hover et active de Terracotta Burnt. Lit la surface, sans saturation supplémentaire.

### Secondary
- **Aegean Deep** (`oklch(0.45 0.10 210)`) : turquoise égéen profond. Fond saturé de la section Escales et de la séquence Chef. Quand il prend la surface, il la prend en entier : pas de bandeau, pas de demi-mesure.
- **Aegean Shallow** (`oklch(0.62 0.09 205)`) : variante claire pour micro-interactions (focus rings, accents in-text), jamais en grande surface.

### Tertiary
- **Burano Night** (`oklch(0.25 0.08 245)`) : bleu nuit pigmenté de Burano. Réservé au footer, à la section Visite (horaires, adresse, geo), et aux états nocturnes (badge "fermé ce soir"). Évoque la nuit, jamais le tech-bro.

### Neutral
- **Warm Sand** (`oklch(0.88 0.05 75)`) : fond principal du carnet. Sable chaud sous le soleil. Évite le `#fff` cassé générique des landings SaaS.
- **Warm Sand Shadow** (`oklch(0.80 0.05 72)`) : sous-fond pour zones plus denses (citations en retrait, table des matières), différenciation tonale plutôt que par bordure.
- **Chalk Bone** (`oklch(0.96 0.012 50)`) : zone respiration maximale (hero, ouvertures de chapitre). Légèrement teintée terracotta, jamais pur.
- **Ink Stone** (`oklch(0.22 0.02 50)`) : couleur de texte primaire. Encre sombre teintée terre, pas un noir froid.
- **Ink Mute** (`oklch(0.42 0.018 50)`) : texte secondaire, légendes, métadonnées (date d'escale, source d'un ingrédient).
- **Rule Line** (`oklch(0.78 0.022 55)`) : filets séparateurs typographiques, jamais plus de 1px.

### Named Rules

**The Saturated Surface Rule.** Une section qui prend une couleur secondaire (Aegean Deep ou Burano Night) la prend pleine page, edge to edge, 30 à 60% de la hauteur du viewport. Pas de bandeau décoratif. La couleur est le décor, pas l'accent.

**The Tinted Neutral Rule.** Aucun gris pur. Tout neutre porte une trace de terre (chroma 0.012 à 0.022 vers hue 50 à 75). Si vous vous surprenez à taper un hex en `#fafafa`, vous avez perdu.

**The Contrast Audit Rule.** Tout texte body sur fond saturé doit être vérifié à 4.5:1 minimum. Terracotta Burnt sur Chalk Bone passe seulement à 4.3:1 : interdit pour body, autorisé uniquement pour large display (titres ≥ 28px gras 400+).

## 3. Typography: Editorial Carnet

**Display Font:** Fraunces (variable, axes `opsz` et `SOFT`, fallback EB Garamond, Georgia)
**Body Font:** DM Sans (variable, fallback Source Sans 3, system-ui)
**Label Font:** DM Sans en majuscules letter-spaced (pas de famille tierce)

**Character:** Fraunces porte le carnet : serif transitionnelle légèrement old-style, italiques plumeux, axe `SOFT` poussé à 40 à 50 pour adoucir les empattements et évoquer la presse typographique italienne du XIXe. DM Sans en body assure la lisibilité plein soleil sur mobile, humaniste sans être chaleureux à l'excès, neutre sans tomber dans le système-stack. Pairing volontairement contrasté : la voix narrative parle en serif chaude, la voix utilitaire (label, horaires, allergènes) parle en sans neutre.

### Hierarchie

- **Display** (Fraunces 300, clamp(2.5rem, 6vw, 5rem), line-height 1.02, tracking -0.015em) : ouverture d'escale, hero, titre de chapitre. Une seule occurrence par page maximum. Toujours flanqué d'un blanc vertical de 2xl.
- **Headline** (Fraunces 350, clamp(1.75rem, 3.5vw, 2.75rem), line-height 1.12, tracking -0.01em) : titres de section secondaire (un plat, une escale particulière, une signature du chef).
- **Title** (Fraunces 400, clamp(1.25rem, 2vw, 1.5rem), line-height 1.25) : sous-titres dans le menu, intertitres d'un récit long, dénomination d'un ingrédient mis en avant.
- **Body** (DM Sans 400, 17px, line-height 1.65, max 68ch) : tout corps de texte narratif. 17px plutôt que 16 pour donner du souffle au mode lecture mobile soleil.
- **Label** (DM Sans 500, 13px, tracking 0.12em, UPPERCASE) : métadonnées (date d'escale, étiquette de section), boutons, navigation, badges. Toujours en majuscules pour distinguer net du registre narratif.

### Named Rules

**The Italic Whisper Rule.** L'italique Fraunces est réservé aux noms propres méditerranéens (Cyclades, Pouilles, Burano), aux titres d'ouvrages cités, et aux mots non français intégrés (mezze, baccalà). Jamais d'italique pour emphasis générique : utilisez le poids ou la couleur.

**The One Display Rule.** Une seule occurrence du niveau Display par page. Si une page en demande deux, c'est qu'elle devrait être deux pages.

**The Number Rule.** Les chiffres dans le menu (prix, quantités) utilisent les `tabular-nums` et la version `oldstyle` de Fraunces quand ils accompagnent du texte narratif (cohérence carnet), `lining` quand ils sont seuls dans une grille tabulaire (lisibilité).

## 4. Elevation

Le système est flat by default. Aucune ombre portée décorative. La profondeur passe par le décalage tonal (Chalk Bone sur Warm Sand sur Warm Sand Shadow) et par la photographie qui occupe le plan d'arrière. Une seule exception structurelle : l'image plein cadre de la section Escales pose une vignette douce intérieure (inset shadow chaude) pour ancrer le texte qui repose dessus, sans flotter dans le vide.

### Shadow Vocabulary

- **photo-anchor** (`box-shadow: inset 0 -120px 80px -60px oklch(0.20 0.04 50 / 0.45)`) : vignette intérieure basse sur les photos plein cadre qui portent un titre Display ou un caption blanc. Sert la lisibilité, pas le style.

### Named Rules

**The No-Card-Shadow Rule.** Les cards sont déjà pratiquement bannies (voir Components). Si une card existe, elle n'a jamais d'ombre portée. Sa séparation se lit par le fond Warm Sand Shadow ou par un filet `rule-line` 1px.

**The Flat-By-Default Rule.** Tout élément interactif est plat au repos. Une élévation perçue n'apparaît qu'en hover, et uniquement via translation Y de -2px maximum, jamais via shadow.

## 5. Components

Projet en démarrage : seuls les primitives canoniques sont définies ici. Le reste sera documenté au fur et à mesure de l'implémentation.

### Buttons

- **Shape:** angle quasi franc, radius 2px (`{rounded.sm}`). Le carnet n'est pas une app : pas de pilule, pas de blob.
- **Primary** (`button-primary`) : fond Terracotta Burnt, texte Chalk Bone en label majuscules, padding 18px vertical 32px horizontal. Réservé aux actions structurantes (voir le menu, ouvrir l'itinéraire). Maximum un par viewport mobile.
- **Hover / Focus:** fond passe à Terracotta Deep, translateY(-2px), transition `200ms cubic-bezier(0.4, 0, 0.2, 1)`. Focus visible : outline 2px Aegean Shallow offset 3px (pas de glow).
- **Ghost** (`button-ghost`) : transparent, texte Ink Stone label majuscules, soulignement Terracotta Burnt animé en hover (left to right, 240ms). Utilisé pour les actions secondaires inline dans un paragraphe narratif.

### Links (editorial)

- **Repos:** texte Ink Stone, soulignement 1px Rule Line à 6px de la baseline.
- **Hover:** soulignement passe à Terracotta Burnt, épaisseur 2px, transition 180ms.
- **Visited:** identique au repos. Pas de purple visited.

### Navigation

- **Style:** label majuscules DM Sans 13px tracking 0.12em, ink-stone au repos.
- **Active:** terracotta-burnt + filet 1px terracotta-burnt sous l'item.
- **Mobile:** menu plein écran qui glisse latéralement (gauche vers droite, 320ms), évoque le tournage de page. Pas de hamburger qui se transforme en croix : icône "carnet ouvert" custom qui pivote 90 degrés.

### Cards (à éviter)

Le projet bannit les cards par défaut. Si une carte devient nécessaire (par exemple un plat isolé), elle suit : fond Warm Sand Shadow, pas de border, pas de shadow, séparation par espacement vertical xl ou par filet 1px Rule Line en haut seulement. Jamais de card imbriquée. Jamais de card avec coin arrondi supérieur à 4px.

## 6. Do's and Don'ts

### Do:
- **Do** déclarer toute couleur en OKLCH. Si vous vous surprenez à taper un hex, recommencez.
- **Do** teinter les neutres vers la terre (hue 50 à 75, chroma 0.012 à 0.022).
- **Do** utiliser Framer Motion pour toute animation, et respecter `useReducedMotion` systématiquement.
- **Do** laisser respirer : un blanc vertical xl ou 2xl autour de tout titre Display.
- **Do** vérifier le contraste WCAG AA (4.5:1 body, 3:1 large) avant tout commit qui touche les couleurs.
- **Do** charger les images en AVIF first, WebP fallback, JPEG en dernier recours. LQIP base64 floutée chaud-sable (jamais gris) pendant le chargement.
- **Do** écrire les alt text à la voix carnet : "Le port de Chioggia au matin, barques à coque rouge alignées" plutôt que "image de bateaux".
- **Do** utiliser les chiffres `tabular-nums` dans toute grille de prix.
- **Do** respecter la voix narrative : vouvoiement, première personne (Elio) ou troisième proche (le carnet), jamais mélange dans un même bloc.

### Don't:
- **Don't** utiliser `#000`, `#fff`, ou tout gris pur. Doctrine OKLCH-only, neutres teintés.
- **Don't** afficher de gradient text. Interdit.
- **Don't** poser une side-stripe border colorée (left-border 4px terracotta) comme accent. Anti-pattern admin SaaS.
- **Don't** utiliser de glassmorphism, blur décoratif, ou backdrop-filter pour faire luxe.
- **Don't** placer de prix en hero. Information disponible dans le menu, jamais mise en avant.
- **Don't** générer une section "Notre histoire" générique. Le récit s'écrit, il ne se présente pas.
- **Don't** afficher de témoignages clients sous forme de cards avec étoiles et photo ronde.
- **Don't** utiliser de stock photo, ou de photo non traitée par le pipeline uniforme (grain, warmth +5%, désaturation 10%).
- **Don't** placer de carrousel automatique, de musique d'ambiance auto-play, ou de popup newsletter agressif.
- **Don't** proposer le menu en PDF téléchargeable. Le menu est en HTML lisible et partageable par lien direct.
- **Don't** utiliser d'em dash (`—`) dans la copy. Virgule, deux-points, ou parenthèses à la place.
- **Don't** employer "incontournable", "exceptionnel", "découvrez", "réservez maintenant" dans la copy. Ils sont bannis.
- **Don't** mélanger Framer Motion avec une autre librairie d'animation (react-spring, GSAP) sur un même composant.
- **Don't** imbriquer des cards. Si vous avez besoin d'imbrication visuelle, vous avez besoin d'une autre composition.
- **Don't** centrer aveuglément. Le carnet est asymétrique. Le centrage est une décision, pas un défaut.

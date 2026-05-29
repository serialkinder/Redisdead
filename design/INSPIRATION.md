# Inspirations graphiques — Plonk Floyd

Références visuelles pour la refonte du site de l'équipe Plonk Floyd (GeoGuessr).

---

## 0. Site actuel — plonk-floyd.vercel.app

Baseline de la refonte. Next.js 15 + Tailwind CSS v4, dark mode par défaut (`html.dark`).

**Style général :** Sombre, glassmorphisme, accents fuchsia/violet. Ambiance déjà cohérente avec l'univers Pink Floyd mais peu ancrée dans GeoGuessr.

### Palette dark mode (valeurs CSS réelles extraites du code)

```css
.dark {
  --background:       #050505;   /* fond principal */
  --foreground:       #ededed;   /* texte principal */
  --accent-primary:   #f0abfc;   /* fuchsia clair */
  --accent-secondary: #a78bfa;   /* violet clair */
  --color-surface:    #ffffff0d; /* panneaux glass */
  --bg-hover:         #404040;
  --color-border:     var(--gray-800);
}
```

### Effets signature (code CSS réel)

**Fond animé**
```css
.animated-background {
  background: linear-gradient(-45deg,
    var(--background),
    #d946ef26,  /* fuchsia translucide */
    #8b5cf626,  /* violet translucide */
    var(--background)
  );
  background-size: 400% 400%;
  animation: 15s infinite gradient-move;
}
```

**Glass panel**
```css
.glass-panel {
  border: 1px solid var(--gray-200);
  background-color: rgba(255,255,255,0.7);
  backdrop-filter: blur;
  box-shadow: 0 1px 3px #0000001a;
}
```

**Rainbow border** (le motif prisme appliqué aux cartes)
```css
.rainbow-border::before {
  content: "";
  border-radius: inherit;
  background: var(--rainbow-gradient);
  padding: 2px;
  position: absolute;
  inset: 0;
  mask-image: linear-gradient(#fff 0 0), linear-gradient(#fff 0 0);
  mask-composite: xor;
}
/* Rainbow gradient : */
linear-gradient(to right, #ef4444, #f97316, #eab308, #22c55e, #3b82f6, #6366f1, #a78bfa)
```

**Text glow**
```css
.text-glow {
  text-shadow: 0 0 10px #d946ef80, 0 0 20px #8b5cf64d;
}
```

### Typographie
- **Geist** (police Vercel, variable weight 100–900) — tout le site
- **Geist Mono** — chargé, utilisable pour les scores/coordonnées GPS

### Structure des pages
| Page | Contenu |
|---|---|
| `/` | Hero logo + tagline + carte saison en cours + grille membres + supporters |
| `/team` | Fiches membres : photo ronde, badge rôle, bio, liens sociaux |
| `/results` | Résultats par journée de ligue |
| `/blog` | Articles de l'équipe |

### Ce qui fonctionne bien ✅
- Dark mode soigné, cohérent
- `rainbow-border` sur les cartes — signature visuelle forte et déjà liée au prisme Pink Floyd
- Connexion Discord native
- Gradient de fond animé donne de la vie sans distraire

### Points d'amélioration identifiés ⚠️
- Aucun élément cartographique/géographique dans le visuel
- Le motif prisme Pink Floyd n'est pas encore exploité explicitement
- Les accents fuchsia/violet sont beaux mais déconnectés de l'univers GeoGuessr
- La section supporters manque de hiérarchie visuelle

---

## 1. GeoGuessr — geoguessr.com

Le jeu. Son UI est sobre, immersive, centrée sur la carte et les scores.

**Style général :** Très sombre, épuré, minimaliste. Tout s'efface au profit de la photo de rue et de la carte.

### Palette
```css
--geo-bg:        #111111;  /* fond quasi-noir */
--geo-surface:   #1e1e1e;  /* surfaces/cartes */
--geo-green:     #3dc06c;  /* vert signature — CTAs, succès, carte */
--geo-green-alt: #43a047;  /* variante plus sombre */
--geo-gold:      #f7b731;  /* or — rang, classements, médailles */
--geo-text:      #ffffff;
--geo-muted:     #8a8a8a;
--geo-border:    #2e2e2e;
```

### Typographie
- Police sans-serif géométrique moderne (similaire à **DM Sans** ou **Outfit**)
- Titres très gras (`font-weight: 800+`)
- Corps régulier, compact pour les scores et stats

### Patterns UI notables
- **Hero plein écran** : photo Street View en fond + overlay sombre dégradé
- **Globe/minimap** toujours visible pendant le jeu — élément identitaire fort
- **Boutons** : coins arrondis, fond vert `#3dc06c`, hover légèrement plus clair
- **Tableaux de scores** : typographie mono pour l'alignement des chiffres, vert pour les top scores
- **Badges de niveau** : dégradés or/argent/bronze, formes géométriques
- **Transitions** : fade doux entre les sections, scale subtil sur hover
- **Barre de progression** circulaire** pour les stats joueur

### Éléments à emprunter
- La couleur verte comme accent pour tout ce qui est score/compétition
- Le style "briefing mission" pour présenter les journées de ligue
- Typographie très bold pour les grands chiffres (scores, classements)

---

## 2. La Ligue GeoGuessr — laliguegeoguessr.fr

La ligue française. Aesthetic communautaire, données denses, organisation en saisons.

**Style général :** Plus chargé que GeoGuessr, orienté dashboard de données. Références visuelles proches des sites de ligues e-sport (League of Legends, ESL).

### Palette
```css
/* Proche de GeoGuessr pour cohérence de marque */
--ligue-bg:       #0d1117;  /* dark navy */
--ligue-surface:  #161b22;
--ligue-accent:   #3dc06c;  /* vert GeoGuessr repris */
--ligue-gold:     #ffd700;  /* podium 1er */
--ligue-silver:   #c0c0c0;  /* 2e */
--ligue-bronze:   #cd7f32;  /* 3e */
--ligue-text:     #e6edf3;
--ligue-muted:    #6e7681;
```

### Structure des pages
| Section | Description |
|---|---|
| Classements | Tableau par division/saison, colonnes Équipe / PJ / V / N / D / Pts |
| Fiches équipes | Logo, membres, historique saisons |
| Calendrier | Journées à venir avec date/heure |
| Résultats | Score final + détail des parties |

### Patterns UI notables
- **Tableaux de classement** lisibles, alternance de lignes, mise en évidence podium
- **Navigation par onglets** : Saison en cours / Archives / Règlement
- **Badges de division** : couleurs distinctives par niveau (couleur dorée pour la D1, etc.)
- **Profils joueurs** : avatar, pseudo, stats globales (parties jouées, moyenne de score)
- **Chronologie** des saisons sur la page équipe

### Éléments à emprunter
- Structure de tableau pour la page `/results` (journée, rang, score détaillé)
- Mise en avant du rang avec couleurs podium (or/argent/bronze)
- Onglets saison pour naviguer dans l'historique

---

## 3. Pink Floyd — pinkfloyd.com

Le groupe qui a inspiré notre nom. Site officiel atmosphérique, minimal, contemplatif.

**Style général :** Immersif, dark, psychédélique. Chaque section est une œuvre visuelle. Peu de texte, images plein écran.

### Palette
```css
--pf-bg:         #000000;  /* noir absolu */
--pf-text:       #ffffff;
--pf-muted:      #888888;
/* Spectre prisme (Dark Side of the Moon) */
--pf-red:        #e63946;
--pf-orange:     #f4a261;
--pf-yellow:     #e9c46a;
--pf-green:      #2a9d8f;
--pf-blue:       #457b9d;
--pf-indigo:     #4361ee;
--pf-violet:     #7b2d8b;
```

### Le motif prisme — icône *Dark Side of the Moon* (1973)
- Rayon de lumière blanc **→** prisme triangulaire **→** spectre arc-en-ciel
- Symbolisme : la précision analytique (rayon unique) qui révèle la richesse intérieure (spectre)
- Parfaitement applicable à GeoGuessr : un seul indice visuel → identifier le pays
- Le `rainbow-border` du site actuel **est déjà ce motif** — à renforcer

### Typographie
- Titres en **serif classique** (type Garamond, Cormorant) ou **sans-serif large tracking**
- Corps en blanc pur sur noir, espacement généreux
- Peu de texte : chaque mot compte

### Patterns UI notables
- **Plein écran par section** : scroll snapping entre les artworks
- **Navigation invisible** : hamburger ou barre ultra-fine, jamais au premier plan
- **Artwork comme fond** : les pochettes d'albums (DSOTM, The Wall, Wish You Were Here) sont le décor
- **Animations lentes** : fondu de 1–2s entre sections, aucune animation agressive
- **Typographie monumentale** : titres à 80–120px, peu de mots, fort impact

### Éléments à emprunter
- Le **prisme comme séparateur de sections** (rayon blanc → spectre)
- Des **fondus lents** entre les sections hero
- Un usage du noir absolu dans certaines zones pour créer du contraste avec le glassmorphisme actuel
- Le principe "peu de texte, fort impact visuel" pour la page d'accueil

---

## Synthèse — Identité visuelle Plonk Floyd

Construire sur l'existant en intégrant les trois univers, sans tout réécrire.

### Principes directeurs

| Principe | Source | Application concrète |
|---|---|---|
| **Fond sombre** | Actuel + PF + GG | Conserver `#050505`, option teinte navy `#050510` |
| **Gradient animé** | Actuel | Étendre la palette avec `#3dc06c26` (vert geo) |
| **Glass panels** | Actuel | Conserver, affiner le blur |
| **Rainbow border = prisme** | Actuel + PF | Déjà en place — renforcer sur hero et titres |
| **Vert GeoGuessr** | GeoGuessr | Ajouter `#3dc06c` pour scores, CTAs résultats |
| **Or podium** | Ligue + GG | `#f7b731` pour 1er/2e/3e dans les classements |
| **Artwork plein écran** | Pink Floyd | Section hero avec le logo Plonk Floyd en grand |
| **Données lisibles** | La Ligue | Tableau résultats avec colonnes claires |
| **Éléments géo** | GeoGuessr | Silhouettes de pays ou globe en fond de section |

### Palette cible (évolution de l'existant)

```css
/* À ajouter aux variables existantes */
.dark {
  /* Conserver */
  --background:       #050505;
  --foreground:       #ededed;
  --accent-primary:   #f0abfc;  /* fuchsia — identité Pink Floyd */
  --accent-secondary: #a78bfa;  /* violet */

  /* Ajouter */
  --accent-geo:       #3dc06c;  /* vert GeoGuessr — compétition/scores */
  --accent-gold:      #f7b731;  /* or — podium/classements */
  --accent-silver:    #c0c0c0;  /* argent — 2e place */
  --accent-bronze:    #cd7f32;  /* bronze — 3e place */
}
```

### Typographie (évolution)
- **Geist** — à conserver pour le corps et l'UI
- **Geist Mono** — à utiliser pour les scores, coordonnées GPS, chiffres de classement
- Option : une police display bold pour les grands titres hero (ex: [Bebas Neue](https://fonts.google.com/specimen/Bebas+Neue) ou [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk))

### Améliorations prioritaires suggérées

1. **Page d'accueil** : ajouter un élément cartographique (SVG globe ou silhouettes de pays) derrière le hero
2. **Page résultats** : tableau de classement style Ligue avec colonnes Journée / Rang / Score / Détail, couleurs podium
3. **Badges de rôle** : "Capitaine" en gradient or, "Membre" en gradient violet — actuellement `--accent-secondary` flat
4. **Section saison** : carte "Ligue S12" avec rang actuel mis en avant en grand (typographie monumentale)
5. **Renforcer le prisme** : sur le titre "Plonk Floyd" en hero, appliquer un `background-clip: text` avec `--rainbow-gradient`

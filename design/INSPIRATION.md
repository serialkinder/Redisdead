# Inspirations graphiques — Plonk Floyd

Références visuelles pour la refonte du site de l'équipe Plonk Floyd (GeoGuessr).

---

## 0. Site actuel — plonk-floyd.vercel.app

Baseline de la refonte. Next.js 15 + Tailwind CSS v4, dark mode par défaut.

**Style général :** Sombre, glassmorphisme, accents fuchsia/violet. Ambiance déjà cohérente avec l'univers Pink Floyd mais perfectible.

**Palette (dark mode — valeurs CSS réelles)**
| Variable | Valeur | Rôle |
|---|---|---|
| `--background` | `#050505` | Fond principal |
| `--foreground` | `#ededed` | Texte principal |
| `--accent-primary` | `#f0abfc` | Accent fuchsia clair |
| `--accent-secondary` | `#a78bfa` | Violet clair |
| `--color-surface` | `#ffffff0d` | Panneaux glass |

**Gradient animé de fond**
```
background: linear-gradient(-45deg,
  var(--background),
  #d946ef26,   /* fuchsia translucide */
  #8b5cf626,   /* violet translucide */
  var(--background)
);
animation: 15s infinite gradient-move;
```

**Effets signature existants**
- `glass-panel` : fond blanc/70% + blur + border grise — panneaux de contenu
- `rainbow-border` : bordure arc-en-ciel via pseudo `::before` + `mask-image`
- `text-glow` : `text-shadow: 0 0 10px #d946ef80, 0 0 20px #8b5cf64d`
- **Rainbow gradient** : `linear-gradient(→, #ef4444, #f97316, #eab308, #22c55e, #3b82f6, #6366f1, #a78bfa)`

**Typographie**
- **Geist** (police Vercel, variable 100–900) pour tout le site
- Geist Mono pour les éléments code/stats

**Structure des pages**
- `/` — Hero logo + tagline + carte saison en cours + grille membres + supporters
- `/team` — Fiches membres (photo ronde, rôle badge, bio, liens sociaux)
- `/results` — Résultats par journée
- `/blog` — Articles

**Ce qui fonctionne bien**
- Dark mode soigné et cohérent
- Les `rainbow-border` sur les cartes sont une belle signature visuelle
- Connexion Discord intégrée

**Points d'amélioration identifiés**
- Les accents fuchsia/violet sont beaux mais peu liés à l'univers GeoGuessr
- Pas d'éléments cartographiques/géographiques dans le visuel
- Le motif prisme Pink Floyd n'est pas encore exploité
- La section supporters manque de hiérarchie visuelle

---

## 1. GeoGuessr — geoguessr.com

Le jeu sur lequel on joue. Son identité visuelle est sobre, immersive et centrée sur la carte.

**Style général :** Sombre, moderne, épuré. L'interface s'efface au profit du contenu (photos de rue, carte).

**Palette**
| Rôle | Couleur |
|---|---|
| Fond principal | `#1a1a2e` / `#0d0d0d` |
| Accent primaire | `#4db37e` (vert GeoGuessr) |
| Accent secondaire | `#f5c518` (or — scores, classements) |
| Texte principal | `#ffffff` |
| Texte secondaire | `#a0a0a0` |

**Typographie**
- Sans-serif géométrique moderne (type Inter, DM Sans)
- Titres en gras, corps léger
- Hiérarchie claire entre score/label/description

**Patterns UI notables**
- Hero plein écran avec photo de rue en fond + overlay sombre
- Globe/carte interactive comme élément central
- Boutons ronds avec accent vert vif
- Tableaux de scores compacts et lisibles
- Transitions douces, animations légères sur les cartes

---

## 2. La Ligue GeoGuessr — laliguegeoguessr.fr

La ligue française à laquelle notre équipe participe. Aesthetic de compétition sportive communautaire.

**Style général :** Plus chargé que GeoGuessr, orienté données et communauté. Rappelle les sites de ligues e-sport.

**Palette** (proche de GeoGuessr pour cohérence de marque)
| Rôle | Couleur |
|---|---|
| Fond | Sombre (navy ou noir) |
| Accent | Vert / bleu selon section |
| Highlights | Or/jaune pour les podiums |

**Patterns UI notables**
- Tableaux de classement par saison avec colonnes Points / Victoires / Équipe
- Fiches équipes et profils joueurs
- Navigation par saisons/divisions
- Badges et emblèmes d'équipes mis en avant
- Mise en valeur des "top performers" avec couleurs distinctives

---

## 3. Pink Floyd — pinkfloyd.com

Le groupe qui a inspiré notre nom. Son site est l'opposé de GeoGuessr : sombre, atmosphérique, presque contemplatif.

**Style général :** Immersif, psychédélique, très visuel. Minimalisme au service du mystère.

**Palette**
| Rôle | Couleur |
|---|---|
| Fond | `#000000` / noir profond |
| Accent spectre | Rouge `#e63946`, Orange `#f4a261`, Jaune `#e9c46a`, Vert `#2a9d8f`, Bleu `#457b9d`, Violet `#6a4c93` |
| Texte | `#ffffff` sur fond noir |

**Motif iconique : le prisme** (Dark Side of the Moon)
- Rayon blanc entrant → spectre arc-en-ciel sortant
- Utilisable comme séparateur, élément décoratif, icône de marque
- Évoque la précision (rayon de lumière) et la créativité (explosion de couleurs)

**Typographie**
- Serif ou slab-serif pour les titres (caractère vintage rock)
- Espacement généreux, lettres aérées

**Patterns UI notables**
- Plein écran de visuels forts, peu de texte
- Navigation discrète qui ne distrait pas du visuel
- Fondus et transitions lentes entre sections
- Artwork d'albums comme éléments graphiques à part entière

---

## Synthèse — Identité visuelle Plonk Floyd

Fusionner les quatre univers (site actuel + trois inspirations) de façon cohérente.

### Principes directeurs

| Principe | Source | Application |
|---|---|---|
| **Fond sombre** | Actuel + GeoGuessr + Pink Floyd | Conserver `#050505`, peut tirer vers `#0a0a1a` (teinte bleue) |
| **Gradient animé** | Actuel | À conserver, en élargissant la palette vers le vert GeoGuessr |
| **Glass panels** | Actuel | À conserver et affiner |
| **Rainbow border** | Actuel | À conserver — lien direct avec le prisme Pink Floyd |
| **Motif prisme** | Pink Floyd | Renforcer : logo, loader, séparateurs de sections |
| **Accent vert GeoGuessr** | GeoGuessr | Ajouter en complément du fuchsia pour les CTAs/scores |
| **Données lisibles** | La Ligue | Tableaux classements, stats équipe en dark bien contrasté |
| **Éléments cartographiques** | GeoGuessr | Silhouettes de pays, globe ou carte en visuels hero |

### Palette recommandée (évolution de l'existant)

```css
/* Dark mode — évolution de la palette actuelle */
--background:       #050505;        /* conservé */
--foreground:       #ededed;        /* conservé */

/* Accents : garder le fuchsia + ajouter le vert geo */
--accent-primary:   #f0abfc;        /* fuchsia — conservé */
--accent-secondary: #a78bfa;        /* violet — conservé */
--accent-geo:       #4db37e;        /* vert GeoGuessr — nouveau */
--accent-gold:      #f5c518;        /* or — classements/podiums */

/* Spectre prisme (renforcement du rainbow-border existant) */
--prism-red:        #ef4444;
--prism-orange:     #f97316;
--prism-yellow:     #eab308;
--prism-green:      #22c55e;
--prism-blue:       #3b82f6;
--prism-indigo:     #6366f1;
--prism-violet:     #a78bfa;
```

### Typographie
- **Geist** (déjà en place) — à conserver, c'est un excellent choix
- Envisager **Geist Mono** pour les scores/coordonnées GPS (déjà chargé)

### Éléments de marque à développer
- Le **rainbow-border** est déjà le motif prisme — le renforcer sur les éléments hero
- Ajouter des **silhouettes de pays** ou d'un globe en arrière-plan de sections
- Remplacer le `text-glow` fuchsia par une version qui joue avec le **gradient arc-en-ciel** sur certains titres
- Utiliser `--accent-geo` pour les CTAs liés aux résultats et classements (cohérence avec GeoGuessr)

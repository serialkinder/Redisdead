# Inspirations graphiques — Plonk Floyd

Références visuelles pour la refonte du site de l'équipe Plonk Floyd (GeoGuessr).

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

Fusionner les trois univers pour créer quelque chose de reconnaissable et cohérent.

### Principes directeurs

| Principe | Source | Application |
|---|---|---|
| **Fond sombre** | GeoGuessr + Pink Floyd | Background `#0d0d0d` ou `#0a0a1a` |
| **Accent vert** | GeoGuessr | CTAs, scores, éléments interactifs |
| **Motif prisme** | Pink Floyd | Élément de marque unique — logo, séparateurs, hover effects |
| **Données lisibles** | La Ligue | Tableaux de classements, stats équipe |
| **Carte/géo** | GeoGuessr | Visuels hero, illustrations de section |

### Palette recommandée

```
--color-bg:         #0a0a1a
--color-surface:    #12122a
--color-primary:    #4db37e   /* vert GeoGuessr */
--color-gold:       #f5c518   /* classements */
--color-text:       #ffffff
--color-muted:      #8888aa
--color-prism-1:    #e63946   /* rouge spectre */
--color-prism-2:    #f4a261   /* orange */
--color-prism-3:    #4db37e   /* vert (même que primary) */
--color-prism-4:    #457b9d   /* bleu */
--color-prism-5:    #6a4c93   /* violet */
```

### Typographie recommandée
- **Titres :** Police géométrique bold (ex: [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk)) avec option d'un serif pour les grandes accroches
- **Corps :** Inter ou DM Sans — lisibilité optimale pour les tableaux et stats

### Éléments de marque distinctifs
- Le **prisme** comme motif fil rouge : peut diviser des sections, animer un loader, servir de favicon
- Une **carte stylisée** (silhouette pays reconnaissables) en fond de hero
- Le **vert GeoGuessr** comme couleur d'action pour maintenir la cohérence avec l'écosystème du jeu

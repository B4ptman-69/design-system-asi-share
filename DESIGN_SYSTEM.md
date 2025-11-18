# ASI Design System Documentation

## Vue d'ensemble

Ce document décrit le système de design d'ASI, établi pour assurer la cohérence visuelle et l'identité de marque à travers tous les assets numériques.

## Philosophie de Design

Le design ASI mixe **arrondi** et **simplicité** pour créer une expérience moderne, accessible et professionnelle.

---

## Palette de Couleurs

### Couleurs Principales

| Nom | Hex | Usage | Classe Tailwind |
|-----|-----|-------|----------------|
| **ASI Navy** | `#10063E` | Background hero, CTA tertiaires, textes principaux | `bg-asi-navy` / `text-asi-navy` |
| **ASI Red** | `#D42F34` | CTA primaires, accents, mots clés | `bg-asi-red` / `text-asi-red` |
| **Blanc** | `#FFFFFF` | Background principal, textes sur foncé | `bg-white` / `text-white` |
| **ASI Gray** | `#F1F1F1` | Background alternatif, zones neutres | `bg-asi-gray` |
| **ASI Beige** | `#F5F0E8` | Formes décoratives, backgrounds doux | `bg-asi-beige` |

### Couleurs d'Accent (Icônes)

| Couleur | Hex | Usage |
|---------|-----|-------|
| Orange | `#FFA500` | Icône clients (cube) |
| Rose/Magenta | `#E91E8C` | Icône partenaires (losanges) |
| Cyan | `#00BCD4` | Icône collaborateurs (cercles) |
| Jaune | `#FFD700` | Icône soleil (RSE) |
| Vert | `#4CAF50` | Icône plante (environnement) |

---

## Typographie

### Police de Caractères

**Famille principale:** Hurme Geometric Sans

**Fallback:** Inter, system-ui, sans-serif

**Classe Tailwind:** `font-hurme`

### Graisses (Font Weights)

| Poids | Valeur | Usage | Classe Tailwind |
|-------|--------|-------|----------------|
| Regular | 400 | Texte courant, descriptions | `font-normal` |
| Semi-Bold | 600 | Sous-titres, emphase | `font-semibold` |
| Bold | 700 | Titres, navigation, CTA | `font-bold` |

### Échelle Typographique

| Type | Taille | Line Height | Usage |
|------|--------|-------------|-------|
| H1 | 48-60px | 1.1 | Titre principal hero |
| H2 | 36-48px | 1.2 | Titres de section |
| H3 | 24-30px | 1.3 | Sous-titres, cards |
| Body | 14-16px | 1.6 | Texte courant |
| Small | 12-14px | 1.5 | Labels, métadonnées |

---

## Espacements

### Système d'espacement 8px

Base: **8px** - Tous les espacements sont des multiples de 8px

### Espacements Personnalisés

| Classe | Valeur | Usage |
|--------|--------|-------|
| `gap-12` | 3rem (48px) | Espacement entre colonnes |
| `gap-16` | 4rem (64px) | Espacement entre sections |
| `py-20` | 5rem (80px) | Padding vertical sections |
| `px-6` | 1.5rem (24px) | Padding horizontal mobile |
| `px-12` | 3rem (48px) | Padding horizontal desktop |

---

## Border Radius (Arrondis)

### Valeurs Personnalisées

| Classe | Valeur | Usage |
|--------|--------|-------|
| `rounded-asi` | 12px | Boutons, cards |
| `rounded-asi-lg` | 24px | Containers, sections |
| `rounded-asi-xl` | 48px | Formes organiques |
| `rounded-full` | 50% | Logo, icônes circulaires |

### Formes Organiques

Pour les backgrounds décoratifs (comme dans le hero):
```css
border-radius: 45% 55% 50% 50% / 45% 50% 50% 55%;
```

---

## Composants

### 1. Button

**Variantes:**

#### Primary (Rouge)
- Background: `#D42F34`
- Texte: Blanc
- Hover: Opacité 90%
- Usage: Actions principales (Contact, CTA importants)

```tsx
<Button variant="primary">Contact</Button>
```

#### Secondary (Outline Blanc)
- Background: Transparent
- Border: 2px blanc
- Texte: Blanc
- Hover: Background blanc, texte navy
- Usage: CTA sur background foncé

```tsx
<Button variant="secondary">En savoir plus</Button>
```

#### Tertiary (Navy)
- Background: `#10063E`
- Texte: Blanc
- Hover: Opacité 90%
- Usage: CTA sur background clair

```tsx
<Button variant="tertiary">Explorer</Button>
```

**Propriétés communes:**
- Padding: `px-8 py-3.5`
- Border radius: `rounded-asi` (12px)
- Font weight: Medium (500)
- Transition: 300ms

---

### 2. ServiceCard

Carte de service avec icône circulaire

**Structure:**
- Icône dans cercle avec border navy (3px)
- Titre en navy bold
- Liste de descriptions en texte small

**Dimensions:**
- Cercle icône: 128px (w-32 h-32)
- Espacement icône-titre: 2rem
- Espacement titre-description: 1.5rem

```tsx
<ServiceCard
  icon={<CustomIcon />}
  title="vos clients"
  description={[
    "Ligne 1",
    "Ligne 2"
  ]}
/>
```

---

### 3. Header/Navigation

**Caractéristiques:**
- Position: Fixed top
- Background: `#10063E`
- Hauteur: 80px (h-20)
- Logo: Cercle rouge 64px avec SVG blanc

**Navigation:**
- Espacement items: 2rem (gap-8)
- Taille texte: 15px
- Hover: Couleur rouge (`#D42F34`)
- Transition: 300ms

---

### 4. Hero Section

**Layout:**
- Grid 2 colonnes (50/50) sur desktop
- Stack vertical sur mobile
- Background: `#10063E`
- Padding vertical: `pt-32 pb-24` (pour header fixe)

**Titre:**
- Taille: 48-60px (responsive)
- Graisse: Bold (700)
- Line height: Tight (1.1)
- Couleur: Blanc

**Image avec forme organique:**
- Background beige avec border-radius organique
- Image en premier plan
- Position: relative/absolute

**Wave divider:**
- SVG en bas de section
- Couleur: Blanc
- Crée transition fluide vers section suivante

---

### 5. Section Layout Standard

**Structure:**
```tsx
<section className="bg-white py-20">
  <div className="container mx-auto px-6 lg:px-12">
    {/* Label rouge en uppercase */}
    <span className="text-asi-red font-bold text-sm tracking-wider uppercase">
      LABEL SECTION
    </span>

    {/* Titre avec mot clé en rouge */}
    <h2 className="text-3xl lg:text-5xl font-bold">
      Texte normal <span className="text-asi-red">mot clé</span>
    </h2>

    {/* Contenu */}
  </div>
</section>
```

---

## Icônes

### Style des Icônes

- **Stroke width:** 3px pour les contours
- **Style:** Géométrique, simple, épuré
- **Couleurs:** Navy pour contours, couleurs vives pour remplissage
- **Transparence:** 0.8-0.9 pour les remplissages colorés

### Exemples

**Clients (Cube):**
- Forme: Hexagone/cube en stroke navy
- Accent: Carré orange en remplissage

**Partenaires (Losanges):**
- Forme: Losanges en stroke navy
- Accent: Losange rose en remplissage

**Collaborateurs (Cercles):**
- Forme: Cercles multiples en stroke navy
- Accent: Cercles cyan superposés

---

## Animations et Transitions

### Durées Standards

| Type | Durée | Usage |
|------|-------|-------|
| Fast | 150ms | Petites interactions (hover icônes) |
| Normal | 300ms | Buttons, links, cards |
| Slow | 500ms | Transitions de page, modals |

### Transitions par Défaut

```css
transition: all 300ms ease-in-out;
```

### Hover States

**Buttons:**
- Opacité 90% OU changement de couleur
- Scale: Optionnel (1.02-1.05)

**Links:**
- Couleur: Navy → Rouge
- Aucune underline par défaut

---

## Responsive Breakpoints

### Tailwind Breakpoints

| Breakpoint | Valeur | Usage |
|------------|--------|-------|
| sm | 640px | Mobile large |
| md | 768px | Tablette |
| lg | 1024px | Desktop |
| xl | 1280px | Large desktop |
| 2xl | 1536px | Extra large |

### Patterns Responsive

**Navigation:**
- Mobile: Burger menu (à implémenter)
- Desktop: Navigation horizontale visible

**Hero:**
- Mobile: Stack vertical, texte puis image
- Desktop: Grid 2 colonnes

**Service Cards:**
- Mobile: 1 colonne
- Tablet: 2 colonnes (si pertinent)
- Desktop: 3 colonnes

---

## Accessibilité

### Contrastes

Tous les contrastes respectent WCAG AA:
- Navy (#10063E) sur blanc: ✓
- Blanc sur Navy: ✓
- Rouge (#D42F34) sur blanc: ✓
- Blanc sur Rouge: ✓

### Focus States

Tous les éléments interactifs doivent avoir:
```css
focus:outline-none focus:ring-2 focus:ring-asi-red focus:ring-offset-2
```

---

## Exemples d'Usage

### Page Standard

```tsx
<div className="min-h-screen">
  <Header />
  <HeroSection />
  <NotreMetierSection />
  {/* Autres sections */}
</div>
```

### Section avec Background Gris

```tsx
<section className="bg-asi-gray py-20">
  {/* Contenu */}
</section>
```

### Titre avec Accent Rouge

```tsx
<h2 className="text-3xl font-bold text-asi-navy">
  Texte normal <span className="text-asi-red">accent</span>
</h2>
```

---

## Notes d'Implémentation

### Fonts

Après avoir ajouté les fichiers de police dans `/public/fonts/`:
- HurmeGeometricSans-Regular.woff2
- HurmeGeometricSans-SemiBold.woff2
- HurmeGeometricSans-Bold.woff2

Les @font-face sont déjà configurés dans `index.css`.

### Icônes Personnalisées

Les icônes temporaires utilisent lucide-react. Pour remplacer par vos SVG:

1. Placer les SVG dans `/public/icons/` ou `/src/assets/icons/`
2. Créer des composants React pour chaque icône
3. Remplacer les icônes temporaires dans les composants

---

## Checklist de Cohérence

Avant de créer un nouvel asset, vérifier:

- [ ] Couleurs utilisées sont dans la palette définie
- [ ] Police Hurme Geometric Sans (ou Inter en fallback)
- [ ] Espacements multiples de 8px
- [ ] Border radius cohérents (12px, 24px, 48px)
- [ ] Transitions 300ms sur interactions
- [ ] Contrastes accessibles (WCAG AA)
- [ ] Responsive sur mobile, tablette, desktop
- [ ] Formes arrondies et simplicité respectées

---

## Ressources

### Fichiers Sources
- `/src/components/Button.tsx` - Composant bouton
- `/src/components/ServiceCard.tsx` - Carte de service
- `/src/components/Header.tsx` - En-tête navigation
- `/src/components/HeroSection.tsx` - Section hero
- `/tailwind.config.js` - Configuration couleurs et thème

### Contact

Pour toute question sur le design system: [Contact ASI]

---

*Document version 1.0 - Créé le [Date]*

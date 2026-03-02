# River Router Mobile — Design System v2.0

Professional mobile wireframes for the River Router app, inspired by best-in-class outdoor apps (Strava, AllTrails, Gaia GPS, Paddle Logger).

## Design Files

| File | Description |
|------|-------------|
| `mobile-home.pen` | Home/Discover screen with map-first layout and bottom sheet |
| `mobile-map.pen` | Route planning flow: put-in → take-out → preview (3 states) |
| `mobile-route-details.pen` | Route details bottom sheet: collapsed & expanded states |
| `mobile-layer-controls.pen` | Layer toggle panel with basemap selector |
| `mobile-navigation.pen` | Tab bar specs, information architecture, gesture patterns |
| `mobile-components.pen` | Full component library: colors, buttons, cards, typography |

## Design Principles

### Map-First UX
- Full-screen map as the foundation
- UI overlays (search, FABs) don't obstruct the view
- Bottom sheet pattern for details (Google Maps / Strava style)

### Visual Language
- **Dark theme** optimized for outdoor use
- **Soft shadows** and subtle borders
- **Rounded corners** (8-28px scale)
- **Color-coded difficulty** (Green → Blue → Amber → Red)

### iOS/Material 3 Patterns
- Dynamic Island-aware layouts
- SF Pro typography (or Inter for cross-platform)
- Spring animations on toggles
- Haptic feedback points

## Color Palette

### Primary
- Blue: `#60A5FA` — Primary actions, rivers
- Green: `#22C55E` — Success, easy difficulty, go
- Amber: `#F59E0B` — Warnings, medium difficulty
- Red: `#EF4444` — Danger, advanced difficulty

### Neutrals
- White: `#FFFFFF` — Primary text
- Gray 400: `#888888` — Secondary text
- Gray 500: `#666666` — Muted text
- Gray 700: `#333333` — Borders
- Gray 900: `#1A1A1A` — Cards, surfaces
- Black: `#0F0F0F` — Background

## Typography Scale

| Name | Size | Weight | Use |
|------|------|--------|-----|
| Title Large | 28px | Bold | Page titles |
| Title Medium | 24px | Bold | Section titles |
| Headline | 20px | Semibold | Card headers |
| Body Large | 17px | Regular | Button labels |
| Body | 15px | Regular | Content |
| Caption | 13px | Regular | Secondary info |
| Label | 11px | Semibold | Overline labels |

## Spacing Scale

4 → 8 → 12 → 16 → 20 → 24 → 32 → 48px

## Corner Radius Scale

8px (small) → 12px (cards) → 16px (panels) → 20px (large cards) → full (pills)

## Bottom Sheet Snap Points

1. **Collapsed** (180px) — Quick stats only
2. **Half** (400px) — Details preview
3. **Expanded** (85%) — Full content

## Gesture Reference

- **Swipe up** — Expand bottom sheet
- **Swipe down** — Collapse/dismiss
- **Long press** — Drop pin, context menu
- **Pinch** — Zoom map
- **Two-finger rotate** — Rotate map bearing

---

*Designed with ❤️ for paddlers everywhere*

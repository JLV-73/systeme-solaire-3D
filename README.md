# Système Solaire 3D — NASA Grade Simulation

Simulation 3D interactive du système solaire, entièrement auto-contenue dans un
seul fichier HTML. Rendu temps réel WebGL via Three.js, textures procédurales
générées au vol par Canvas 2D, aucune dépendance locale.

**Auteur :** JLV — Avril 2026
**Fichier principal :** `index.html`

---

## Démarrage

Double-cliquez sur `index.html` — aucun serveur requis, aucune étape de build.
Tout s'exécute dans le navigateur (Chrome, Edge, Firefox, Safari récents).

> Le logo `logo_JLV.jpg` doit rester dans le même dossier que `index.html` pour
> s'afficher dans le coin supérieur gauche.

---

## Contenu de la scène

### Corps célestes
- **Soleil** : surface animée (granulation, taches solaires), corona pulsante
  multi-couches additive, `PointLight` avec ombres PCFSoft sur toutes les planètes.
- **8 planètes** dans l'ordre (Mercure → Neptune) avec textures procédurales
  dédiées : bandes de Jupiter + Grande Tache Rouge, anneaux de Saturne à densité
  variable (division de Cassini), anneaux fins verticaux d'Uranus, tempête de
  Neptune, atmosphère bleue translucide + nuages de la Terre, etc.
- **Lune** en orbite autour de la Terre (période 27,32 j, inclinaison 5,1°,
  distance 4,2× rayon terrestre) avec orbite visible.
- **Ceinture d'astéroïdes** entre Mars et Jupiter (~3 500 points).
- **Voie Lactée** : 2 000 à 30 000 étoiles, distribution spirale aplatie
  (4 bras) + halo sphéroïdal, colorimétrie spectrale (bleu O/B → blanc A/F →
  jaune G → orange K → rouge M).

### Physique respectée
| Astre    | Période orbitale | Rotation | Incl. axiale | Incl. orbitale |
|----------|------------------|----------|--------------|----------------|
| Mercure  | 87,97 j          | 58,65 j  | 0,03°        | 7,0°           |
| Vénus    | 224,7 j          | −243 j*  | 177,4°       | 3,4°           |
| Terre    | 365,25 j         | 1 j      | 23,44°       | 0°             |
| Mars     | 686,97 j         | 1,03 j   | 25,19°       | 1,85°          |
| Jupiter  | 4 332 j          | 0,41 j   | 3,13°        | 1,3°           |
| Saturne  | 10 759 j         | 0,44 j   | 26,73°       | 2,48°          |
| Uranus   | 30 689 j         | −0,72 j* | 97,77°       | 0,77°          |
| Neptune  | 60 182 j         | 0,67 j   | 28,32°       | 1,77°          |

\* Rotation rétrograde (Vénus, Uranus).

Orbites légèrement elliptiques (excentricité réelle appliquée comme variation
radiale), plan orbital incliné par planète.

---

## Contrôles (panneau droit)

### Sliders
1. **Vitesse orbitale** — 0× à 50× (défaut 1×)
2. **Vitesse rotation propre** — 0× à 50× (défaut 1×)
3. **Échelle taille planètes** — 0,2× à 5×
4. **Échelle distances** — 0,3× à 2× (recalcule les orbites visibles)
5. **Luminosité étoiles** — 0 à 100 %
6. **Densité Voie Lactée** — 2 000 à 30 000 étoiles (rebuild au relâchement)

### Toggles
- Orbites visibles · Labels · Ceinture d'astéroïdes · Glow solaire
- Lune + orbite · Axes de rotation · Ombres

### Boutons
- **⏸ Pause / ▶ Reprendre** — fige la simulation (la caméra reste manoeuvrable)
- **🎯 Vue côté** — réinitialise la vue par défaut
- **⬆ Vue dessus** — plan écliptique
- **Focus rapide** — un bouton par corps céleste

---

## Interactivité

| Action                  | Effet                                              |
|-------------------------|----------------------------------------------------|
| Hover sur un astre      | Tooltip avec son nom en Orbitron doré              |
| Clic sur un astre       | Focus animé (ease cubique) + fiche d'information   |
| Drag souris             | Rotation caméra (OrbitControls)                    |
| Scroll molette          | Zoom                                               |
| Clic droit + drag       | Pan                                                |
| Bouton × fiche info     | Libère la caméra (arrête le suivi)                 |

La caméra **suit dynamiquement** l'astre sélectionné (recalage à chaque frame
sur sa position orbitale).

La **date simulée** s'affiche dans le HUD haut-centre et avance au rythme de la
vitesse orbitale (base : 10 jours simulés par seconde réelle à vitesse 1×).
Départ : 18 avril 2026.

---

## Tech stack

- **Three.js r128** via `cdnjs.cloudflare.com`
- **OrbitControls** via `unpkg.com/three@0.128.0/examples/js/controls/OrbitControls.js`
- **Google Fonts** : Orbitron (titres, labels) + Exo 2 (UI)
- **Canvas 2D** pour toutes les textures (aucune image bitmap externe, sauf logo)
- **LogarithmicDepthBuffer** activé pour éliminer le z-fighting sur les grandes
  distances.
- **ACES Filmic tone mapping**, `PCFSoftShadowMap`, `FogExp2`.

Aucun framework, aucun bundler, aucune étape de build. Un seul `<script>`
inline organisé en 11 sections numérotées.

---

## Performance

- Textures générées une seule fois au chargement (Canvas 2D → `CanvasTexture`).
- Astéroïdes et étoiles en `THREE.Points` (un seul draw call chacun).
- Additive blending sur la corona solaire et la Voie Lactée.
- Cible **60 fps** sur hardware standard. La densité Voie Lactée est le
  principal levier de performance — réduisez-la sur machine modeste.

---

## Arborescence

```
Systeme solaire 3D/
├── index.html     ← simulation complète auto-contenue
├── README.md      ← ce document
└── logo_JLV.jpg   ← logo affiché en coin supérieur gauche
```

---

## Crédits & licence

Design et intégration : **JLV · Avril 2026**.
Three.js — MIT License (© mrdoob & contributors).
Google Fonts Orbitron / Exo 2 — Open Font License.

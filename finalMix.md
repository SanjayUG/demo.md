# SSC CGL – Trigonometry (Complete)

---

## 1. Concept Flow (Mermaid)

```mermaid
graph LR
    A[Right Triangle] --> B[Identify P, B, H]
    B --> C[Find Ratio]
    C --> D[sin / cos / tan]
    C --> E[cosec / sec / cot]
    D --> F[Use in Heights & Distances]
    E --> F
    F --> G[Apply tan θ = h/d]
```

---

## 2. The Diagram (SVG)

![Trig Triangle](./diagrams/trig.svg)

---

## 3. Ratios (KaTeX + Table)

| Ratio | Formula | Inverse |
|-------|---------|---------|
| $\sin\theta$ | $\dfrac{P}{H}$ | $\csc\theta = \dfrac{H}{P}$ |
| $\cos\theta$ | $\dfrac{B}{H}$ | $\sec\theta = \dfrac{H}{B}$ |
| $\tan\theta$ | $\dfrac{P}{B}$ | $\cot\theta = \dfrac{B}{P}$ |

### Identities

$$\sin^2\theta + \cos^2\theta = 1$$

$$1 + \tan^2\theta = \sec^2\theta$$

$$1 + \cot^2\theta = \csc^2\theta$$

---

## 4. Standard Angles

| $\theta$ | $\sin\theta$ | $\cos\theta$ | $\tan\theta$ |
|----------|-------------|-------------|-------------|
| $0°$ | $0$ | $1$ | $0$ |
| $30°$ | $\frac{1}{2}$ | $\frac{\sqrt{3}}{2}$ | $\frac{1}{\sqrt{3}}$ |
| $45°$ | $\frac{1}{\sqrt{2}}$ | $\frac{1}{\sqrt{2}}$ | $1$ |
| $60°$ | $\frac{\sqrt{3}}{2}$ | $\frac{1}{2}$ | $\sqrt{3}$ |
| $90°$ | $1$ | $0$ | $\infty$ |

---

## 5. Heights & Distances (SVG)

![Heights & Distances](./diagrams/heights-distances.svg)

### Key Formula

$$\tan\theta = \frac{h}{d} \implies h = d \cdot \tan\theta$$

---

## 6. Related Topics (Obsidian links)

- [[Mensuration]] → uses $\pi r^2$, $\frac{1}{2}bh$
- [[Polity]] → cross-subject revision
- [[Economics]] → $E = \frac{\Delta Q / Q}{\Delta P / P}$ (same ratio logic)

---

## 7. GeoJSON (coastal/lighthouse problems)

```geojson
{
  "type": "FeatureCollection",
  "features": [
    { "type": "Feature", "properties": { "name": "Lighthouse (height h)" }, "geometry": { "type": "Point", "coordinates": [72.88, 19.08] } },
    { "type": "Feature", "properties": { "name": "Observer (distance d)" }, "geometry": { "type": "Point", "coordinates": [72.92, 19.05] } }
  ]
}
```

---

## 8. Practice Problem (KaTeX)

**Q:** A building is observed from a point 50 m away. Angle of elevation = $30°$. Find height.

$$h = d \cdot \tan\theta = 50 \times \tan 30° = 50 \times \frac{1}{\sqrt{3}} = \frac{50}{\sqrt{3}} \approx 28.9 \text{ m}$$   

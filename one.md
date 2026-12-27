# SSC CGL – Notes

---

## 1. Polity (Mermaid)

```mermaid
graph TD
    A[President] --> B[Parliament]
    B --> C[LS: 552]
    B --> D[RS: 245]
    C --> E[Money Bill ✅]
    D --> F[Money Bill ❌]
```

```mermaid
mindmap
  root((India))
    North
      Delhi
      Punjab
      UP
    West
      Rajasthan
      Gujarat
      MP
    South
      KA
      TN
      AP
```

---

## 2. Geography (GeoJSON)

### Important Passes

```geojson
{
  "type": "FeatureCollection",
  "features": [
    { "type": "Feature", "properties": { "name": "Khyber Pass" }, "geometry": { "type": "Point", "coordinates": [71.21, 34.04] } },
    { "type": "Feature", "properties": { "name": "Nathu La" }, "geometry": { "type": "Point", "coordinates": [94.71, 29.31] } },
    { "type": "Feature", "properties": { "name": "Bhor Ghat" }, "geometry": { "type": "Point", "coordinates": [73.18, 18.68] } },
    { "type": "Feature", "properties": { "name": "Thal Ghat" }, "geometry": { "type": "Point", "coordinates": [73.50, 18.62] } }
  ]
}
```

### Major Rivers

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": { "name": "Ganga" },
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [79.0, 30.8], [80.3, 30.4], [81.5, 28.5],
          [83.0, 26.8], [85.0, 26.0], [88.0, 25.0], [89.0, 25.3]
        ]
      }
    },
    {
      "type": "Feature",
      "properties": { "name": "Brahmaputra" },
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [92.0, 28.0], [90.5, 26.8], [89.5, 26.2], [88.5, 26.3]
        ]
      }
    }
  ]
}
```

---

## 3. Mensuration (2D)

| Shape | Symbol | Area | Perimeter / Circumference |
|-------|--------|------|---------------------------|
| Square | ■ | $A = a^2$ | $P = 4a$ |
| Rectangle | ▭ | $A = l \times b$ | $P = 2(l+b)$ |
| Triangle | △ | $A = \frac{1}{2}bh$ | $P = a+b+c$ |
| Equilateral △ | △ | $A = \frac{\sqrt{3}}{4}a^2$ | $P = 3a$ |
| Circle | ○ | $A = \pi r^2$ | $C = 2\pi r$ |
| Semicircle | ◗ | $A = \frac{1}{2}\pi r^2$ | $P = \pi r + 2r$ |
| Trapezium | ⏢ | $A = \frac{1}{2}(a+b)h$ | $P = a+b+c+d$ |
| Parallelogram | ⬠ | $A = b \times h$ | $P = 2(a+b)$ |
| Rhombus | ◇ | $A = \frac{1}{2}d_1 d_2$ | $P = 4a$ |
| Sector | ◔ | $A = \frac{\theta}{360}\pi r^2$ | $L = \frac{\theta}{360} \times 2\pi r$ |

### Heron's Formula

$$A = \sqrt{s(s-a)(s-b)(s-c)}, \quad s = \frac{a+b+c}{2}$$

---

## 4. Mensuration (3D)

| Shape | Symbol | Surface Area | Volume |
|-------|--------|-------------|--------|
| Cube | ▣ | $SA = 6a^2$ | $V = a^3$ |
| Cuboid | ▭ | $SA = 2(lb + bh + hl)$ | $V = l \times b \times h$ |
| Cylinder | ⊞ | $CSA = 2\pi rh$ | $V = \pi r^2 h$ |
| Cone | ⌂ | $CSA = \pi r l$ | $V = \frac{1}{3}\pi r^2 h$ |
| Sphere | ● | $SA = 4\pi r^2$ | $V = \frac{4}{3}\pi r^3$ |
| Hemisphere | ◗ | $CSA = 2\pi r^2$ | $V = \frac{2}{3}\pi r^3$ |

$$l_{cone} = \sqrt{r^2 + h^2}$$

---

## 5. Trigonometry

```
       P
       │
       │
       │ θ
       │╲
       │  ╲ H
       └─────┘
          B
```

### Ratios

| Ratio | Formula | Inverse |
|-------|---------|---------|
| $\sin\theta$ | $\dfrac{P}{H}$ | $\csc\theta = \dfrac{H}{P}$ |
| $\cos\theta$ | $\dfrac{B}{H}$ | $\sec\theta = \dfrac{H}{B}$ |
| $\tan\theta$ | $\dfrac{P}{B}$ | $\cot\theta = \dfrac{B}{P}$ |

### Identities

$$\sin^2\theta + \cos^2\theta = 1$$

$$1 + \tan^2\theta = \sec^2\theta$$

$$1 + \cot^2\theta = \csc^2\theta$$

### Standard Angles

| $\theta$ | $\sin\theta$ | $\cos\theta$ | $\tan\theta$ |
|----------|-------------|-------------|-------------|
| $0°$ | $0$ | $1$ | $0$ |
| $30°$ | $\frac{1}{2}$ | $\frac{\sqrt{3}}{2}$ | $\frac{1}{\sqrt{3}}$ |
| $45°$ | $\frac{1}{\sqrt{2}}$ | $\frac{1}{\sqrt{2}}$ | $1$ |
| $60°$ | $\frac{\sqrt{3}}{2}$ | $\frac{1}{2}$ | $\sqrt{3}$ |
| $90°$ | $1$ | $0$ | $\infty$ |

---

## 6. Economics

| Formula | Expression |
|---------|-----------|
| GDP | $GDP = C + I + G + (X - M)$ |
| GNP | $GNP = GDP + \text{Net Factor Income from Abroad}$ |
| CPI | $\text{CPI} = \frac{\text{Cost of basket (current)}}{\text{Cost of basket (base)}} \times 100$ |
| Elasticity | $E = \frac{\% \Delta Q}{\% \Delta P} = \frac{\Delta Q / Q}{\Delta P / P}$ |
| Money Multiplier | $m = \frac{1}{\text{CRR}}$ |
| Inflation | $\pi = \frac{CPI_2 - CPI_1}{CPI_1} \times 100$ |
| GDP per capita | $\text{GDPpc} = \frac{GDP}{\text{Population}}$ |

---

## 7. Notes (Obsidian-style)

### Parliament

- LS: 552 | RS: 245
- Money Bill → LS only
- Related: [[President]], [[RBI]]

| Fact | Detail |
|------|--------|
| LS term | 5 years |
| RS term | 6 years (1/3 every 2 yrs) |
| Money Bill | LS only |
| Art 368 | Constitutional Amendment |

### 1857 Revolt

- First war of independence
- Started: Meerut (May 10, 1857)
- Last: Kanpur (Nana Saheb)
- Related: [[Mughal Empire]], [[British Raj]]

---

## 8. Quick Revision (Mermaid Timeline)

```mermaid
timeline
    title Indian Monsoon
    June : SW monsoon hits Kerala
    July : Mumbai, Delhi
    August : Peak rainfall
    October : Retreats from North
    November : NE monsoon (TN)
```   

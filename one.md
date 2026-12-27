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

## 3. Math (ASCII Art)

### Trigonometry

```
      P
      │
      │
      │ θ
      │╲
      │  ╲ H
      │    ╲
      └─────┘
         B

  sin θ = P/H    cos θ = B/H    tan θ = P/B
```

### Mensuration

```
  Circle          Triangle          Trapezium
  ┌───────┐          /\             ┌───────┐
  │   r   │         /  \            /         \
  │  •───→│        / h  \          /     h     \
  └───────┘       /______\        /_____________\
                  b                a      b

  A = πr²         A = ½bh         A = ½(a+b)h
  C = 2πr         P = a+b+c
```

---

## 4. Notes (Obsidian-style)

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

## 5. Economics (KaTeX)

$$GDP = C + I + G + (X - M)$$

$$\text{Elasticity} = \frac{\% \Delta Q}{\% \Delta P} = \frac{\Delta Q / Q}{\Delta P / P}$$

$$\text{CPI} = \frac{\text{Cost of basket (current year)}}{\text{Cost of basket (base year)}} \times 100$$

$$\text{Money Multiplier} = \frac{1}{\text{CRR}}$$

---

## Quick Revision (Mermaid Timeline)

```mermaid
timeline
    title Indian Monsoon
    June : SW monsoon hits Kerala
    July : Mumbai, Delhi
    August : Peak rainfall
    October : Retreats from North
    November : NE monsoon (TN)
```   

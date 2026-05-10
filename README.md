# VisMan Furniture

Reusable 3D furniture components for VisMan scenes. All components use `context: threejs` and are composed from `box` and `cylinder` primitives.

## Components

### `chair`

Seat (flat box), 4 cylindrical legs, and a tall thin back rest. Optional arm rests on each side.

| Binding | Type | Description |
|---------|------|-------------|
| `seatColor` | string (hex) | Color for the seat and back rest |
| `legColor` | string (hex) | Color for the legs |
| `withArmrests` | boolean | Adds two horizontal arm boxes on each side |

### `table`

Flat table top and 4 legs. Top geometry switches between square and round.

| Binding | Type | Description |
|---------|------|-------------|
| `topColor` | string (hex) | Table top color |
| `legColor` | string (hex) | Leg color |
| `shape` | string | `"square"` (default) or `"round"` — round uses CylinderGeometry top |

### `sofa`

Wide seat cushion, tall back rest, two arm rests, 4 low block feet. Supports 1–3 visible back cushions.

| Binding | Type | Description |
|---------|------|-------------|
| `fabricColor` | string (hex) | Color for all upholstered surfaces |
| `cushionCount` | number (1–3) | Number of visible back cushions |

### `bed`

Large flat mattress, tall headboard, shorter footboard, and 4 corner legs. Optional pillow.

| Binding | Type | Description |
|---------|------|-------------|
| `frameColor` | string (hex) | Color for headboard, footboard, and legs |
| `mattressColor` | string (hex) | Mattress color |
| `withPillow` | boolean | Adds a flattened box pillow near the headboard |

### `shelf`

Vertical back panel, 3–5 horizontal shelf boards, and side panels. Optional book spines on shelves.

| Binding | Type | Description |
|---------|------|-------------|
| `woodColor` | string (hex) | Color for all wood surfaces |
| `shelfCount` | number (3–5) | Number of horizontal shelves |
| `withBooks` | boolean | Adds thin colored box book spines on each shelf |

## Demo Scenes

- **`scenes/living-room-demo.yaml`** — A living room layout with a sofa, coffee table, two chairs, and a shelf against the back wall. Warm lighting.
- **`scenes/furniture-showroom-demo.yaml`** — All 5 furniture pieces arranged in a clean white showroom row, each with a canvas label. Neutral studio lighting.

## Usage — `componentRef` import example

```yaml
objects:
  - id: my-chair
    from:
      githubUser: ask-q-ai
      repo: visman-marketplace
      path: packages/visman-furniture/components/furniture.yaml
      name: chair
    position:
      x: 0
      y: 0
      z: 0
    bindings:
      seatColor: "#D2691E"
      legColor: "#4A3520"
      withArmrests: true
```

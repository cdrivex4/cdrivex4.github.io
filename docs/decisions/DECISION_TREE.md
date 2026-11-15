# cdrivex4page: Living Architectural Decision Tree (ADT) & Pivot Playbook

> **Repository**: [cdrivex4.github.io](https://github.com/cdrivex4/cdrivex4.github.io.git)  
> **Governing Standard**: [`AGY-FOUNDRY-ARCH-008`](https://github.com/cdrivex4/agent-foundry)  
> **Status**: Living Document (Updated 2026-11-15)  

---

## 1. Deterministic Ingestion Entrypoint

```
README.md (Gateway)
   └── docs/decisions/DECISION_TREE.md (This Playbook: Active Paths, Walls & Pivots)
```

- 🏠 **Return to Gateway**: [`../../README.md`](../../README.md)
- 🌐 **Live Website**: [https://cdrivex4.github.io/](https://cdrivex4.github.io/)

---

## 2. Living Decision Trees by Subsystem

### Subsystem 1: Web Tech Stack & Client-Side Hydration

```mermaid
flowchart TD
    StackGoal["Goal: Instant First Contentful Paint (< 200ms) on Mobile 4G"] --> Path1A["Path 1A: React / Next.js / Astro Framework"]
    Path1A -->|Hit Wall: JS bundle overhead > 150KB, hydration lag on mobile| Pivot1["Pivot Checkpoint"]
    Pivot1 --> Path1B["Path 1B: Pure Vanilla HTML5 + CSS3 + Native ES6 (ACTIVE)"]
    Path1B --> SuccessStack["0ms Hydration, Zero Build Step, Sub-50ms Load"]
```

#### Node Rules & Failure Triggers:
* **The Wall on Path 1A**: Complex build pipelines, Node dependencies, and JavaScript bundle download delays on mobile networks.
* **The Pivot to Path 1B**: Native web platform features (CSS Custom Properties, Flexbox/Grid, CSS `backdrop-filter`).

---

### Subsystem 2: High-Contrast Legibility Over Living Canvas

```mermaid
flowchart TD
    VisualGoal["Goal: Dynamic Living Scenic Backdrop + 100% Text Legibility"] --> Path2A["Path 2A: Direct Text Overlay on Sky/Grass Canvas"]
    Path2A -->|Hit Wall: White clouds & sun flare wash out white text on mobile| Pivot2["Pivot Checkpoint"]
    Pivot2 --> Path2B["Path 2B: Frosted Glass Panel Containers (ACTIVE)"]
    Path2B --> SuccessVisual["High Contrast Text (e2e8f0) + 16px Blur Frosted Frame"]
```

#### Node Rules & Failure Triggers:
* **The Wall on Path 2A**: Cloud animations drifting behind Curtis Hoareau's name and stats made text unreadable without artificial dark drop-shadows.
* **The Pivot to Path 2B**: All primary typography, stats, and section headers are wrapped in semi-transparent frosted glass containers (`rgba(10, 29, 56, 0.85)` + `backdrop-filter: blur(16px)`).

---

### Subsystem 3: Public Visibility & Zero-404 Discipline

```mermaid
flowchart TD
    VisGoal["Goal: Authoritative Portfolio Showcase Without Information Leaks"] --> Path3A["Path 3A: Direct Links to All Active Repositories"]
    Path3A -->|Hit Wall: Private repos (Foundry) or unreleased tools cause 404s| Pivot3["Pivot Checkpoint"]
    Pivot3 --> Path3B["Path 3B: Strict Visibility Gating + .soon-label Tags (ACTIVE)"]
    Path3B --> SuccessVis["Zero 404 Errors, Private Repos 100% Protected"]
```

#### Node Rules & Failure Triggers:
* **The Wall on Path 3A**: Links pointing to private repositories return GitHub 404 pages to external visitors.
* **The Pivot to Path 3B**:
  * Unreleased projects display plain text headers accompanied by styled `.soon-label` badges.
  * Agent Foundry infrastructure is strictly excluded from public display.

---

## 3. Strict File Size Budget

* 🟢 **Healthy (≤ 250 lines)**: Modular CSS component files, micro-scripts.
* 🟡 **Warning (250 – 400 lines)**: Evaluate splitting styles/scripts.
* 🔴 **Hard Ceiling (> 450 lines)**: Mandatory split.

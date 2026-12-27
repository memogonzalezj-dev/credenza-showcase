# Credenza | Product Case Study & UX Architecture

<p>
  <img src="https://hollowfieldco.com/credenza/assets/icon.png" alt="Credenza icon" width="72" align="left" hspace="14" />
  <strong>Your Apple Music, on the shelf. Organize the albums you actually love into wooden Vinyl Crates, 3-row Cassette Wall Cases, and brushed-aluminum 1990s CD Racks with tactile players and private iCloud sync.</strong><br/>
  <a href="https://hollowfieldco.com/credenza/">Product Page (Coming Soon)</a> ·
  <a href="https://hollowfieldco.com/about/">Built by Guillermo Gonzalez Jimenez</a>
</p>

<br clear="left"/>

> **Note:** Source code for Credenza is private (currently in App Store review). This repository documents the UX design philosophy, MusicKit + CloudKit architecture, and product decisions.

---

### Screenshots

| Your Shelves | Format Grids | Turntable | Tape Deck | 1990s CD Deck |
|---|---|---|---|---|
| <img src="https://hollowfieldco.com/credenza/assets/home.jpg" width="150" alt="Your Shelves"/> | <img src="https://hollowfieldco.com/credenza/assets/grid.jpg" width="150" alt="Format Grids"/> | <img src="https://hollowfieldco.com/credenza/assets/vinyl.jpg" width="150" alt="Turntable"/> | <img src="https://hollowfieldco.com/credenza/assets/cassette.jpg" width="150" alt="Tape Deck"/> | <img src="https://hollowfieldco.com/credenza/assets/cd.jpg" width="150" alt="CD Deck"/> |

---

### Product Problem

Streaming apps optimize for endless algorithmic feeds rather than intentional album listening. Listeners lose the spatial memory and tactile joy of owning a curated shelf of records, tapes, and CDs.

**Product goal:** Build a focused, tactile companion layer over Apple Music that treats albums like physical objects you arrange, flip through, and listen to front to back.

---

### Architecture Overview

```mermaid
flowchart LR
    A["Apple MusicKit Catalog & Playback"] --> B["Credenza Shelf & Format Engine (SwiftUI)"]
    B --> C["Tactile Players (Turntable, Tape Deck, 1990s CD Deck) + Haptics"]
    B --> D["Private iCloud Sync (iPhone & iPad)"]
```

---

### Product & UX Decisions

- **Live Format Morphing:** Switch any shelf or active player between Vinyl, Cassette, and CD without interrupting playback.
- **Zero-Backend Privacy:** Built entirely on Apple MusicKit and the user's private iCloud database, with no accounts, servers, or analytics.
- **Built-In Demo Mode:** Anyone can explore every shelf, format switch, and player before linking an Apple Music subscription.
- **Simple Pricing:** `$1.99` one-time purchase, no subscriptions, no ads.

---

[Explore Credenza](https://hollowfieldco.com/credenza/) · [Guillermo's AI PM Profile](https://hollowfieldco.com/about/)

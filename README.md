# 🕰️ Everloom – Personal Memory Vault Application

> *"Weaving today's memories into tomorrow's legacy."*

Everloom is a UI/UX design project for a personal memory and digital legacy platform: one warm, organized space to preserve letters, photos, videos and voice notes for loved ones.

**Category:** UI/UX Design  |  **Tool:** Figma  |  **Approach:** User-centred design

🔗 **[View the Figma Design](https://www.figma.com/design/jVeGFb1nhYtHJYQykhk675/Everloom---Personal-Memory-Vault-Application--UI-UX-Design-?node-id=0-1)**

---

## 📑 Table of Contents

- [Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Proposed Solution](#-proposed-solution)
- [Objectives](#-project-objectives)
- [Target Users](#-target-users)
- [Key Features](#-key-features)
- [Application Modules](#-application-modules)
- [Design Approach](#-uiux-design-approach)
- [Design Specifications](#-design-specifications)
- [Colour Palette and Typography](#-colour-palette-and-typography)
- [Tools Used](#️-tools-used)
- [User Journey](#-user-journey-and-navigation-flow)
- [Prototype](#-figma-prototype)
- [Screenshots](#️-screenshots)
- [Workflow](#-project-workflow)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

---

## 🌿 Project Overview

Everloom turns scattered personal memories into an organized digital vault. The design covers capturing memories, browsing them, assigning them to recipients and setting the conditions for their future release.

## ❓ Problem Statement

Meaningful photographs, videos, voice recordings and letters are often spread across devices and platforms. This makes them difficult to organize, preserve and intentionally share with loved ones in the future.

## 💡 Proposed Solution

A centralized memory vault concept that brings together:

- Memory creation in multiple formats
- A timeline and a categorized vault
- Recipient management
- Trusted-contact verification and release conditions
- Privacy and account settings

## 🎯 Project Objectives

- Create a centralized space for preserving personal memories.
- Help users organize and revisit meaningful moments.
- Support letters, photos, videos and voice notes in one interface.
- Explore recipient management and controlled access.
- Design privacy-focused memory management.
- Deliver an elegant and emotionally meaningful experience.

## 👥 Target Users

| User Group | Need |
|---|---|
| Parents | Leave letters and messages for their children |
| Families | Keep shared memories in one place |
| Individuals planning a digital legacy | Decide who receives what, and when |
| Memory keepers | Organize photos, videos and voice notes |

## ✨ Key Features

| Feature | Description |
|---|---|
| 🗄️ Memory Vault | Card-based library with search and category filters |
| 🧵 Memory Timeline | Dated memories arranged along a vertical timeline |
| ✍️ Letter Writing | Text editor with a 2500-character counter |
| 🎙️ Voice Notes | Recording screen with timer and confirmation state |
| 📷 Photo and Video | Capture screen with confirmation state |
| 👨‍👩‍👧 Recipients | Recipient list showing relationship and assigned memory count |
| 🤝 Trusted Contact | Verify and Verified states |
| ⏳ Release Conditions | Trusted-contact verification, specific date or 12-month inactivity |
| 🔐 Privacy and Security | Encryption status, data download and account deletion options |

## 🧩 Application Modules

| # | Screen (Figma frame) | Purpose | Main Elements |
|---|---|---|---|
| 1 | Splash | Introduce the brand | Logo, tagline, **Get Started** |
| 2 | Home Dashboard | Revisit recent memories | Greeting, timeline, navigation bar |
| 3 | The Vault | Browse saved memories | Search bar; All, Letters, Voice, Photos and Videos filters; memory cards with lock icons |
| 4 | Add a Memory | Choose a memory type | Write a Letter, Record a Voice Note, Add Photo/Video, Get Help Writing |
| 5 | Letter Page | Compose a letter | Writing area, character counter, **Create** |
| 6 | Letter Page – Success | Confirm creation | Success message |
| 7 | Audio | Record a voice note | Waveform, timer, stop button, success message |
| 8 | Photo & Video | Capture media | Camera illustration, success message |
| 9 | Family & Recipients | Manage recipients | Recipient cards, **Add a Recipient**, release conditions summary |
| 10 | Add Recipient | Enter recipient details | Input panel, **Create** |
| 11 | Add Recipient – Success | Confirm the new recipient | Success message |
| 12 | Settings | Manage legacy and privacy | Trusted contact, release toggles, privacy options |
| 13 | Settings – Verified | Show verification result | **Verified** status |

## 🎨 UI/UX Design Approach

- **Emotion first:** warm textures, soft backgrounds and heritage-inspired accents.
- **Simple hierarchy:** one primary task per creation screen.
- **Consistent navigation:** top bar with Home, Vault, Family and Settings on the main screens.
- **Clear feedback:** success states for letters, recordings, captures, recipients and verification.
- **Scannable content:** cards, timelines and grouped settings panels.

## 📐 Design Specifications

| Property | Value |
|---|---|
| Frame size | 1440 × 1024 px |
| Total screens | 13 |
| Platform layout | Desktop |
| Prototype start | Splash screen |
| Main transition | Smart Animate |
| Interactions | Click, drag, hover and scroll-to |

## 🖌️ Colour Palette and Typography

### Colours

| Colour | Hex | Usage |
|---|---|---|
| Black | `#000000` | Navigation bar, text |
| White | `#FFFFFF` | Panels, cards, navigation text |
| Charcoal | `#2B2A28` | Dark text |
| Heritage Gold | `#C89B3C` | Avatars and accents |
| Warm Tan | `#B69B73` | Timeline elements |
| Cream | `#FAF6F0` | Soft surfaces |
| Slate | `#7A8B99` | Secondary text and filters |
| Soft Grey | `#D9D9D9` | Cards and buttons |
| Terracotta | `#B5533C` | Destructive action |
| Sand | `#D7B58B` | Success banners |

### Typography

| Typeface | Role |
|---|---|
| **Playfair Display** | Headings and elegant text |
| **Inter** | Interface text, labels and buttons |
| **Akronim** | Navigation bar and brand name |
| **Ancizar Serif, Tiro Devanagari Hindi, Aguafina Script** | Occasional accent text |

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Figma | UI design |
| Figma Prototyping | Screen navigation and interactions |

## 🗺️ User Journey and Navigation Flow

```mermaid
flowchart TD
    A[Splash] -->|Get Started| B[Home Dashboard]
    B --> C[The Vault]
    B --> D[Family and Recipients]
    B --> E[Settings]
    B -->|Arrow drag| F[Add a Memory]
    F --> G[Letter Page]
    G -->|Create| H[Letter Success]
    F --> I[Audio Recording]
    F --> J[Photo and Video]
    H --> F
    I --> F
    J --> F
    D -->|Add a Recipient| K[Add Recipient]
    K -->|Create| L[Recipient Success]
    L --> F
    E -->|Verify| M[Settings Verified]
```

## 🔗 Figma Prototype

**[Open Everloom in Figma](https://www.figma.com/design/jVeGFb1nhYtHJYQykhk675/Everloom---Personal-Memory-Vault-Application--UI-UX-Design-?node-id=0-1)**

To preview: open the file, select the **Splash** frame and click **Present ▶**.

## 🖼️ Screenshots

| Splash | Home Dashboard |
|---|---|
| ![Splash](screenshots/01-splash.png) | ![Home Dashboard](screenshots/02-home.png) |

| Add a Memory | The Vault |
|---|---|
| ![Add a Memory](screenshots/03-add-memory.png) | ![The Vault](screenshots/04-vault.png) |

| Family & Recipients | Settings |
|---|---|
| ![Family and Recipients](screenshots/05-family.png) | ![Settings](screenshots/06-settings.png) |

| Letter Page | Voice Recording |
|---|---|
| ![Letter Page](screenshots/07-letter.png) | ![Voice Recording](screenshots/08-audio.png) |

| Photo & Video | Add Recipient |
|---|---|
| ![Photo and Video](screenshots/09-photo-video.png) | ![Add Recipient](screenshots/10-add-recipient.png) |

## 🔄 Project Workflow

| Stage | Focus |
|---|---|
| 1. Research | Understand the problem and user needs |
| 2. Information Architecture | Organize content and features |
| 3. User Flow | Define navigation paths |
| 4. Wireframing | Plan screen structure |
| 5. UI Design | Build the visual interface |
| 6. Prototyping | Connect screens and interactions |

## 🚀 Future Enhancements

- Mobile and tablet layouts
- Screens for the **Get Help Writing** option
- Detail view for each memory
- Working states for vault search and filters
- Reusable component library and wider Auto Layout use
- Accessibility review for contrast and text size
- Application development with secure storage and authentication

## 👩‍💻 Author

**Shamira Shaheen S**
Final-year Computer Science and Design student, Sona College of Technology

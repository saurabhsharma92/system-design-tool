# System Design Tool

An iOS app for mastering system design interviews through hands-on practice, curated articles, and AI-powered feedback.

Built for engineers preparing for Staff/Senior-level interviews at top tech companies.

---

## Features

### Interactive Design Canvas
Build system architectures by dragging and connecting components on a freeform canvas.

- **Block palette** — Servers, databases (RDBMS, NoSQL), caches, API gateways, CDNs, reverse proxies, file storage, read/write replicas
- **Connect mode** — Draw directional arrows between components; long-press arrows to reverse, make dotted (async), or curved
- **Scaling** — Mark any component as horizontally scaled (x3 instances) or vertically scaled
- **Naming** — Give components meaningful names (e.g. "Tweet Server", "Feed Cache") with visual badges for unnamed servers
- **Resizable gateways** — API Gateway and Reverse Proxy blocks are draggable-resizable to visually span multiple backend services
- **Validation** — Submit your design and get scored against the expected solution with F1-based component and connection matching
- **AI feedback** — Gemini-powered analysis explains what's missing, what's extra, and how to improve
- **Attempt history** — Review past submissions and track progress across difficulty levels

### Curated Articles
Deep-dive technical articles rendered in a beautiful in-app reader.

- **Topics** — Chat systems, distributed file storage, caching strategies, CDNs, consistent hashing, back-of-envelope calculations, AI/ML concepts
- **Rich rendering** — WKWebView with custom CSS, Mermaid diagrams, syntax-highlighted code blocks, styled callout boxes, responsive tables
- **AI tools** — Summarize any article, get an ELI5 explanation, or chat with an AI about the content
- **Offline access** — Articles auto-cache on first open; subsequent reads are instant from disk

### Blog Aggregator
RSS feeds from top engineering blogs, organized by company.

- **Sources** — Netflix, Uber, Airbnb, Meta, Google, Stripe, and more
- **Smart caching** — Feed content cached locally with SHA-based change detection
- **In-app reader** — Opens articles in a Safari-style modal browser

### Flashcards
Spaced-repetition study cards for system design concepts.

- **Categories** — Databases, networking, distributed systems, caching, and more
- **Progress tracking** — Cards track mastery level across study sessions

### Authentication & Security
- **Sign in** with Google or Apple
- **Guest mode** with restricted AI features
- **Biometric lock** — Face ID / Touch ID gate on app launch
- **Privacy consent** — GDPR-compliant consent flow before any data collection

---

## Architecture

```
Views (SwiftUI)
  |
  v
Stores (@Published ObservableObject, @MainActor)
  |
  v
Services (Swift actor — thread-safe, no manual locking)
  |
  v
External APIs
  - GitHub Raw Content (articles, blogs, flashcards)
  - Firebase Auth
  - Firebase AI / Gemini
  - RSS Feeds
```

**Unidirectional data flow** — Views bind to store properties, stores call services, services handle all network/IO.

### Content Pipeline

Articles are authored in Markdown and automatically converted to HTML via a GitHub Action:

```
Author writes .md  →  Push to main  →  GitHub Action (marked.js)  →  .html committed
                                                                         |
                                                                         v
                                                            App fetches .html via GitHub Raw API
                                                                         |
                                                                         v
                                                            WKWebView renders with injected CSS + Mermaid.js
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| UI | SwiftUI (iOS 17+) |
| Auth | Firebase Auth (Google + Apple Sign-In) |
| AI | Firebase AI / Gemini |
| Content | GitHub Raw API + local caching |
| Diagrams | Mermaid.js (rendered in WKWebView) |
| Article Rendering | WKWebView + custom CSS + marked.js |
| Blog Feeds | RSS/Atom parsing |
| CI/CD | GitHub Actions (article conversion, Firestore sync) |

---

## Screenshots

> Screenshots coming soon.

<!--
Place screenshots in the `assets/` directory and reference them here:
![Design Canvas](assets/canvas.png)
![Article Reader](assets/article-reader.png)
![Blog Feed](assets/blogs.png)
-->

---

## Contributing

This is a personal project. The source code is in a private repository.

If you'd like to contribute articles or report issues, feel free to open an issue on this repo.

### Writing Articles

Articles are written in Markdown with a few extensions:

- **Mermaid diagrams** — Use fenced code blocks with `mermaid` language tag
- **Callout boxes** — Use GitHub-style alerts: `> [!TIP]`, `> [!NOTE]`, `> [!WARNING]`, `> [!IMPORTANT]`
- **Tables** — Standard GFM pipe tables

---

## License

All rights reserved. This repository contains public documentation and presentation materials only. The app source code is proprietary.

---

## Contact

Built by [Saurabh Sharma](https://github.com/saurabhsharma92)

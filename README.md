# 🪐🚀 SafetyEssentials Labs — Landing Page (Astro)

This is the landing page for **SafetyEssentials Labs**, built with **Astro** for performance, smaller bundle sizes, and island-based interactivity.

## 🛠️ Technology Stack

| Tool | Purpose |
| --- | --- |
| **Astro 5** | Static site framework with island architecture |
| **React 19** (`@astrojs/react`) | Interactive islands (wallet CTA, escrow card, tabs, stepper) |
| **Motion** (`motion`) | Scroll / hover / spring animations in the How It Works stepper |
| **astro-icon** + `@iconify-json/lucide` | Lucide icons inside `.astro` components |
| **lucide-react** | Lucide icons inside React components |
| **@stellar/freighter-api** | Connects the visitor's Freighter (Stellar) wallet |
| **CSS** | Design tokens in `theme.css` + per-section stylesheets / scoped `<style>` blocks |

## 🚀 Getting Started

### Prerequisites
- Node.js >= 18.20.8 (required by Astro 5)

### Installation

```bash
cd SafetyEssentials-Labs
npm install
```

### Environment variables (optional)

| Variable | Used by | Description |
| --- | --- | --- |
| `GITHUB_TOKEN` | `Contributors.astro` | Fetched from the GitHub API at build time. A token avoids the unauthenticated rate limit (60 req/h). Without it the section still renders, it may come back empty. |

```bash
# SafetyEssentials-Labs/.env
GITHUB_TOKEN=ghp_xxx
```

### Development

```bash
# Start the dev server (default: http://localhost:4321)
npm run dev

# To use a different port:
npm run dev -- --port 3000
```

### Build & Preview

```bash
npm run build     # outputs static site to dist/
npm run preview
```

## 📁 Project Structure

```
SafetyEssentials-Labs/
├── astro.config.mjs
├── package.json
├── public/
│   ├── logo-64.png
│   ├── logo-240.png
│   ├── favicon.ico
│   └── apple-touch-icon.png
└── src/
    ├── env.d.ts
    ├── pages/
    │   ├── index.astro       # Page 1: Hero, OurPromise, BookWithEscrow
    │   ├── more.astro        # Page 2: Features, Security, Contributors, FAQ, FinalCTA
    │   └── es/
    │       └── index.astro   # Spanish page 1
    ├── layouts/
    │   ├── Landing.astro     # Page 1 layout (keeps the rusty building)
    │   └── LandingMore.astro # Page 2 layout
    ├── components/
    │   ├── Navbar.astro
    │   ├── ThemeToggle.astro
    │   ├── Hero/
    │   │   ├── HeroSection.astro
    │   │   ├── CTAButtons.astro
    │   │   └── EscrowCard.tsx       ⚛ island
    │   ├── OurPromise.astro
    │   ├── ConnectWalletCTA.tsx     ⚛ island
    │   ├── Features/
    │   │   ├── DiscoverSafeTrust.astro
    │   │   ├── KeyBenefits.astro
    │   │   └── CategoryTabs.jsx     ⚛ island
    │   ├── HowItWorks/
    │   │   ├── HowItWorksSection.astro
    │   │   └── Stepper.jsx          ⚛ island
    │   ├── BookWithEscrow/
    │   │   ├── BookWithEscrow.astro
    │   │   └── BookingShowcase.tsx  ⚛ island
    │   ├── SecuritySection.astro
    │   ├── SecurityCard.astro
    │   ├── Contributors.astro
    │   ├── FinalCTA.astro
    │   └── Footer.astro
    └── styles/
        ├── theme.css
        ├── glass.css
        └── ...
```

## 🔍 About SafetyEssentials Labs

**SafetyEssentials Labs** is a decentralized P2P escrow platform that brings security and transparency to booking and rental transactions. Built on the **Stellar blockchain** via Soroban smart contracts, it protects both parties without relying on intermediaries.

### 🔒 How It Works

1. **Secure Deposits** – Funds are held in a smart contract until agreed conditions are met.
2. **Transaction Safety** – Once conditions are verified, funds are released transparently.
3. **Dispute Resolution** – Transparent, predefined rules govern dispute handling.

### 🌟 Why SafetyEssentials Labs?

- **🔐 Security** – Blockchain-backed escrow ensures funds are tamper-proof.
- **🌈 Transparency** – Every transaction is verifiable on-chain.
- **🌍 Decentralized Trust** – No intermediaries required.
- **⚙️ Automation** – From deposits to releases, the process is automated end-to-end.

## 🤝 Contributing

- Branch from `main` and open your PR against it.
- Make **atomic commits**: one logical change per commit with a clear message.
- Reference the issue you are closing in the PR description (`Closes #123`).

## 📜 License

© 2026 SafetyEssentials Labs. Released under the [MIT License](https://opensource.org/license/MIT).

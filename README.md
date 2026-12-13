<p align="center">
  <img src="assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/react-tailwind

![npm version](https://img.shields.io/npm/v/@trapar-waves/react-tailwind)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/react-tailwind)
![License](https://img.shields.io/github/license/Trapar-waves/react-tailwind)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/react-tailwind)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/react-tailwind/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[中文](./readme/README-CN.md) | [日本語](./readme/README-JP.md) | [Русский язык](./readme/README-RU.md)

> Minimal React 19 + Tailwind CSS 4 starter built on Rsbuild, TypeScript, and Iconify.

![React Tailwind](assets/readme/hero.svg)

![React Tailwind preview](assets/readme/preview.jpeg)

## 🚀 Live demo

[trapar-waves.github.io/react-tailwind](https://trapar-waves.github.io/react-tailwind/)

![Features](assets/readme/headers/features.svg)

- **Modern UI Framework:** Built using React (v19) for a component-driven, declarative interface.
- **Utility-First Styling:** Employs Tailwind CSS v4 (`tailwindcss`) along with `@tailwindcss/postcss`, enabling flexible and rapid styling while maintaining consistency.
- **Fast Development Workflow:** Uses Rsbuild (`@rsbuild/core` and `@rsbuild/plugin-react`) for optimized builds and efficient development server performance.
- **Icon Support:** Includes `@iconify/json` and `@iconify/tailwind4` for scalable and customizable iconography.
- **Type Safety:** Utilizes TypeScript (v5.9.x) to enhance code reliability and provide robust type checking during development.
- **Focus on Code Quality:** Includes ESLint with `@antfu/eslint-config` for linting and enforcing best practices in the codebase.
- **Git Hooks:** Integrated `husky` and `lint-staged` for pre-commit checks.

![Tech Stack](assets/readme/headers/tech-stack.svg)

- **Framework/Library:** React (v19)
- **Styling:** Tailwind CSS (`tailwindcss`)
- **Build Tool:** Rsbuild (`@rsbuild/core`)
- **Language:** TypeScript (v5.9.x)
- **CSS Processing:** PostCSS with `@tailwindcss/postcss`
- **Linting:** ESLint with `@antfu/eslint-config`
- **Iconography:** Iconify (`@iconify/json`, `@iconify/tailwind4`)

See the [package.json](./package.json) for a full list of dependencies.

![Getting Started](assets/readme/headers/getting-started.svg)

### Prerequisites

- Node.js >= 24
- pnpm, npm, or bun

### Installation

```bash
pnpm create trapar-waves
```

Alternative package managers:

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

Then pick the `react-tailwind` template, install dependencies with `pnpm install`, and start with `pnpm dev`.

![Project Structure](assets/readme/headers/project-structure.svg)

```
├── public/           # Static assets
├── src/              # Source code
│   ├── App.css       # Global styles and Tailwind imports
│   ├── App.tsx       # Main application component
│   └── index.tsx     # Entry point
├── rsbuild.config.ts # Rsbuild configuration
├── tsconfig.json     # TypeScript configuration
├── eslint.config.js  # ESLint configuration
└── package.json      # Project dependencies and scripts
```

## 🧹 Checklist

- [ ] Update `name` and `description` in `package.json`
- [ ] Replace the page title and favicon
- [ ] Change the copyright holder in `LICENSE`
- [ ] Delete `release.yml` (it publishes to npm) and any `pages.yml` you do not need
- [ ] Set `BASE_PATH` when deploying under a sub-path
- [ ] Remove the demo data

## 🧭 Which template?

| Template | Choose it when you need |
|---|---|
| React Tailwind | the smallest React + Tailwind base |
| React Mantine Tailwind | ready-made Mantine components plus Tailwind utilities |
| React TanStack | type-safe routing and server-state caching |
| React Ant Design Pro | an enterprise admin or dashboard shell |
| React Three MapLibre | 3D maps on MapLibre |
| React VisGL MapLibre | large-scale geospatial visualisation with Deck.gl |
| Vue Tailwind | a minimal Vue 3 base |
| CLI Template | a Node CLI with bundling and colored logs |
| LLM Template | a typed AI app with tests |

![Contributing](assets/readme/headers/contributing.svg)

Contributions are welcome and greatly appreciated! Please follow these steps to contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

![License](assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 Author

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub Profile:** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 Links

- **Repository:** https://github.com/Trapar-waves/react-tailwind
- **Issues:** https://github.com/Trapar-waves/react-tailwind/issues
- **Website:** https://trapar-waves.github.io/website/
- **Docs:** https://trapar-waves.github.io/website/docs/

---

Named after the trapar waves of Eureka Seven — we just build templates that ride them.

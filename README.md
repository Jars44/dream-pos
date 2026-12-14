# DreamsPOS - Sistem Point of Sale

> **Exploration Project**
>
> This repository is a personal exploration project. I built it to try ideas out and learn in public, so expect unfinished edges and changing directions. It is not maintained as a finished product.

![Next.js](https://img.shields.io/badge/Next.js-16.2.4-black?style=flat&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=flat&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?style=flat&logo=tailwind-css)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-vega-black?style=flat&logo=shadcn)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## Description

DreamsPOS is a point of sale (POS) dashboard for modern businesses, built with Next.js 16.2.4, React 19.2.4, and TypeScript 5. It covers inventory management, sales tracking, customer data, report generation, and business analytics, aimed at retail stores, supermarkets, warehouses, and e-commerce businesses. The app includes a dashboard with real-time metrics and low stock alerts, email and password authentication plus Facebook, Google, and Apple social login, and PDF and Excel export with pagination, search, and filtering.

## Project Contents

- `src/app/dashboard/inventory/`: 12 inventory pages named Products, Create, Low Stocks, Expired, Category, Sub Category, Brands, Units, Variant Attributes, Warranties, Print Barcode, and Print QR Code.
- `src/app/auth/`: Authentication pages for sign-in and registration.
- `src/app/dashboard/`: Dashboard and the inventory module.
- `src/app/page.tsx`: Home page that redirects to auth.
- `src/app/layout.tsx`: Root layout with font and theme setup.
- `src/app/globals.css`: Tailwind imports and design tokens at lines 51-84, covering colors, fonts, radius, and dark mode. The design uses Nunito Sans, Orange #FE9F43, and Navy #092C4C.
- `src/components/ui/`: shadcn/ui primitives in vega style based on Radix UI, 17+ components installed. Component variants use Class Variance Authority (CVA), icons come from Lucide React, and animation utilities come from tw-animate-css.
- `src/components/shared/`: Layout components named Header, Sidebar, and Footer.
- `src/components/auth/`: Auth wrapper component.
- `src/lib/auth-context.tsx`: Authentication context and hooks, plus the auth flow implementation details.
- `src/lib/mock-data.ts`: Mock product and entity data, with the interfaces and data structures for all entities.
- `src/lib/sidebar-data.ts`: Sidebar navigation configuration and the full menu setup.
- `src/lib/utils.ts`: The `cn()` utility built on clsx and tailwind-merge.
- `src/__tests__/`: Unit and integration tests, 54 tests with about 75% coverage. Test files use `*.test.tsx` for components and `*.test.ts` for utilities, follow a `describe`, `it`, `expect` structure, mock external parts with `vi.mock()`, prefer `getByRole`, `getByLabelText`, and `getByText` for accessibility, and use `fireEvent` or `userEvent` from `@testing-library/user-event`.
- `public/`: Static assets such as images, icons, and the logo, including product images PT001-PT010, brand logos, user avatars 01-10, and UI icons.
- `AGENTS.md`: Front-end agent blueprint using the TAO protocol, with feature specifications and constraints.
- `CLAUDE.md`: Project guidance file at the repository root.
- `Design System Documentation.md`: Design system documentation for the project.
- `.github/copilot-instructions.md`: GitHub Copilot guidance for this repository.
- `CONTRIBUTING.md`: Contribution process, code conventions, quality checks, and commit message rules.
- `LICENSE`: MIT License text for this project.
- `package.json`: Project name dream-pos, version 0.1.0, scripts, and dependencies including Next.js 16.2.4, React 19.2.4, Tailwind CSS 4, ESLint 9, PostCSS, Sonner toast notifications, and the TypeScript compiler.
- `next.config.ts`: Next.js configuration.
- `tsconfig.json`: TypeScript configuration.
- `components.json`: shadcn/ui configuration.
- `postcss.config.mjs`: PostCSS configuration.
- `eslint.config.mjs`: ESLint configuration.
- `vitest.config.ts`: Vitest configuration for unit and integration tests.

There is no `/docs` folder yet. Inline documentation lives in the files listed above, including `src/app/globals.css`, `src/components/ui/`, `AGENTS.md`, `src/lib/mock-data.ts`, `src/lib/sidebar-data.ts`, `src/lib/auth-context.tsx`, `src/components/shared/`, and `src/__tests__/`. The `src/` tree holds about 52 TypeScript and React files including the test suite.

## Project Structure

```text
dream-pos/
├── .github/
├── .gitignore
├── AGENTS.md
├── bun.lock
├── CLAUDE.md
├── CODE_OF_CONDUCT.md
├── components.json
├── CONTRIBUTING.md
├── Design System Documentation.md
├── eslint.config.mjs
├── LICENSE
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── public/
├── README.md
├── SECURITY.md
├── src/
│   ├── __tests__/
│   ├── app/
│   ├── components/
│   ├── lib/
│   └── store/
├── tsconfig.json
└── vitest.config.ts
```

## Running the Project

Prerequisites: Node.js 18.0.0 or later for Next.js 16, Bun 1.0.0 or later or npm 9 or later, on Linux, macOS, or Windows with bash or WSL.

```bash
# Using Bun (recommended for faster performance)
bun install

# Or using npm
npm install
```

```bash
# Start dev server (Turbopack)
bun run dev

# Or with npm
npm run dev
```

Open the browser at http://localhost:3000.

```bash
# Build for production
bun run build

# Or with npm
npm run build

# Start production server
bun run start

# Or with npm
npm run start
```

The production build is also served at http://localhost:3000.

Default login credentials for local exploration are Email: `admin@gmail.com` and Password: `admin`.

Tests use Vitest and React Testing Library for unit and integration tests. End-to-end testing with Playwright is planned for the future.

```bash
# Run the interactive test runner (watch mode)
bun run test
npm run test

# Run tests once (CI mode)
bun run test:run
npm run test:run

# Run tests with the browser UI
bun run test:ui
npm run test:ui

# Generate a coverage report
bun run test:coverage
npm run test:coverage
```

`bun run test` starts the interactive test runner in watch mode, `bun run test:run` runs tests once in CI mode, `bun run test:ui` opens tests with the browser UI, and `bun run test:coverage` writes a coverage report. Current output is about 75% statements for lib and components, with UI pages at about 52-63% and not yet complete. Coverage targets are at least 95% for library code in `lib/*` (current about 96%), at least 80% for UI components in `components/ui/*` (current about 82%), and at least 70% for pages in `app/**/page.tsx` (ongoing, current about 55%).

Before opening a pull request, run `bun run test:run`, `bun run test:coverage`, `bun run lint`, `bun run typecheck`, and `bun run build`. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full process.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.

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

DreamsPOS is a point of sale dashboard built as a front-end only Next.js app with Next.js 16.2.4, React 19.2.4, TypeScript 5, Tailwind CSS 4, and shadcn/ui. It targets retail stores, supermarkets, warehouses, and e-commerce businesses that need one screen for products, stock levels, categories, brands, and sales figures. The finished pages are the home dashboard and 12 inventory pages: Products, Create Product, Low Stocks, Expired, Category, Sub Category, Brands, Units, Variant Attributes, Warranties, Print Barcode, and Print QR Code.

Data stays in the browser. Product records start from the mock list in `src/lib/mock-data.ts`, and products added through the create form are kept by a Zustand store that persists to local storage. The sidebar names further areas such as Stock, Sales, Promo, Purchases, Finance & Accounts, Peoples, HRM, Reports, User Management, Content (CMS), Pages, and Settings, but those entries link to `#` for now. Treat them as navigation placeholders. Only Dashboard and Inventory have real routes.

## Project Contents

- `src/app/page.tsx`: Root route. It renders the sign-in page component directly.
- `src/app/auth/sign-in/page.tsx`: Sign-in form with email and password fields, a show or hide password toggle, a remember me checkbox, and a Forgot Password link pointing to `#`. The submit handler shows a Sonner success toast and routes to `/dashboard`. Facebook, Google, and Apple buttons sit below the form as visual social login options.
- `src/app/auth/register/page.tsx`: Register form with name, email, password, and confirm password fields, each with its own show or hide toggle, plus an agree to terms checkbox and the same three social buttons.
- `src/components/auth/auth-wrapper.tsx`: Shared frame for the auth screens. It centers a card over the `/auth.svg` decoration, shows the logo from `/images/logo.webp`, and prints the DreamsPOS copyright footer.
- `src/app/dashboard/page.tsx`: Dashboard home. It greets the signed in admin, shows a two month date range picker built with a popover calendar and `date-fns`, displays a dismissible low stock alert for the Apple Iphone 15 with an Add Stock link to the products page, and renders four metric cards for Total Sales, Total Sales Return, Total Purchase, and Total Purchase Return. The metric values are mock numbers written into the page.
- `src/app/dashboard/layout.tsx`: Dashboard shell. It places the Sidebar, Header, and Footer around the page content, adds the Sonner Toaster, and offsets the main column on large screens.
- `src/app/dashboard/inventory/products/page.tsx`: Product table backed by the Zustand product store. It supports text search over name, SKU, and brand, category and brand filter selects, column sorting, row checkboxes, pagination with a rows per page choice, and view, edit, and delete icon actions. Toolbar buttons carry the PDF and XLS icons from `public/images/icons/`.
- `src/app/dashboard/inventory/create-product/page.tsx`: Create product form built with React Hook Form, `zodResolver`, and a Zod schema. Required fields include product name (at least 3 characters), SKU, category, brand, a positive price, a positive integer quantity, unit, store, warehouse, selling type (defaults to `single`), sub category, barcode symbology, tax type, discount type, item code, warranty, and manufacturer, plus optional manufactured and expiry dates picked from calendar popovers. Submitting adds the product to the store with the creator set to Admin, shows a success toast, and routes back to the products page.
- `src/app/dashboard/inventory/low-stocks/page.tsx`: Low stock table with the usual search, filter, and pagination controls, plus a notify switch in the toolbar that tracks its own on or off state.
- `src/app/dashboard/inventory/expired/page.tsx`: Expired products table with search, filters, row selection, and pagination, for stock that has passed its expiry date.
- `src/app/dashboard/inventory/category/page.tsx`: Category table page with search, filter selects, checkboxes, add and edit actions, and pagination.
- `src/app/dashboard/inventory/sub-category/page.tsx`: Sub category table page with search, filter selects, checkboxes, and pagination.
- `src/app/dashboard/inventory/brands/page.tsx`: Brands table page with search, filter selects, checkboxes, add and edit actions, and pagination.
- `src/app/dashboard/inventory/units/page.tsx`: Units table page with search, filter selects, checkboxes, add and edit actions, and pagination.
- `src/app/dashboard/inventory/variant-attributes/page.tsx`: Variant attributes table page with search, filters, checkboxes, add and edit actions, and pagination.
- `src/app/dashboard/inventory/warranties/page.tsx`: Warranties table page with search, filters, checkboxes, and pagination.
- `src/app/dashboard/inventory/print-barcode/page.tsx`: Barcode printing page with a warehouse select (Main Warehouse, Secondary Warehouse, Main Store, Branch Store), a product search box, a table with Product, SKU, Code, and Qty columns, and switches for Show Store Name, Show Product Name, and Show Price.
- `src/app/dashboard/inventory/print-qrcode/page.tsx`: QR code printing page with the same warehouse select and search pattern, a table with Product, SKU, Code, Reference Number, and Qty columns, and a Reference Number switch.
- `src/components/ui/`: 21 shadcn/ui component files in vega style on Radix UI: `alert.tsx`, `avatar.tsx`, `badge.tsx`, `breadcrumb.tsx`, `button.tsx`, `calendar.tsx`, `card.tsx`, `checkbox.tsx`, `dropdown-menu.tsx`, `form.tsx`, `input.tsx`, `label.tsx`, `pagination.tsx`, `popover.tsx`, `radio-group.tsx`, `scroll-area.tsx`, `select.tsx`, `sonner.tsx`, `switch.tsx`, `table.tsx`, and `textarea.tsx`. Variants use Class Variance Authority (CVA), icons use Lucide React, and animation utilities come from tw-animate-css.
- `src/components/shared/Header.tsx`: Sticky dashboard header with a search input, a Freshmart or Supermarket dropdown, Add New and POS buttons, a US flag icon button, mail and bell icon buttons, a settings icon button, and the admin avatar.
- `src/components/shared/Sidebar.tsx`: Responsive sidebar that renders the groups from `src/lib/sidebar-data.ts`, highlights the current route, and collapses behind a menu button on small screens.
- `src/components/shared/Footer.tsx`: Dashboard footer with the copyright line and the credit line.
- `src/lib/sidebar-data.ts`: Navigation configuration for every sidebar group. Dashboard and the 12 Inventory entries carry real `href` routes. The remaining groups (Stock, Sales, Promo, Purchases, Finance & Accounts, Peoples, HRM, Reports, User Management, Content (CMS), Pages, and Settings) use `href` value `#`.
- `src/lib/mock-data.ts`: Mock catalog data. The `Product` interface defines `sku`, `name`, `category`, `brand`, `price`, `unit`, `qty`, and `createdBy`, and `productsData` holds 10 records from PT001 to PT010.
- `src/store/useProductStore.ts`: Zustand store for products. It starts from `productsData` and uses the persist middleware with the storage key `dreamspos-product-storage`, so products added in the create form survive a reload in the same browser.
- `src/store/useProducts.ts`: Client hook that reads the product list from the Zustand store for components that need it.
- `src/lib/auth-context.tsx`: Auth context with `login`, `logout`, and `useAuth`. The `login` function accepts the mock account listed in Running the Project, stores a mock token under the `dreamspos_auth_token` local storage key on success, and the hook tracks that key through a storage event listener. The provider is covered by tests and is not mounted in `src/app/layout.tsx`, and the sign-in page does not call it.
- `src/lib/utils.ts`: The `cn()` utility built on clsx and tailwind-merge.
- `src/app/layout.tsx`: Root layout. It loads Nunito Sans from Google Fonts, sets the page title to DreamsPOS - Point of Sale System, and applies the font and theme classes to the html element.
- `src/app/globals.css`: Tailwind imports (`tailwindcss`, `tw-animate-css`, and `shadcn/tailwind.css`) plus design tokens. Tokens cover light and dark colors, the sidebar palette, chart colors, and radius scale. The primary color is Orange #FE9F43, the navy accent used in the UI is #092C4C, and the sans font token points to Nunito Sans.
- `src/__tests__/`: Test files for the auth context, mock data, sidebar data, utils, the products page, and the low stocks page, plus a shared `setup.tsx`. Files use `*.test.tsx` for components and `*.test.ts` for utilities, follow a `describe`, `it`, `expect` structure, mock external parts with `vi.mock()`, prefer `getByRole`, `getByLabelText`, and `getByText` for accessibility, and use `fireEvent` or `userEvent` from `@testing-library/user-event`.
- `public/`: Static assets, 40 files in total. `images/products/` holds pt001.webp through pt012.webp, `images/brands/` holds 10 brand logos, `images/users/` holds avatars 01.webp through 10.webp, and `images/icons/` holds the pdf, xls, freshmart, and usa icons. The folder also contains `auth.svg`, `placeholder.svg`, `images/logo.webp`, and `images/avatar.webp`.
- `AGENTS.md`: Front-end agent blueprint for this project, covering feature specifications and constraints.
- `CLAUDE.md`: Project guidance file at the repository root.
- `Design System Documentation.md`: Design system document with token values, covering the color palette, typography, and UI components.
- `.github/copilot-instructions.md`: GitHub Copilot guidance for this repository.
- `CONTRIBUTING.md`: Contribution process, code conventions, quality checks, and commit message rules. It also states the mock-only rule for this front-end project.
- `CODE_OF_CONDUCT.md`: Community conduct rules and how to report problems privately.
- `SECURITY.md`: Security scope for this exploration project and how to report a suspected issue privately.
- `LICENSE`: MIT License text for this project.
- `package.json`: Project name dream-pos, version 0.1.0. Runtime dependencies include `next` 16.2.4, `react` 19.2.4, `react-dom` 19.2.4, `react-hook-form` ^7.75.0 with `@hookform/resolvers` ^5.2.2 and `zod` ^4.4.3 for forms, `zustand` ^5.0.13 for state, `next-themes` ^0.4.6 for theming, `sonner` ^2.0.7 for toasts, `date-fns` ^4.1.0 for dates, `lucide-react` ^1.14.0 for icons, `radix-ui` ^1.4.3 with `@radix-ui/react-scroll-area` ^1.2.10, `react-day-picker` ^10.0.0, `class-variance-authority` ^0.7.1, `clsx` ^2.1.1, `tailwind-merge` ^3.5.0, `tw-animate-css` ^1.4.0, and `shadcn` ^4.7.0. Dev dependencies include `typescript` ^5, `eslint` ^9 with `eslint-config-next` 16.2.4, `tailwindcss` ^4 with `@tailwindcss/postcss` ^4, `vitest` ^4.1.5 with `@vitest/coverage-v8` ^4.1.5, `@vitejs/plugin-react` ^6.0.1, `@testing-library/react` ^16.3.2, `@testing-library/jest-dom` ^6.9.1, `@testing-library/user-event` ^14.6.1, `jsdom` ^29.1.1, and `@types/node` ^20 with `@types/react` ^19 and `@types/react-dom` ^19.
- `next.config.ts`: Next.js configuration file, currently an empty config object with no custom options set.
- `tsconfig.json`: TypeScript configuration with strict mode on, bundler module resolution, and the `@/*` path alias mapped to `./src/*`.
- `components.json`: shadcn/ui configuration. It sets the radix-vega style, React Server Components and TypeScript output, the Tailwind CSS file at `src/app/globals.css` with the neutral base color and CSS variables on, and the `@` aliases for components, utils, ui, and lib.
- `postcss.config.mjs`: PostCSS configuration with the single `@tailwindcss/postcss` plugin.
- `eslint.config.mjs`: ESLint flat config combining the Next.js core web vitals and TypeScript presets, with ignores for `.next`, `out`, `build`, and `next-env.d.ts`.
- `vitest.config.ts`: Vitest configuration. It uses the React plugin, the jsdom environment, globals, CSS handling, the setup file at `./src/__tests__/setup.tsx`, the `@` alias to `./src`, and coverage reporters for text, json, and html.
- `bun.lock`: Bun lockfile for the dependency tree.
- `.gitignore`: Ignored paths, including `node_modules`, `.next`, `out`, `build`, `coverage`, `.env*` files, and `next-env.d.ts`.

There is no `/docs` folder yet. Inline documentation lives in the files listed above, including `src/app/globals.css`, `src/components/ui/`, `AGENTS.md`, `src/lib/mock-data.ts`, `src/lib/sidebar-data.ts`, `src/lib/auth-context.tsx`, `src/components/shared/`, and `src/__tests__/`.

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

Environment setup needs no work. This repository has no `.env.example` file, and the source and root config files contain no `process.env` references, so there are no environment variables to set before the first run. The `.gitignore` file excludes `.env*` files from the repository.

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

```bash
# Lint with ESLint
bun run lint
npm run lint

# Typecheck with the TypeScript compiler (tsc --noEmit)
bun run typecheck
npm run typecheck
```

Default login credentials for local exploration are Email: `admin@gmail.com` and Password: `admin`. Those values match the check inside `login()` in `src/lib/auth-context.tsx`. On success that function stores a mock token in local storage. The sign-in form itself shows a success toast and routes to `/dashboard` when submitted, so treat both paths as demo behavior rather than a real account system.

All data is local mock data. A search of `src/` found no `fetch` or `axios` calls, which matches the mock-only rule in [CONTRIBUTING.md](CONTRIBUTING.md). Products added through the create form go into the Zustand store, which persists them in the browser under the `dreamspos-product-storage` key.

Tests use Vitest and React Testing Library for unit and integration tests. The test files cover the auth context, mock data, sidebar data, utils, the products page, and the low stocks page. End-to-end testing with Playwright is planned for the future.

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

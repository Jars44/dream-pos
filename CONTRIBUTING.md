# Contributing

Thanks for your interest in DreamsPOS. This repository is a personal exploration project, so changes may land without a big review process. Small, focused pull requests help the most.

## Before you start

Read `AGENTS.md` for the front-end agent patterns used in this project. Existing pages can serve as templates, for example `products/page.tsx` under the inventory pages. There is no backend logic in this project. Use mock data only.

## Process

1. Fork this repository.
2. Create a feature branch:

   ```bash
   git checkout -b feat/your-feature-name
   ```

3. Follow the code conventions:

   - Add `"use client";` to components that use hooks or events.
   - Use Tailwind design tokens such as `primary` and `secondary`. Do not hardcode hex values.
   - Keep the design system consistent. Colors, fonts, and tokens live in `src/app/globals.css`.
   - Write tests with Vitest and React Testing Library where the change touches logic or components. Name files `*.test.tsx` for components and `*.test.ts` for utilities, use `describe`, `it`, and `expect`, mock external parts with `vi.mock()`, prefer `getByRole`, `getByLabelText`, and `getByText`, and use `fireEvent` or `userEvent` from `@testing-library/user-event`.

4. Run the quality checks before opening a pull request:

   ```bash
   bun run test:run
   bun run test:coverage
   bun run lint
   bun run typecheck
   bun run build
   ```

   All tests should pass, lint should report no errors, typecheck should report zero errors, and the build should pass. Coverage targets are at least 95% for library code in `lib/*`, at least 80% for UI components in `components/ui/*`, and at least 70% for pages in `app/**/page.tsx`.

5. Write commit messages with [Conventional Commits](https://conventionalcommits.org/):

   ```text
   feat: add Low Stocks page with notify toggle
   fix: fix pagination state on the Category page
   refactor: extract image helper to lib/utils
   ```

6. Push your branch and open a pull request against the `main` branch.

## Code of Conduct

This project follows the [Code of Conduct](CODE_OF_CONDUCT.md). Please read it before participating.

## License

Contributions are made under the MIT License. See [LICENSE](LICENSE) for details.

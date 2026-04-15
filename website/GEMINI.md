# TechStack Conference 2026 - GEMINI.md

## Project Overview
TechStack Conference 2026 is a modern, interactive single-page application (SPA) built for a fictional AI conference. The project emphasizes performance, accessibility, and high-quality user experience through smooth animations and proactive resource prefetching.

### Main Technologies
- **Framework:** [React 19](https://react.dev/)
- **Build Tool:** [Vite 7](https://vitejs.dev/)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS 4](https://tailwindcss.com/)
- **Animation:** [Framer Motion](https://www.framer.com/motion/)
- **Icons:** [Lucide React](https://lucide.dev/)
- **Routing:** [React Router 7](https://reactrouter.com/)
- **Testing:** [Vitest](https://vitest.dev/) & [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)

---

## Building and Running

### Development
```bash
npm run dev
```
Starts the Vite development server with Hot Module Replacement (HMR).

### Production Build
```bash
npm run build
```
Runs TypeScript type checks (`tsc -b`) and builds the project for production using Vite.

### Testing
```bash
npm run test        # Run tests in watch mode
npm run test -- run # Run tests once
```
Executes the test suite using Vitest.

### Linting
```bash
npm run lint
```
Runs ESLint to ensure code quality and adherence to project standards.

### Full Validation (Preflight)
```bash
npm run preflight
```
A convenience script that runs linting, testing, and a production build sequentially. Use this before pushing changes.

---

## Architecture & Conventions

### Directory Structure
- `src/components/`: Reusable UI components (e.g., `Layout`, `Loading`, `ParticleBackground`).
- `src/pages/`: Page-level components associated with specific routes.
- `src/data/`: Centralized static data (e.g., `features.ts`, `sessions.ts`).
- `src/lazyLoad.ts`: Centralized definition of lazy-loaded modules and prefetching logic.

### Development Guidelines
1.  **TypeScript First:** All new code must be fully typed. Avoid using `any`.
2.  **Lazy Loading & Prefetching:**
    - All pages should be lazy-loaded via `src/lazyLoad.ts`.
    - Use the `prefetch` pattern in navigation links (e.g., in `Layout.tsx` or `Home.tsx`) to load page chunks on `onMouseEnter`.
3.  **Styling:**
    - Use Tailwind CSS 4 utility classes for all styling.
    - Support both Light and Dark modes. Dark mode is triggered by a `.dark` class on the root element.
    - Use `clsx` and `tailwind-merge` for class names.
4.  **Components:**
    - Prefer functional components and React hooks.
    - Use `framer-motion` for meaningful animations (e.g., section reveals, layout transitions).
5.  **Data Management:**
    - Keep content separate from presentation by storing it in `src/data/`.
    - Ensure interfaces in data files are kept up-to-date.
6.  **Testing:**
    - Every new page or complex component should have a corresponding `.test.tsx` file.
    - Mock lazy-loaded modules in tests using `vi.mock('../lazyLoad', ...)`.

---

## Ongoing Tasks / TODOs
- [ ] Populate `src/data/sessions.ts` with actual conference session data.
- [ ] Implement actual registration form logic in `Registration.tsx`.
- [ ] Enhance accessibility (A11y) across all interactive components.

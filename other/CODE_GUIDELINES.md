# Project Guidelines and Guardrails

This document outlines the technical rules, coding standards, best practices, and guardrails for this project. Adherence to these guidelines is mandatory to ensure code quality, performance, maintainability, and accessibility.

## 1. React Development Best Practices

### User Experience (UX) & Feedback

* **Loading States:** Implement loading states for *all* asynchronous operations.
* **Visual Feedback:** Provide clear feedback for every user interaction (e.g., button clicks, form submissions).
* **Edge Cases:** Handle edge cases and error states gracefully (e.g., empty states, network errors).
* **Form Safety:** Prevent multiple form submissions by disabling buttons during processing.
* **Progress Indicators:** Show progress indicators for long-running operations.

### State Management

* **Architecture:** Adhere to the project's chosen state management pattern (Context API, Redux, Zustand, etc.).
* **Colocation:** Keep state as close to where it is needed as possible to minimize unnecessary re-renders.
* **Prop Drilling:** Avoid prop drilling by lifting state up or using Context appropriately.
* **Immutability:** Always use immutable updates for state changes.

### Component Architecture

* **Single Responsibility:** Design components following the Single Responsibility Principle (SRP).
* **Reusability:** Create a component library or design system for consistent UI elements.
* **Composition:** Prefer composition (using `children` prop) over inheritance.
* **Interfaces:** Implement flexible prop interfaces for customization.
* **Documentation:** Document component APIs clearly with usage examples.
* **Naming:** Follow a consistent folder and file naming structure.

### Code Quality & Standards

* **Standards:** Adhere to defined coding standards (or industry best practices if none exist).
* **Linting:** Implement and fix issues from code formatting and linting tools (e.g., SonarQube, ESLint, Prettier).
* **Console Hygiene:** Eliminate all console errors and warnings.
* **Naming:** Use meaningful, descriptive variable and function names.
* **Comments:** Add comments for *complex logic only*, explaining "why" rather than "what".
* **DRY (Don't Repeat Yourself):** Avoid duplication; abstract logic into reusable functions, hooks, or modules.
* **Styling:** Use CSS libraries or utility classes (e.g., Tailwind CSS) instead of inline styles for better maintainability.

### Testing & Validation

* **Unit Tests:** Write unit tests for all utility functions and custom hooks.
* **Component Tests:** Test UI interactions using React Testing Library (RTL).
* **Integration Tests:** Implement integration tests for critical user workflows.
* **Coverage:** Maintain high test coverage for critical paths.
* **Cross-Browser:** Verify compatibility across different browsers.
* **Edge Cases:** Explicitly test edge cases.

#### React Testing Library Best Practices (Kent C. Dodds)

* **ESLint:** Use `eslint-plugin-testing-library` and `eslint-plugin-jest-dom` to catch mistakes early.
* **Queries:** Prioritize `*ByRole` queries to match user experience. Avoid `getByTestId` or `container.querySelector` unless absolutely necessary.
* **User Events:** Use `@testing-library/user-event` instead of `fireEvent` for more realistic interactions.
* **Async Handling:** Use `find*` queries for elements that appear asynchronously. Use `waitFor` for assertions, *not* side effects.
* **Avoid `act` Wrappers:** Let RTL handle `act` internally; manually wrapping is rarely needed.
* **Assertions:**
  * Use `@testing-library/jest-dom` for better matchers (e.g., `toBeInTheDocument`).
  * Only use `query*` variants for negative assertions (e.g., `expect(...).not.toBeInTheDocument()`).
* **Naming:** Use `screen` for querying. Destructure `render` result or name it `view` (avoid `wrapper`).
* **Cleanup:** Do *not* manually call `cleanup`; it is handled automatically.

---

## 2. Refactoring Strategies

### 8-Step Approach

1. **Understand:** Explore the app, test main flows, and consult stakeholders to understand behavior (including hidden ones).
2. **Manual & E2E Testing:** Start with manual testing, then automate critical journeys (e.g., with Playwright) to prevent regression.
3. **Analyze:** Use tools (ESLint, SonarQube, etc.) to assess code quality, duplication, and complexity.
4. **Refactor:** Work in small chunks. Simplify logic, improve naming, modularize (SOLID/Atomic Design), and adopt TypeScript/Declarative data fetching.
5. **Unit Test:** Strengthen the codebase with unit tests (Vitest/Jest).
6. **Verify:** Run full automated test suites (E2E + Unit) to confirm zero regressions.
7. **Merge:** Raise high-quality PRs, use CI/CD pipelines with pre-commit hooks.
8. **Measure:** Compare before/after metrics (lint errors, coverage, complexity, performance).

### Best Practices

* **Collaborate:** Discuss with the team before starting.
* **Estimate:** Include refactoring time in task estimates.
* **Iterate:** Start small to build confidence.
* **Isolate:** Separate refactoring changes from new feature work in PRs.

---

## 3. Performance Optimization (Memory Leaks)

### Common Leaks & Solutions

1. **Timers:** Always clear `setTimeout` and `setInterval` in the `useEffect` cleanup function.
2. **Event Listeners:** Remove event listeners in the `useEffect` cleanup using the *exact same* function reference.
3. **Subscriptions:** Explicitly close WebSockets or RxJS subscriptions in `useEffect` cleanup.
4. **Unmounted Updates:** Prevent state updates on unmounted components.
    * *Preferred Fix:* Use `AbortController` to cancel fetch requests.
    * *Alternative:* Use a `mounted` ref flag.
5. **Closures:** Keep closures lean to avoid retaining large objects unnecessarily.

### Detection Tools

* Chrome DevTools (Memory tab - Heap Snapshots)
* React Profiler
* Why Did You Render
* `eslint-plugin-react-hooks`

---

## 4. Accessibility (a11y) Guidelines

### Best Practices

* **Semantic HTML:** Use correct elements (e.g., `<button>` for actions, `<nav>` for navigation).
* **Keyboard Navigation:** Ensure all interactive elements are focusable and usable via keyboard (Tab key).
* **Contrast:** Ensure sufficient color contrast meeting WCAG standards.
* **ARIA:** Use ARIA labels/attributes where necessary (`aria-describedby`, `role="alert"`), but prefer semantic HTML first.
* **Screen Readers:** Test with screen readers (NVDA, VoiceOver).
* **Media:** Provide alt text for images and captions for videos.
* **Responsive:** Ensure usability across different devices and screen sizes.

### Testing Tools

* Axe DevTools
* WAVE Tool
* Keyboard (Tab / Shift+Tab)
* Zoom (Ctrl +)
* Screen Readers

### Strategy

* **Component-First:** Make reusable components accessible, then combine them.
* **Automation:** Use helper functions for repetitive accessibility tasks (e.g., auto-alt text fallback).

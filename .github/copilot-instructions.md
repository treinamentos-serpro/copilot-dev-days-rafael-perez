# Soc Ops Workspace Instructions

## Mandatory Development Checklist

Before completing a change:

- **Lint:** run `git diff --check` (there is no dedicated linter configured).
- **Build:** run `cd socops && ./mvnw clean package` for build or dependency changes.
- **Test:** run `cd socops && ./mvnw test`.
- **Web check:** run `cd socops && ./mvnw spring-boot:run`, then verify `http://localhost:8080/` and affected API routes.

## Project

Soc Ops is a Java 21 / Spring Boot 3.4 social bingo game. Thymeleaf serves the UI and `/api/bingo/fresh-board` returns a new 5x5 board. The Maven Wrapper lives in `socops/`; there is no frontend build pipeline or external CSS framework.

Key files:

- `socops/src/main/java/com/socops/service/BoardAssembler.java`: board rules and winning streaks.
- `socops/src/main/java/com/socops/web/BingoRestController.java`: page and API routes.
- `socops/src/main/java/com/socops/model/`: immutable game values.
- `socops/src/main/resources/templates/game.html`: lobby, board, victory flow, and client state.
- `socops/src/main/resources/static/css/app.css`: local utility classes.
- `socops/src/test/java/`: unit tests.

## Backend Rules

- Keep `BoardAssembler` pure and static; keep HTTP wiring in the controller.
- Preserve the 5x5 contract and centre free cell unless game rules explicitly change.
- Use immutable values and defensive copies for board updates.
- Add focused tests for board generation, cell toggling, and streak detection.
- Prefer the existing JDK and Spring stack over new dependencies.

## Frontend Rules

- Preserve the lobby -> active board -> victory flow and snapshot persistence.
- Keep the UI usable on mobile and desktop; use accessible labels and `aria-pressed`.
- Keep client-side victory detection aligned with `BoardAssembler`.
- Follow `.github/instructions/css-utilities.instructions.md` for styles and `.github/instructions/frontend-design.instructions.md` for redesigns.
- Avoid new frameworks, build tools, or inline SVGs unless explicitly requested.

## Design Guide

- Treat Soc Ops as a social field tool: make the board the visual focus and keep every action direct, legible, and easy to scan.
- Preserve the editorial terminal direction: warm paper surfaces for briefing states, deep graphite for the active board, acid green for selected/free states, and coral for actions and victory.
- Use distinctive serif display typography paired with a compact monospace utility voice; avoid generic system-font layouts and decorative visual noise.
- Prefer strong hierarchy, open space, thin rules, square or lightly framed surfaces, and restrained shadows over nested cards, soft gradients, or oversized marketing sections.
- Use CSS variables for colors and sizing; keep tile dimensions stable with a 5x5 grid and make prompt text wrap without overflow on narrow screens.
- Add motion only when it communicates state, such as board entry, tile marking, or victory; honor `prefers-reduced-motion`.
- Keep contrast, keyboard focus, disabled free-space behavior, hover states, and readable labels intact whenever visual styles change.
- Keep visible copy in English unless localization is explicitly requested, while using semantic markup and clear labels that can be translated later.

## Collaboration

- Prefer the smallest root-cause fix; do not rewrite unrelated or user-modified files.
- Keep public routes and model APIs compatible unless a breaking change is intentional.
- Update README/workshop docs for new setup steps, routes, or user-facing behavior.
- Report validation commands and environment limitations in the final response.

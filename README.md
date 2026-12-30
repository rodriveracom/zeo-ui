# zeo-ui

The one ZEO Brutalist design system: tokens, shadcn/ui-skinned components, registry and
a lookdev gallery. Every ZEO web product (zeroemployee.org, OpenAgentInbox, OpenPassword,
HarnessDoctor, OpenDynamics, Nonlinear) consumes it and looks and behaves identically.

**Uniformity rule (Operator):** apps may override only `--zeo-accent`, `--zeo-accent-fg`
and `--zeo-accent-soft`, with ink-on-accent at WCAG AA. Layout shell, borders, shadows,
radius, typography, focus rings, dialogs, tables and security/updates/login patterns stay
identical.

Status: v0.1.0, first release. Proposal documents: zeo-site `docs/design/GATE-1-*`
and `GATE-2-*`. License: MIT (see `LICENSE`).

## Checks

`npm run qa` runs four dependency-free checks: `check:tokens` (raw hex, radius, arbitrary
shadows and gradients only in the theme file), `check:contrast` (WCAG pairs from the real
theme values, including each app accent and the shared ink focus ring), `check:classes`
(forbidden house classes) and `registry:check` (`public/r` is current and every registry
dependency is a full URL that resolves to a generated item). `axe-core` over the gallery
(`npm run check:axe`) and `npm run registry:build` are separate commands. Builds and installs
run on the admitted Linux venue only, not on the Mac mini.

## Using it in an app

`shadcn add` copies `src/styles/zeo-brutalist.css` but does not edit the consumer's
stylesheet. Import the three font packages and then `styles/zeo-brutalist.css` from the app
entry point (see `src/gallery/main.tsx` for the exact imports), and set `data-zeo-app` on the
root element to select the accent. The same steps are in the theme item's `docs` message.
A clean-consumer install check follows publication of the registry URLs.

## Gallery

`npm run dev`, then use the product buttons to switch accent over identical components.

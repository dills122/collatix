# Collatix

Collatix is a prototype for exploring how trading card pack recipes affect duplicate pulls across a case. Open [Home](src/app/pages/home) for the project overview or [Simulation](src/app/pages/simulation) to explore the form. The simulator is a work in progress.

## Run locally

Use Node.js 22.12 or later in the 22.x series and pnpm 10.13.1.

```sh
git clone https://github.com/dills122/collatix.git
cd collatix
pnpm install
pnpm start
```

Open [localhost:4200](http://localhost:4200/) and visit [/simulation](http://localhost:4200/simulation) to see the form.

## Development

- `pnpm test` runs the Jest suite.
- `pnpm build` builds the app.
- `pnpm lint` checks the source with ESLint.

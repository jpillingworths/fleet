# Repository guide

**Build your own research pipeline.** Fleet is an interface concept for a research platform where AI agents each do one step of a study and the researcher decides which agents run and in what order.

Live demo: https://commodores.app

> Fleet is a class project for Software Engineering in the Age of AI (Vanderbilt University, Fall 2026), not a Vanderbilt University initiative. It is a demo with sample content: no agent runs on the site. The working agents are services built by students and live in the class repository.

## What is here

| Path | What it is |
|---|---|
| `index.html` | The landing page: a stack of paper sheets that builds as you scroll, one sheet per pipeline stage |
| `app.html` | The application demo: projects, workflow, knowledge graph, resources, settings, and a page for each of the 19 class services |
| `tokens.css` | The design tokens the site uses, with the class shell's variable names, in dark and light |
| `data.js` | Names, icons, owners and tool names of the class services and workflows, copied on December 7, 2026 |
| `README.md` | The brand manual: name, story, logo, color, type and voice |
| `brand/` | Logo files and brand tokens (`tokens.json`), plus the interface system: `brand/index.html` (visual manual), `interface-tokens.json`, six base components, and its rules in words (`brand/README.md`) |
| `docs/how-it-was-built.md` | The process, step by step |

## What Fleet adds to the class platform

1. A public landing page that explains the platform before a newcomer meets a menu of services.
2. A dark and light look based on Vanderbilt's black and gold. Dark is the default; the switch sits next to "Open the app" and the choice is remembered.
3. One written design definition that every service can follow: shared color variables, loading, empty and error states, one view frame, and never color alone.

## Run it

No build step. Open `index.html` in a browser, or serve the folder with any static file server:

```
npx serve .
```

To publish to Vercel from this folder: `vercel --prod`.

## Credits

Designed and directed by JP Illingworth ([@jpillingworths](https://github.com/jpillingworths)), Core UI team. The code was written with Claude (Anthropic) under his direction. Service names, icons and descriptions belong to the classmates who built each service.

Colors and fonts follow Vanderbilt University's public brand guide. This repository contains no university logo, seal or mark.

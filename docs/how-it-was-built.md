# How Fleet was built

The working pattern was the same throughout: JP Illingworth made each design decision in plain language, Claude built it, and he reviewed a screenshot or the running page before the next step. The work ran over several sessions between November 21 and December 7, 2026.

1. **Read the brief.** Claude read the class README and the Core UI charter, and explained in plain English what shared tokens and base styles are for.
2. **Set the look.** Vanderbilt's public brand guide as the reference, dark mode as the default, black main buttons in light mode, Antonio for labels.
3. **Write the brand manual.** A token set (`brand/interface-tokens.json`) with a value for every color in both modes and a usage note for each, plus six base components.
4. **Name and logo.** Three logo options were drawn: three sails, dots in formation, a compass star. He picked the sails and the name Fleet.
5. **Landing page.** He asked for a scroll-driven animation in the spirit of a layered stack he had seen on another site. The first version used flat layers; he asked for real paper sheets, a computer science example (prompt patterns), and the line "Build your own research pipeline."
6. **Apply it to the real shell.** Claude restyled the class shell on a branch to show the look running in the actual platform. That branch was not merged.
7. **Stand it up on its own.** He published the concept as a separate static site on Vercel and pointed commodores.app at it.
8. **Fix what real screens showed.** The page was cut off on a short laptop screen and the animation stuttered on a phone. Height rules and eased scroll motion fixed both.
9. **Add the disclosure.** Because the site is public and uses university colors, both pages state that it is a class project and a demo.
10. **Rebuild against the class rules.** The app was rebuilt to match the current class platform: all 19 services from the repository's own data, the class tabs, the three view states, the dark and light switch, and the design definition page.

## Tools

Claude for the code, the design canvas and the screenshots (taken with Playwright in a headless browser). Plain HTML, CSS and JavaScript with no framework and no build step. Vercel for hosting.

## What made it work

- Decisions were small and stated one at a time.
- Every step ended with something to look at.
- Claude was told what it could not do. After one early commit carried a co-author line he had not asked for, the rule became that Claude makes no commits to the class repository and hands over patch files instead.

## Limits

- It is a demo. Projects, results and the agent conversation are sample content.
- The service list is a snapshot from December 7, 2026.
- Testing was light: both pages loaded in dark and light at desktop and phone sizes with no page errors. No usability testing and no formal accessibility audit.
- The site's `tokens.css` and `brand/interface-tokens.json` differ in a few values; `brand/README.md` lists them. The manual is the intended source of truth.

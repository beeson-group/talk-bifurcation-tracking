# AGENTS.md

This repository is the template of tycho.talk, the tool of the Beeson group for talks as HTML slides on reveal.js, or a talk made from it. The rules for agents are in the file `theme/AGENTS.md`, which is downloaded by the launcher with the theme and the skills, and is not committed. When `theme/AGENTS.md` is missing, run `node fetch-theme.mjs`, which needs Node.js 20 or later and the network. Read `theme/AGENTS.md` before you change anything in the talk. A rule written below the next line is a rule of this talk only, and you follow it where the two files differ.

@theme/AGENTS.md

Verify: `npm run check`

The line above is the check of `theme/AGENTS.md`. It is repeated here because the check that is run at a hand-over is read from this file, not from an imported one.

The tycho scenes embedded in the deck `index.html` of this talk are in the scene formats 0.2 to 0.4 of TyCHO, which cannot be read with the runtime of the theme, `theme/vendor/tycho/tycho.js`. The runtime with which the talk was made is committed in `vendor/tycho/`, with its license files, and it is loaded in `index.html` as `vendor/tycho/tycho.js`. This differs from hard invariant 2 of `theme/AGENTS.md`, by which everything a deck loads is under `theme/vendor/`. Load `theme/vendor/tycho/tycho.js` in `index.html` only after every scene has been written again in a format that the runtime of the theme reads.

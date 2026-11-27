# IMPACTncd England training exercises

Self-test exercises with feedback for the training sessions on the IMPACTncd England microsimulation model:

1. how the model works;
2. the design file;
3. scenarios and their helpers.

**Open the page:** <https://christk.github.io/impactncd-exercises/>

The page runs entirely in your browser:

- **Scenario code:** it checks your R with R's own syntax rules, then runs it on a 12-person practice model that applies
  the model's helper and guard rules.
- **Design files:** it reads your YAML the way R's `yaml` package does.
- **Your data:** nothing you type leaves your browser. Your progress is kept in the browser's local storage.

`index.html` is a single self-contained file: download it and it also works offline. It is built from the sources in
the IMPACTncd England model repository (`docs/user_docs/slides/exercises/`), where its tests are. Do not edit it here.
Each commit names the model repository's commit it was built from.

The page loads its fonts, Source Sans 3 and Source Code Pro, from Google Fonts.

## Licence

Copyright (c) 2026 Chris Kypridemos.

The exercises and the page are licensed under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
The full legal code is in [`LICENSE`](LICENSE). You may share and adapt them for any purpose, if you give appropriate
credit, link to the licence and say whether you changed them. For example:

> *IMPACTncd England training exercises*, Chris Kypridemos, <https://christk.github.io/impactncd-exercises/>, licensed
> under CC BY 4.0.

`index.html` bundles [js-yaml](https://github.com/nodeca/js-yaml) 4.1.0, copyright (C) 2011-2015 Vitaly Puzrin. It is
under its own MIT licence, in [`LICENSE-js-yaml.txt`](LICENSE-js-yaml.txt), not CC BY 4.0.

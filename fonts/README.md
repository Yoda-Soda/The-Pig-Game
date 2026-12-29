# Fonts

The game used to pull these from Google Fonts and the Ionicons CDN. They are now
served from this folder, so the page loads everything from its own origin and the
text does not have to wait for a third-party request.

| File | Detail | Source | Licence |
|---|---|---|---|
| `raleway-latin-variable.woff2` | Raleway, latin subset, variable weight 100–900 (v37) | https://fonts.google.com/specimen/Raleway | `OFL-Raleway.txt` |
| `lato-300-latin.woff2` | Lato Light (300), latin subset (v25) | https://fonts.google.com/specimen/Lato | `OFL-Lato.txt` |
| `ionicons-subset.woff2` | Ionicons 2.0.1, subset to the 3 icons used (U+F41F, U+F45A, U+F48A) | https://code.ionicframework.com/ionicons/2.0.1/ | `LICENSE-Ionicons.txt` (MIT) |

Only Lato 300 is needed: the buttons use the light weight, and hover no longer
changes the weight. If you add another Lato weight, add a matching `@font-face`
in `css/main.css`.

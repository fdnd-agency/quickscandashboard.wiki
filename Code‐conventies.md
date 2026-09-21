# Code conventies
## Algemene code conventions
### Naamgeving
* Gebruik betekenisvolle namen voor classes, id's, variables en function namen.
* Gebruik kebab-case voor classes, css variabelen en ids in HTML en CSS
* Gebruik camelCase in Javascript voor JS variabelen en functies.
* Gebruik altijd Engels in naamgeving in code!
* Wees consistent in naamgeving
* Schrijf je classes, ids, functienamen en variabelen uit, je hoeft geen afkortingen te gebruiken, daar zijn minifiers voor.



## HTML conventies
* Gebruik gestructureerde en [semantische HTML](https://developer.mozilla.org/en-US/docs/Glossary/Semantics)
* Nest content niet onnodig diep. Voorkom te diepe nesting van section elementen en daarmee gepaarde heading levels. Link waar nodig liever naar een andere url met meer informatie
* Maak gebruik van ingebouwde features van HTML (bijvoorbeeld de krachtige form validation van formulier elementen)
* 1 tab – voor indentation.
* Gebruik dubbele quotes voor attributen.
## CSS conventies
### Generic
* 1 tab – for indentation.
* Follow HTML order in CSS
* Structure your code from generic to specific
* Take advantage of the [cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade) and [inheritance](https://developer.mozilla.org/en-US/docs/Web/CSS/Inheritance), and use utility classes to prevent code repetition (DRY)
* Use kebab-case in naming classes en id's.
* Robust Font Face
* Only use woff2 (and maybe woff for extra compatibility with some older browsers) for custom fonts.

### Source
* [Using font face in CSS](https://css-tricks.com/snippets/css/using-font-face-in-css/)

## CSS Nesting
Use CSS nesting for more compact code. Always use [PostCSS](https://rodneylab.com/sveltekit-postcss-tutorial/#lipstick-sveltekit-postcss-tutorial-the-css-future-now) to convert nested CSS to flat CSS, since there is no fallback for CSS Nesting.
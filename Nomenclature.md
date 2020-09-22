_Nomenclature_ is about the choosing of names for the concepts embodied within the Designspek library. In pre-v1 Designspek, a given vocabulary is derived from the general state of Javascript-flavored programmatic UI-development.

* CSS:
* preprocessor:
* CSS-in-JS:
* global style: 
* base:
* theme: 
* mode:
* state: 
* module:
* component:
* block:
* element:
* layout:
* variant:
* modifier:

In v1-and-beyond Designspek, the above vocabulary is augmented and re-focused


## Appendix 1

_A look at nomenclature through the current iteration of Designspek:_

### Current Designspek Implementation (<v.0.5.0)

1. _Theme instantiation_
**Themes** are application-specific objects that are initialized with a typography module to compute a new object with style objects updated typographically as well as a global styles object. 
```js
// src/theme/index.js
import { typography } from '@studiobear/designspek'
import kirkhamTheme from 'typography-theme-kirkham' // TypographyJS theme
import mainTheme from './themeMain'

const basic = typography(mainTheme, kirkhamTheme)
```
2. _Mode utilization:_
**Modes** are objects utilized to update a theme object from a global scope. The most common usage is in shifting color palettes between "light" and "dark" modes.  Mode usage is manually implemented by the developer, usually through a state-management mechanism. Using a Svelte store, we update the app theme by overriding the main "colors" property with a given "modes" property. Code below is part of instantiation above:

```js
import { writable } from 'svelte/store'
// ...
let dark = {
  mode: 'dark',
  colors: mainTheme.colors.modes.dark,
  ...basic
}
basic.mode = 'light'

function createTheme() {
  const { subscribe, set, update } = writable(basic)

  return {
    subscribe,
    dark: () => update((t) => dark),
    light: () => update((t) => basic),
    reset: set(basic),
  }
}

const theme = createTheme()
```
3. **Web Font setup:**
```diff
- import { typography } from '@studiobear/designspek'
+ import { typography, fontLink } from '@studiobear/designspek'

const googleFonts = fontLink(kirkhamTheme)

export { theme, googleFonts }
export default theme
```
4. **Use theme setup in top-level  view:**
Using Sapper `_layout.svelte`:
```js
// src/theme/index.js
<script>
import { addGlobal, styled } from '@studiobear/designspek'
import { Box, Link } from '@studiobear/designspek-components'
import { googleFonts, theme } from '../theme'

$: bodyStyle = {
    bg: $theme.colors.background,
  }
</script>

<svelte:head>
  <link href={googleFonts} rel="stylesheet" type="text/css" />
</svelte:head>

<Box style={bodyStyle}>
    <Link
      on:click={() => ($theme.mode === 'light' ? theme.dark() : theme.light())}>
      {$theme.mode === 'light' ? 'to dark mode' : 'to light mode'}
    </Link>
    <slot />
</Box>
```

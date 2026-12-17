# ohs-funnel-design

Shared CSS/JS for the OHS ClickFunnels pages, served by jsDelivr from `@main`.

Every page (lander, checkout, thank-you) pastes the same three things:

**Settings → Show Code → CSS**
```css
@import url("https://cdn.jsdelivr.net/gh/haikalarditamaa/ohs-funnel-design@main/ohs.css");
```
**Tracking Code → Header Code**
```html
<script src="https://cdn.jsdelivr.net/gh/haikalarditamaa/ohs-funnel-design@main/header.js"></script>
```
**Tracking Code → Footer Code**
```html
<script src="https://cdn.jsdelivr.net/gh/haikalarditamaa/ohs-funnel-design@main/ohs.js"></script>
```

## Changing something

Edit the source file (`style.css`, `footer.js`, …) and push to `main`. The **Build & purge**
Action rebuilds `ohs.css` / `ohs.js` and clears jsDelivr's cache; live pages update within a minute or two.
Don't edit `ohs.css` / `ohs.js` by hand.

- Every push goes live on every page. To undo, revert the commit and push.
- Cache stuck? Actions → Build & purge → Run workflow.
- Sources: `style.css carousel.css pdp-extras.css checkout.css thankyou.css` → `ohs.css`;
  `footer.js buybox.js slider.js thankyou.js` → `ohs.js`. `thankyou.css` only applies on pages with an
  Order Confirmation element; the scripts do nothing on pages without their elements.

Because transitioning from WP to Gatsby means you lose out on some of the good / easy parts of WP, Wordsby includes a component (PsychicWindow) for displaying iframes of WP content using [`post-robot`](https://github.com/krakenjs/post-robot) by PayPal.

Our `<PyschicWindow />` component sends CSS to the iframe via `post-robot` and it receives the full height of the iframe contents back. Because we have the exact height of the iframe, there are no scrollbars and the form, comments section, or other plugin bit blends seamlessly with your Gatsby site.
Children of this component are for displaying a placeholder while the iframe loads.

1. Go to `Development->Psychic Window` in the WP admin area.
2. Create a post using some kind of form or other shortcode
3. Copy the url to your PsychicWindow and use it in your Gatsby project

```jsx
import { PsychicWindow } from "wordsby-components";
```

```jsx
<PsychicWindow url="http://wordsby.test/psychic-window/contact-form-7-example/">
  <PlaceholderComponent />
</PsychicWindow>
```

Pass CSS to your iframe

```jsx
<PsychicWindow
  url="http://wordsby.test/psychic-window/contact-form-7-example/"
  windowCSS={`
        html {
          background: rebeccapurple;
        }
        `}
>
  <PlaceholderComponent />
</PsychicWindow>
```

Scroll to the top of the iframe when the iframe navigates. Add an offset in case you have a fixed header.

```jsx
<PsychicWindow
  scrollUp
  scrollUpOffset={-200}
>
```

If your iframe load is a little rough, you can delay showing it in ms
```jsx
<PsychicWindow
  wait={200}
>
```
To enable Yoast support, first install Yoast and add some titles and meta descriptions to your posts.
Wordsby is aware of which plugins are active on your WP install. If Yoast is active it will pass through the appropriate data in pageContext. Your templates and layout file have access to page context directly.

In layout.js:

```jsx
import { Yoast } from 'wordsby-components'

...

const {
  pageContext: { yoast },
  location,
} = this.props

...

<Yoast
  {...yoast}
  {...location}
  siteName={siteName}
  wpUrl={wpUrl}
/>
```

siteName and wpUrl are both in the graphql endpoint `wordsbySiteMeta`.
Use this to access them:

```graphql
{
  siteName: wordsbySiteMeta(key: { eq: "name" }) {
    value
  }
  wpUrl: wordsbySiteMeta(key: { eq: "url" }) {
    value
  }
}
```
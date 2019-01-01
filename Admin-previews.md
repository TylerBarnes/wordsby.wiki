__Note:__ _Currently a cli tool needs to be installed to generate and send preview templates to your WP install._
_Soon this method will be replaced with a 0 configuration alternative and wordsby cli will be deprecated. For now this is the only way to set up previews._


First install Wordsby cli with `npm i -g wordsby` or `yarn global add wordsby`.

Previews are generated and POST'd to your WP install by using wordsby cli.
Run `wordsby preview` in your project to send up your preview build. Refer to the [cli commands](https://github.com/TylerBarnes/wordsby/wiki/wordsby-cli) wiki page for more info on wordsby cli.

Wordsby builds a separate version of your site to make previews possible.
It loops through all your templates and builds a page for each, then zips the public folder and POST's it to your WP install. Each template is wrapped in a preview component which feeds live REST api data to your templates. Click "Preview" in WP admin to get a live preview.

Note that each template will just use the first page or post Wordsby finds during `gatsby build`. This means you have to be sure that missing data wont break your build but it will be obvious if it does.

### Wordsby Img

You need to use Wordsby Img to make images show up in previews. Because the previews use live REST api data, they wont have any graphql magic. Wordsby Img checks the field you've passed in to see if it has a fluid or fixed gatsby-image query. If it does it adds the Gatsby Img component. If it doesn't, it passes through the field image URL of the hi-res image to an img tag wrapped in some markup/styles that emulate Gatsby Img.

```jsx
import { Img } from "wordsby-components";
```

Query as if you were using the regular Gatsby Img component but pass in the entire field structure instead of passing fluid or fixed.

```graphql
query {
...
image {
        localFile {
        childImageSharp {
            fixed(width: 136, quality: 100) {
            ...GatsbyImageSharpFixed_withWebp_tracedSVG
            }
        }
    }
}
...
}
```

```jsx
<Img field={image} />
```

## Debugging previews

If you're having issues with your previews you can debug with the following steps.

1. Add `define('DANGEROUS__WORDSBY_PUBLIC_PREVIEWS', true);` to your wp-config.php.
2. Run `wordsby test` in your project.
3. Open your WordPress site and click preview from the post you want to debug
4. Backspace everything in the url from the forward slash after "/preview/" and replace it with `localhost:8000/`
5. Check your console for debugging info
6. Once you're finished, remove `define('DANGEROUS__WORDSBY_PUBLIC_PREVIEWS', true);` from your wp-config.php.

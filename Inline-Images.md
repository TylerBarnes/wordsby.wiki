Wordsby checks all post data for images and replaces them with local fluid image versions.
By default this is only done on the top level of post data to transform the post_content field. If you want to recurse into your ACF fields and replace images that point to your WP install into local fluid images, set recursive to true in the plugin options.
You can also pass any image sharp fluid options here as well.

```javascript
  {
    resolve: "gatsby-plugin-wordsby",
    options: {
      inlineImages: {
        recursive: true,
        maxWidth: 1000
      }
    }
  }
```
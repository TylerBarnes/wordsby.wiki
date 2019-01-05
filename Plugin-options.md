## ignorePaths
This prevents gatsby from building paths that match a specific regex.
```javascript
{
  resolve: 'gatsby-plugin-wordsby',
  options: {
    ignorePaths: [
      'annoying_post_type/*', 
      'weird_internal_page/*'
    ]
  }
}
```
If you're using Netlify and the plugin [`gatsby-plugin-netlify`](https://www.gatsbyjs.org/packages/gatsby-plugin-netlify/), previews will be broken due to security headers disallowing cross origin iframes. This is good but we still want to be able to preview our gatsby site (using an iframe) from WordPress. Configure your plugin in gatsby-config.js as follows:

```javascript
    {
      resolve: 'gatsby-plugin-netlify',
      options: {
        headers: {
          '/*': [
            'X-Frame-Options: allow-from https://admin.your-admin-url.com',
            `X-XSS-Protection: 1; mode=block`,
            `X-Content-Type-Options: nosniff`,
          ],
        },
        mergeSecurityHeaders: false,
      },
    },
``` 
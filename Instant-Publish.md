For the client that can't wait 2 minutes, this feature brings live data to gatsby!

## Setup
In `gatsby-config.js` add the following:

```jsx
    {
      resolve: "gatsby-plugin-wordsby",
      options: {
        instantPublish: true
      }
    },
```

## How it works
On every build, the build time is saved. On every page load Wordsby checks with WP when the last publish time was for the current page. If the last build time was before the last publish time, the current page data is stale. A fetch request is then made to your WP install and when the data comes back it's hydrated into the page.
This data is then stored in sessionstorage so if the user navigates and comes back, additional fetch requests aren't needed. Once the data is no longer stale, the session storage data is deleted and static data continues to be used.

## Debugging / testing
If your templates work with previews, they likely work with instant publish. You should test them out anyway though. In `gatsby-config.js` set instantPublish to debug:

```jsx
    {
      resolve: "gatsby-plugin-wordsby",
      options: {
        instantPublish: `debug`
      }
    },
```

Now when you run gatsby develop, all page loads will request REST api data from WP. If your page/template breaks you can use regular debugging methods to figure out which field isn't working properly.
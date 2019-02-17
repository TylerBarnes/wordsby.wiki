To enable Yoast support, add it to your WP install, then go to development->SEO->social->facebook and add an image under "Default settings". If you don't add this image, your builds will fail.
Next make sure you've added a frontend url at development->wordsby from the side menu in your WP install.
After completing these steps, save at least one page or post so yoast data gets saved to your gatsby repo. 

Wordsby is aware of which plugins are active on your WP install. If Yoast is active it will pass through the appropriate data to React Helmet. OG tags, titles, and meta descriptions are all currently supported except for og:locale and fb:app_id.
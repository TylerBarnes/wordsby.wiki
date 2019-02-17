__NOTE:__ It appears Yoast data isn't server side rendering currently. There will be a fix for this shortly.

Before adding Yoast, you need to first [connect your WP install to your gatsby repo](https://github.com/TylerBarnes/wordsby/wiki/Github---Gitlab-integration-setup).

To enable Yoast support: 
1. Install and activate Yoast SEO
2. go to development->SEO->social->facebook and add an image under "Default settings". If you don't add this image, your builds will fail.
3. Make sure you've added a frontend url at development->wordsby.
4. Save at least one page or post so yoast data gets committed to your gatsby repo. 

Wordsby is aware of which plugins are active on your WP install. If Yoast is active it will pass through the appropriate data to React Helmet. OG tags, titles, and meta descriptions are all currently supported except for og:locale and fb:app_id.
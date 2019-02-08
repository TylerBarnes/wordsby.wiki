To enable Yoast support, first install Yoast and add some titles and meta descriptions to your posts.
Make sure you've added a frontend url at development->wordsby.
Wordsby is aware of which plugins are active on your WP install. If Yoast is active it will pass through the appropriate data to React Helmet. OG tags, titles, and meta descriptions are supported except for og:locale and fb:app_id.
Menu data lives at `/wordsby/data/menus.json` in your gatsby site.
This file is updated via github or gitlab api every time you save a menu.
You can call menus by their slug using the Wordsby component `<MenuItems />`

```jsx
import MenuItems from "../wordsby/MenuItems"; // this file is in wordsby-starter
```

For simplicity you can use `<MenuItems slug="slug-name" />` to return a group of gatsby links.

For more control use children as a function to get the menu items:

```jsx
<MenuItems slug="main-menu">
  {items => {
    return items.map(({ url, active, activeParent, title }) => (
      <Link
        key={url}
        to={url}
        className={active || activeParent ? "active" : ""}
      >
        {title}
      </Link>
    ));
  }}
</MenuItems>
```
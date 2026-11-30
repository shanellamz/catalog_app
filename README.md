# Catalog App

The catalog uses `LayoutBuilder` to choose a layout from the width it is given, following the Material 3 window size classes. Below 600 px it shows a `ListView.builder` of `ProductTile`s, from 600 to 839 px a two-column `GridView.builder` of `ProductCard`s, and from 840 px up a three-column grid, because cards need more room than a list row to stay readable. I used `LayoutBuilder` instead of `MediaQuery` so the layout responds to the space the widget actually receives. Light and dark themes are both generated from one seed color with `ColorScheme.fromSeed`, and all widget colors come from the color scheme, so the dark mode toggle works without extra color definitions.

## Screenshots

![List layout](screenshots/list.jpg)
![Two-column grid](screenshots/2_column.jpg)
![Three-column grid](screenshots/3_colum.jpg)
![Dark mode](screenshots/4_darkmode.jpg)
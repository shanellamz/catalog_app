# Catalog App

My catalog app picks its layout based on how much width is available, using `LayoutBuilder` and the Material 3 breakpoints. On narrow screens (under 600 px) it shows a simple scrolling list built with `ListView.builder`, where each row is a `ProductTile`. Once the screen is 600 to 839 px wide, it switches to a two-column `GridView.builder` of `ProductCard`s, and at 840 px and wider it shows three columns. I chose a grid for wider screens because a card with a large photo needs more room than a single list row, and a list would leave a lot of empty space. I used `LayoutBuilder` instead of `MediaQuery` because it measures the space the widget is actually given, not the size of the whole window. For the colors, I made the light and dark themes from one seed color using `ColorScheme.fromSeed`. My widgets take their colors from the theme instead of hard-coding them, so the dark mode button works without any extra color setup.

## Screenshots

![List layout](screenshots/list.png)
![Two-column grid](screenshots/2_column.png)
![Three-column grid](screenshots/3_colum.png)
![Dark mode](screenshots/4_darkmode.png)

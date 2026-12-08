
## Find Any Color Across Every Collection

Search Colors searches the complete QMC color library without requiring you to know which collection contains a color. The panel stays open while you try different results, making it easy to compare related colors.

![Blender QMC](https://github.com/don1138/blender-qmc/blob/main/imx/wiki/blender-qmc-search-colors.jpg)

---

## Opening Search Colors

- In the 3D Viewport sidebar, open `Quick Tools > Quick Material Colors > Search Colors`.
- Enter a search term, choose a hue, or filter by collection to display results.

## Searching

Search by:

- Color name
- Catalog or paint code
- Collection name
- Subcollection name

Multiple search terms work together. For example, `RAL blue` finds colors containing both terms rather than every RAL color and every blue color.

Search for `Ford 1958` to find the palette under Car Colors, or enter a Behr paint code such as `T27-01`.

Use the **X** button to clear the text search.

## Filtering by Hue

- Choose **Neutral**, **Red**, **Yellow**, **Green**, **Cyan**, **Blue**, or **Magenta** to limit results to that hue family.
- Choose **All** to remove the hue filter.

The **Neutral** filter includes whites, grays, blacks, and other colors with very little saturation.

## Filtering by Collection

Expand **Filter by Collection** to include or exclude individual collections.

All collections are selected by default.

- **All** selects every collection.
- **None** deselects every collection so you can choose only the collections you want.

Collection and hue filters can be combined with a text search.

## Sorting Results

- **Relevance** prioritizes exact matches and ranks other results by how closely they match the search terms. It is automatically selected when you enter a search term and can be used only during text searches.
- **Alphabetical** sorts by color name.
- **Collection** groups colors by collection, then sorts them by name.

Use the arrow beside the sorting menu to reverse Alphabetical or Collection order. Relevance order cannot be reversed.

## Applying a Color

- Each result displays the color name and its collection.
- Hover over a result to see its collection, HEX value, and HSV values. Where available, the tooltip also shows the subcollection and paint code.
- Click a result to apply it.

Search Colors uses the current **Selected Nodes Only**, **Rename Material**, **Set Viewport Color**, and **Set World Background** settings from the main Quick Material Colors panel.

The first 50 matches are displayed. Click **Show More** to add the next 50 results.

---

## Notes

- Added in version 1.16.0
- Renamed from Color Finder in version 1.20.0
- Requires Blender 4.5 or later

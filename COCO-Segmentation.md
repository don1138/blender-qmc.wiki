COCO (Common Objects in Context) is a dataset developed for computer vision research, including object recognition and semantic segmentation.

Semantic segmentation assigns a category to each pixel in an image. Instead of representing the natural appearance of an object or surface, colors identify what it is. A car, a tree, a road, and a building each receive a distinct color, regardless of their actual appearance.

In Blender, these colors can be used to create color-coded scenes, segmentation maps, synthetic training data, and visual classifications of objects and surfaces.

## The Collection

QMC includes 183 colors based on the COCO-Stuff classification system:

- **Undefined** — 1 color
- **Things** — 91 colors
- **Stuff** — 91 colors

Things are discrete, identifiable objects, such as people, animals, vehicles, appliances, and furniture.

Stuff consists of surfaces, materials, and environmental elements, such as vegetation, water, roads, walls, floors, and textiles.

Both Things and Stuff are organized into indoor and outdoor categories.

![COCO Segmentation Color Chart](https://github.com/don1138/blender-qmc/blob/main/imx/coco-segmentation.jpg)

## Notes

- The collection includes class IDs 0–182.
- Segmentation color mappings vary among software and datasets. Verify compatibility with your intended application.
- Added to QMC in version 1.6.0, July 5, 2024.

## References

- [COCO Dataset](https://cocodataset.org/)
- [COCO-Stuff Dataset](https://github.com/nightrome/cocostuff)
- [COCO-Stuff Class Definitions](https://github.com/nightrome/cocostuff/blob/master/labels.md)
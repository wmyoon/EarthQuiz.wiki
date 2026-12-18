## How borders are drawn

On the world map, borders follow Natural Earth, which draws them as they stand in practice (de facto), not as they are claimed. On the China map, they follow World Bank Official Boundaries. Shapes are simplified so that maps load quickly, which leaves out the smallest details.

A country's outline on its own is more detailed, with disputed borders where the map has them. Grey in an outline is land on the same island that the games don't ask about.

EarthQuiz takes its lines from these sources as they are. It doesn't draw borders of its own.

## Two kinds of shape

**The maps and the globe** use simplified shapes, so that they load quickly on a phone. Neighbours share exactly the same border line, so there are no gaps or overlaps between them, and island countries keep all their islands. Location answers are scored against these shapes.

**A place shown on its own** (an Outline question, Silhouette, a Learn page) uses a more accurate outline, which follows the real coast closely. These are only pictures: the maps, the globe and the scoring don't use them.

## Projections

Every flat map is drawn so that areas are true to size. A map of plain longitude and latitude would stretch places near the poles, and make size questions unfair.

| Where | Projection |
|---|---|
| World map | Equal Earth |
| China map | Albers equal-area conic |
| A place on its own | Lambert azimuthal equal-area, centred on the place |
| Globe | A 3D globe where the device can run one; the flat map otherwise |

## A few special cases

- **Monaco**'s border comes from OpenStreetMap, because Natural Earth's shape for it is far too large.
- **Norway**'s Outline question shows the mainland only. The map keeps Svalbard.
- Land that no question asks about is still drawn, so the map has no holes. It is never named in an answer or a hint.

Where each source comes from, and its licence, is on [Data sources](Data-sources).

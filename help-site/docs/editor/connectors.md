---
title: "Connectors, handles and measurements"
description: "Connect shapes with lines that follow them, edit shape points, snap precisely and see measurements."
---
[Help](../index.md) &gt; Writing & Editing &gt; [The toolbar](../editor/toolbar/index.md)
{ .nv-crumbs }

# Connectors, handles and measurements

Connect shapes with lines that follow them, edit shape points, snap precisely and see measurements.
{ .nv-summary }

## Connectors

Use Connector for a straight line. Use Elbow connector for a line with bends. Tap All shapes in the Shapes options to find both.

![Shape presets in the toolbar, including connector, elbow connector, arrows and measurement buttons.](../help-img/connectors.webp)

1. Choose Connector or Elbow connector.
2. Start the drag on one shape.
3. End the drag on another shape.

An end attaches to a shape when the drag starts or ends on that shape. Near a corner, edge midpoint or center, the end attaches to that point. Elsewhere, it attaches to the nearest edge.

Attached connectors follow their shapes when you move, resize or rotate them. Moving the shapes and their connectors together is one Undo step.

Deleting a shape frees the connector ends attached to it. Moving a connector alone frees each end whose shape did not move with it. Copy and paste keeps connections between shapes that you copy together.

To add arrows, tap All shapes while a connector is chosen. Choose none, start, end or both.

To change a dashed or dotted line, select the connector. Then use the line style in the selection menu. This works as it does for other shapes. See [Select](../editor/select/index.md).

## Edit points with handles

Select one shape with the lasso. Small colored handles show its points. Handles appear on line and arrow ends, polygon corners, rectangle corners and ellipse sides. They also appear on nodes and curve handles of imported paths that use simple commands.

- Drag a handle to change only that point. The line width does not scale.
- Drag inside the frame to move the whole shape.
- Drag a white frame corner to resize the shape.
- Drag a connector handle to move or reattach one end.
- Drag the middle handle of an elbow connector to move its bend.

## Snapping

While you draw a shape or drag a handle, points snap to nearby targets. The targets are shape corners and centers, line ends, line intersections, and grid intersections on grid or dot paper.

When a line end is close to a 15 degree step, it snaps to that step. Ordinary handwriting never snaps.

To stop all snapping, turn off Alignment guides. It appears in the editor menu and in Settings.

When you move a lasso selection, guides also align its edges and center with visible objects in the same row or column. This works in Pages and Infinite view.

## Measurements

While you draw or edit a shape, a small label shows its measurements. For a line, the label shows its length and angle. For other shapes, it shows the width and height.

In the Shapes options, tap All shapes, the three small shapes, to set the labels. You can set three things:

- The unit: mm, cm, in or pt.
- The drawing scale.
- Whether labels show.

Use 1:1 to measure the page as printed. At another scale, such as 1:100, the labels show the scaled value and the scale. Labels are never added to the page.

Drawing shapes and filling areas are in the Shapes topic.

## Related topics

<div class="nv-related" markdown>

- [Shapes](../editor/shapes.md)
- [Ruler](../editor/ruler.md)
- [Select](../editor/select/index.md)

</div>

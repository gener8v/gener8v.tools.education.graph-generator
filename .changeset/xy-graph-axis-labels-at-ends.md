---
"@gener8v/graph-generator": patch
---

Fixed: on an x,y graph whose axes cross inside the drawing (two or four quadrants), the axis labels are drawn at each axis's positive end: "x" just past the right end of the x-axis and "y" just above the top of the y-axis. An x label too long to fit whole there goes below the drawing instead, ending under the x-axis's right end, with every word it had before. Before, the x label sat centered below the drawing and the y label on its left edge, where each looked like it named the other axis. A first-quadrant graph, whose axes run along the edges, is drawn as before. A tick spacing given in the description never changes; for a labelled graph whose axes cross, the default tick spacing can change because the plot's width changes, and the text alternative states the spacing drawn.

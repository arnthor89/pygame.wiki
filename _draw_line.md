# [_draw_line](https://github.com/arnthor89/pygame/blob/master/src_py/draw_py.py#L186)

## Description
The purpose of the function is to draw a close approximation of a straight line between two points into a raster (grid of pixels). The algorithm is an implementation of the [Bresenham's line algorithm](https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm). To this scope the function takes as parameters the surface where you want to draw a line, the desired color, the x and y coordinates of the first point and finally the x and y coordinates of the second point.

## Complexity
The function has a CC of 11 and it's not very long (54 NLOC). The complexity is due to the algorithm's implementation. Even if the algorithm's logic is not so difficult to be understood, the implementation still requires to handle some different cases. Therefore it follows the quite high complexity of the function.

## Refactoring strategy
A simple way to refactor the function could be to split it into the two main cases: draw a line rather horizontal (with slope < 1) and draw a line rather vertical (with slope >= 1). The condition could be checked outside two smaller functions that implement the two cases. More specifically:
- _draw_line: lines 194-199, if slope > 1: _draw_line_rather_horizontal, else: _draw_line_rather_vertical;
- _draw_line_rather_horizontal: lines 205-217;
- _draw_line_rather_vertical: lines 222-235.
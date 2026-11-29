# Linear algebra visualizations

Lukas Schreyögg · Physics B.Sc., TU Munich

Linear algebra was the first course at TU Munich where pictures helped me more than formulas: a matrix is a map of the plane, and most of its properties can be seen in what it does to a grid. I am building small interactive pages for these ideas: one picture to drag, the few numbers that go with it, and a check against an exact result.

**Try it:** https://lukasschreyoegg.github.io/linear-algebra-visualizations/

## Planned pages

The first pages are being built:

- Linear maps: drag the images of the basis vectors and watch the grid deform; the determinant as signed area
- Eigenvectors: the directions a matrix only stretches
- Systems of linear equations: lines and planes that meet in a point, nowhere or along a line
- Change of basis: the same vector in two coordinate systems
- Projection and least squares: Gram–Schmidt step by step and the best-fit line
- Quadratic forms: ellipses and hyperbolas and their principal axes

## Running it

Open `index.html` in any browser. Every page is a single HTML file with plain JavaScript, no build step and no libraries.

## How it was made

I build this together with Claude (Anthropic) as a coding assistant. The idea, the choice of what to show and the checks are mine. Most of the JavaScript is written by Claude.

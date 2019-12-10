## Available Shapes

There are a variety of shapes available for drawing purposes. The generic shapes are:
* arc
* arrow
* circle
* ellipse
* n_gon (N sided regular polygons)
* polygon
* rectangle
* star
* triangle

## Arc

Here, **arc** refers to the portion of the circumference of a circle. The **(x,y)** coordinates used in the interface represent the center point of the circle on which the arc is produced. The **radius** is the distance from that point to any point on that arc. The final information needed to produce the arc is the angle (in degrees) at which the arc is to start and the angle at which the arc is to stop. Negative angle number specifications represent traveling counter clockwise. Positive angle numbers represent traveling clockwise. (This was done to be consistent with the rotation mechanism in the library).

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'arcs.pdf');
let txtOps = {color:'#000000', size: 10};

let x = 100;
let y = 100;
let r = 50;

recipe
    .createPage('letter')
    .circle(x, y, 2, {color:'red', width:.5})  // indicate arc center point

    .arc(x, y, r, 0, 90)
    .text('0°', x+r+5, y,txtOps)   // label start and ... 
    .text('90°', x, y+r+5,txtOps)  // ... ending angles of arc

    .arc(x, y, r, -90, -180)
    .text('-90°', x-15, y-r-13,txtOps)
    .text('-180°', x-r-30, y-10,txtOps)
    .endPage()
    .endPDF();
```
Results in the following image:

![Arc example](https://github.com/shaehn/hummusRecipe/wiki/images/arcs.png)

### Arc to Sector
The **-sector:true** option of the interface instructs **arc** to render the arc sector lines, which are the radial lines from each end of the arc to the arc center point. The following sample code produces the Sector of Circles picture seen below.

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'arcs.pdf');
let txtOps = {color:'#000000', size: 10};

let x = 100;
let y = 100;
let r = 50;

recipe
    .text('Sectors of Circles', 220, y-r-30, {size:20, bold:true})

    .arc(x, y, r, 0, 90, {rotation:0, sector:true})
    .arc(x, y, r, -90, -180, {rotation:0, fill:'red', sector:true})
    .text('showing sector & fill', x-r,y+r+21,txtOps)

    .arc(x+120, y, r, 90, -90, {rotation:0})
    .arc(x+120, y, r, 90, 270, {rotation:0, fill:'green', stroke:'default'})
    .text('fill and nofill', x+120-r/2,y+r+21,txtOps)

    .arc(x+240, y, r, -140, 120, {sector:true})
    .text('sector: true\ncloses arc\nto centerpoint',x+215,y+r+21,txtOps)

    .arc(x+360, y, r, 45, -270, {rotation:0, fill:'def', sector:true})
    .arc(x+363, y+7, r, 45, 90, {rotation:0, fill:'red', sector:true})
    .text('PIZZA anyone?', x+360-20, y+r+21,txtOps)
    .endPage()
    .endPDF();
```
[[images/sectors.png|Sector Examples]]

Note that when using the **fill** option to color in the arc area, a different outcome will occur when the **sector** option is not used, or set to false. Instead of forming a sector, the fill will occur between the imaginary **chord** line that connects the two endpoints and the arc itself. See below.

[[images/arcfill.png|Arc Fill Examples]]

## Circle

The circle is a pretty straightforward mechanism. An **(x,y)** coordinate is provided for its center point along with a radius distance.

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'circle.pdf');
let x = 100;
let y = 100;
let radius = 50;
recipe
    .createPage('letter')
    .circle(x, y, radius)
    .endPage()
    .endPDF();
```

## Ellipse

The only difference between the circle and ellipse interface is there is an additional radius parameter for the ellipse. Note that when both radius values are identical, as expected, a circle is produced.

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'ellipse.pdf');
let x  = 200;
let y  = 100;
let rx = 40;
let ry = 97.5;
recipe
    .createPage('letter')
    .ellipse(x, y, rx, ry)
    .ellipse(x+110, y, rx, rx)   // makes a circle
    .endPage()
    .endPDF();
```

[[images/ellipse.png|Ellipse Example]]

## N_gon

The shapes produced with this interface are 'N' sided regular polygons. A regular polygon is equiangular (all angles are equal in measure) and equilateral (all sides have the same length). The minimal number of sides that can be specified with this interface is three which produces an equilateral triangle.

The interface uses the standard **(x,y)** coordinate point for positioning and it represents the center of the regular polygon. The next parameter is the radius which is the distance from the center to the vertex of the polygon. The **sides** parameter is optional and defaults to 3.

```javascript
const output = path.join(__dirname, 'output/regularPolygons.pdf');
const recipe = new HummusRecipe('new', output);
const rota = {stroke: "#ff0000", opacity:.3,  rotation:45, debug:1}
const nops = {stroke: "#ff0000", opacity:.3,  rotation:0, debug:1}
recipe
    .createPage('letter-size')
    .n_gon(200, 100, 50,  3, nops)
    .n_gon(200, 100, 50,  3, nops)
    .n_gon(200, 100, 50,  3, nops)
    .n_gon(200, 100, 50,  3, rota)
    .n_gon(300, 100, 50,  4, nops)
    .n_gon(300, 100, 50,  4, rota)
    .n_gon(400, 100, 50,  5, nops)
    .n_gon(400, 100, 50,  5, rota)
    .n_gon(200, 220, 50,  6, nops)
    .n_gon(200, 220, 50,  6, {opacity:.3,  rotation:30, debug:1})
    .n_gon(300, 220, 50,  7, nops)
    .n_gon(300, 220, 50,  7, rota)
    .n_gon(400, 220, 50,  8, nops)
    .n_gon(400, 220, 50,  8, rota)
    .n_gon(200, 340, 50, 50, nops)  // basically a circle at this point
    .n_gon(200, 340, 50, 50, rota)
    .text('All polygon vertices should be inside reference circle.', 150, 650)
    .endPage()
    .endPDF();
```
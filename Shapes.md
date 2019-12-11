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

[[images/arcs.png|Arc example]]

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

The interface uses the standard **(x,y)** coordinate point for positioning and it represents the center of the regular polygon. The next parameter is the radius which is the distance from the center to the vertices of the polygon. Following the radius is the **sides** parameter, which is optional and defaults to 3 when missing.

```javascript
const output = path.join(__dirname, 'output/regularPolygons.pdf');
const recipe = new HummusRecipe('new', output);
const nops = {stroke: "red"}
recipe
    .createPage('letter')
    .n_gon(200, 100, 30, nops)      // optional sides parameter defaults to 3
    .n_gon(275, 100, 30,  4, nops)
    .n_gon(350, 100, 30,  5, nops)
    .n_gon(425, 100, 30,  6, nops)
    //.line([[150,100],[475,100]], {width:.5})
    .endPage()
    .endPDF();
```
The code above produces the following regular polygons; equilateral triangle, square, pentagon, and hexagon.

[[images/ngon.png|Regular Polygons]]

 Note that the bases of the polygons do not align. However, they do align on their centers as can be seen in the following picture (uncomment the **line** interface in the program and add **debug=1** to nops above produces that set of images. The **debug** option makes the center and the circle which encompasses the polygon visible.)

[[images/ngon-debug.png|Regular Polygons]]

Note, at the current radius setting, when the **sides** parameter reaches 50, the resulting image is effectively a circle.

## Polygon

This is the generic interface which all the other polygon generation interfaces use to produce their final output. Its main parameter is an array, of **(x,y)** coordinates specifying the points to which lines will be drawn. The list of points does not have to resolve into closing the polygon to the first point in the list, the polygon interface will do that for you. (I happened to find it vary tedious to specify points to get simple geometric constructs. That is why I introduced polygon generator functions). The following generates a stylized letter 'M'. Points absconded from the web.

```javascript
const output = path.join(__dirname, 'output/polygon.pdf');
const recipe = new HummusRecipe('new', output);
recipe
    .createPage('letter')
    .polygon([[118, 253],[137, 193],[4, 254]], {fill: "#a32a60",})
    .polygon([[37, 154],[137, 193],[4, 254]], {fill: "#e6385d"})
    .polygon([[37, 154],[137, 193],[113, 117]], {fill: "#f04883"})
    .polygon([[37, 154],[80, 24],[113, 117]], {fill: "#f286b7"})

    .polygon([[231, 80],[89, 6],[209, 5]], {fill: "#83d0e2"})
    .polygon([[231, 80],[89, 6],[139, 147]], {fill: "#00b1cf"})
    .polygon([[231, 80],[176, 250],[139, 147]], {fill: "#4aa4bf"})
    .polygon([[231, 80],[176, 250],[276, 210]], {fill: "#2d7aa6"})
    .polygon([[289, 250],[176, 250],[276, 210]], {fill: "#223a7a"})

    .polygon([[289, 250],[276, 210],[311, 196]], {fill: "#398940"})
    .polygon([[248, 132],[276, 210],[311, 196]], {fill: "#5eaa46"})
    .polygon([[252, 21],[231, 80],[251, 140],[311, 196]], {fill: "#9ac43c"})

    .polygon([[408, 93],[378, 5],[261, 6]], {fill: "#ffd83f"})
    .polygon([[408, 93],[313, 149],[261, 6]], {fill: "#fbb146"})
    .polygon([[408, 93],[313, 149],[440, 187]], {fill: "#f99233"})
    .polygon([[348, 251],[313, 149],[440, 187]], {fill: "#ef493d"})
    .polygon([[348, 251],[462, 251],[440, 187]], {fill: "#d12c2a"})
    .endPage()
    .endPDF();
``` 
[[images/polygon.png|Polygon example]]

## Rectangle
Ok, now we get to the boring box interface, also known as the rectangle. It requires an **(x,y)** position point which is the top-left corner of the rectangle. Then the **width** followed by the **height** parameters is all that is needed to finish defining the rectangle. (It may be boring, but a very necessary component in background highlighting of text boxes)

```javascript
const output = path.join(__dirname, 'output/box.pdf');
const recipe = new HummusRecipe('new', output);
recipe
    .createPage('letter')
    .rectangle(100,200,100,50)
    .circle(100,200,2,{color:'red', width:.5})  // marks top-left corner of rectangle
    .endPage()
    .endPDF();
```

[[images/rectangle.png|Rectangle Example]]

## Star

The star interface also makes a regular polygon, except in the form of star shapes. It too uses the generic polygon interface to actually produce the final generated image. Being a regular polygon, it requires the **(x,y)** center point along with a radius parameter giving the distance to each star vertex/point. The next parameter is the number of **points** that are desired on the star. The minimum number of points allowed is 5. (This is the default value when the parameter is missing)

```javascsript
const output = path.join(__dirname, 'output/box.pdf');
const recipe = new HummusRecipe('new', output);
recipe
    .createPage('letter')
    .text("Look at\nthem STARS!", 130,320, {size:20,color:'red'})
    .star(300, 340, 50,     {fill: "#0000ff", })  // default 5 points used here
    .star(400, 340, 50,  6, {fill: "#0000ff",  opacity:.3, rotation:30})
    .star(200, 450, 50,  7)
    .star(300, 450, 50,  8, {fill: "#0000ff",  opacity:.3})
    .star(400, 450, 50,  9, {fill: "#0000ff",  opacity:.3})
    .star(200, 560, 50, 10, {fill: "#0000ff",  opacity:.3})
    .star(300, 560, 50, 11, {fill: "#0000ff",  opacity:.3})
    .star(400, 560, 50, 40)
    .endPage()
    .endPDF();
```

[[images/stars/png|Star Examples]]

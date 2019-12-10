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

The following text will give examples of creating the above various shapes.

## Arc

Here, **arc** refers to the portion of the circumference of a circle. The **(x,y)** coordinates used in the interface represent the center point of the circle on which the arc is produced. The **radius** is the distance from that point to any point on that arc. The final information needed to produce the arc is the angle (in degrees) at which the arc is to start and the angle at which the arc is to stop. Negative angle number specifications represent traveling counter clockwise. Positive angle numbers represent traveling clockwise. (This was done to be consistent with the rotation mechanism in the library) specification.

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'arcs.pdf');
let x = 120
let y = 120
let r = 50
let txtOps = {color:'#000000', size: 10};

recipe
    .createPage('letter')
    .arc(x, y, r, 0, 90)
    .text('0°', x+r+5, y,txtOps)   // label start and ending positions of arc
    .text('90°', x, y+r+5,txtOps)

    .arc(x, y, r, -90, -180)
    .text('-90°', x-15, y-r-13,txtOps)
    .text('-180°', x-r-30, y-10,txtOps)
    .circle(x, y, 2, {color:'red', width:.5})  // marks center point
    .endPage()
    .endPDF
```
![Arc example](https://github.com/shaehn/hummusRecipe/wiki/images/arcs.png)

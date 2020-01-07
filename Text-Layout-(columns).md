## Layout
The **layout** interface provides the user with the ability to format text in columns. The user provides a _layout identifier_ which can be either a number or string, the page positioning coordinates, and the width and height of the column. The _layout identifier_ allows the user to tie multiple columns together so that a single (or multiple) **text** calls can can be used to fill/flow text into each of the columns; something like a newspaper or document layout. Following is example code producing such a text layout. Note that there are 3 calls to layout using the same layout identifier. The text will be loaded into the columns in the order of the layout calls.

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'multicolumn.pdf');
const lorem = 'Lorem ipsum dolor sit amet, ...';  // Not all shown here for simplicity.
const numbers = {color:'#781e1b', size:20};

recipe
   .createPage('letter')
    .text('Multiple layouts with auto text fill.', 100, 280,{color:'red'} )
    .arrow(175, 405, {fill:'red', rotation: 90, at:'tail', head:[10,5], shaft:[8,1]})
    .arrow(253, 620, {fill:'red', rotation:-70, at:'tail', head:[10,5], shaft:[325,1]})
    .text('1', 80,  340, numbers)
    .text('2', 80,  530, numbers)
    .text('3', 520, 430, numbers)

    .layout(2, 100, 300, 150, 100 ) // column 1
    .layout(2, 100, 430, 150, 200 ) // column 2
    .layout(2, 370, 300, 140, 280 ) // column 3

    .text(lorem, {
        layout:2,
        flow: false,
        textBox:{
            textAlign: 'justify',  
            style:{width:.5}     // provides frame around text columns
        }})
    .endPage()
    .endPDF();
```
See that the _layout identifier_ is referenced by the **text** interface _layout_ option. This is how the **text** interface is made aware of layout elements. Since **text** is not providing any positioning, the _flow_ option is set to false so that another **text** call does not have to be made to 'turn off' text flow (text will not be emitted until flow is turned off). Now look at the picture below. The arrows depict which column is chosen to continue text population. I purposely drew the column text frames to show that the text will continue to flow out of the last column, pretty much like it does in regular text simple text boxes. Don't worry, there is an _overflow_ option which will be discussed later to handle this situation.

[[images/multipleLayouts.png|Multiple Text Columns]]

If you don't need columns in multiple unique places on a page, there is a simpler way to specify the layout. The **layout** interface has two options, _columns_ and  _gap_, that can be used to divide up the given layout width and specify the distance between the given columns (_gap_ is optional with default equal to 1/4 inch).

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'singleLayout.pdf');
const lorem = 'Lorem ipsum dolor sit amet, ...';  // Not all shown here for simplicity.

let x = 72;
let y = 52;
let id = 1;

recipe
    .createPage('letter')
    .text('Multiple columns with auto text fill using single "layout".',
       x, y-20,{color:'red'})
    .layout(id, x, y, 500, 200, {columns:3, gap: 10})
    .text(lorem, {
        layout:id,
        flow: false,
        textBox:{
            padding: 2, 
            textAlign: 'justify',  
            style:{width:.5}}})    // show text frame
    .endPage()
    .endPDF();
```

[[images/singlelayout.png|Multiple Text Columns, Single Layout]]

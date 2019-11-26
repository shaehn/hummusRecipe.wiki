# Text Flow Examples

The following code will produce a paragraph of text on a letter sized document called _flow-text.pdf_ (see picture below). The text is broken into 3 separate segments, coloring the separate segments differently and illustrating the default text background hiliting.
Notice that no position coordinates are given to the **text** calls. When no initial positioning information is given, the default is to start and end at the document margins.

```javascript
const output = path.join('flow-text.pdf');
const recipe = new HummusRecipe('new', output);
const lorem = 'Lorem ipsum dolor sit amet, ...';  // Not all shown here for simplicity.

recipe
   .createPage('letter')
   .line([[540,10],[540,300]], {lineWidth:.5})
   .line([[72,72],[560,72]], {lineWidth:.5})
   .text(lorem.slice(0, 500), {rotation:0 ,opacity:1, textBox:{textAlign:'left'}})
   .text(lorem.slice(500,510), {color:'red', hilite:true})
   .text(lorem.slice(510), {color:'green', hilite:false})
   .text('',{flow:false})
   .text('Simple Text Flow, 3 segments, showing color change and hilite',72,52,{color:'#000000'})
   .endPage()
   .endPDF();
```
Results in:

![Simple Text Flow](https://github.com/shaehn/hummusRecipe/wiki/images/simple-text-flow.png)
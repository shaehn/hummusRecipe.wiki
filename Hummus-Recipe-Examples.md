## Text Flow

Normally, each call to the **text** interface will produce a separate text box. However, with the addition of the **flow** option, multiple calls to **text** can be used to construct a more elaborate text box layout; one with differing characteristics for the text submitted with each call. The text flow mechanism can be activated using the **flow:true** option, or by not specifying position coordinates when making the text call. Termination of text segment gathering is done by supplying a **flow:false** value to the last text segment call, which may be an empty segment, or by making another **text** call with a new set of position coordinates. (Of course, if this newly positioned text is to also be using text flow, **flow:false** should be used to terminate the previous flow.) One important thing to remember is that the text characteristics are inheritable. This means if the first text segment starts with red colored text, all subsequent calls will also use red text unless it is changed in the subsequent call(s).

## Text Flow Examples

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
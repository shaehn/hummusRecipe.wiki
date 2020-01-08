## Table
The **table** interface allows a user to place text data in tabular form. This is a rich interface with multiple options to give the user control over the presentation of the contents in the table all the way down to individual cells. The simplest call to **table** requires and x,y coordinate position and an array of objects holding the _contents_ to be put into table form. Each object in the _contents_ array represents a row of data to be placed in the table. The object properties represent one of the columns in the table. The order of the columns is determined by the order of the properties in the first element of the array.

The example below is going to use an array of objects with the properties: name, address, city, state, job.

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'simpleTable.pdf');

const contents = [{
    name: "Steven Haehn",
    address: "257 Banana Ave.",
    city: "Colorado Springs",
    state: "Colorado",
    job: "computer programmer"
    }, ...     // Not all shown here for simplicity.
];

recipe
    .createPage('letter')
    .table(50, 52, contents)
    .endPage()
    .endPDF();
```
[[images/simple-table.png|Simple Table]]

As can be seen, the text is put into columnar form with no header nor cell or border lines. The column order follows that of the first _contents_ record property keys. Note that data in columns can be missing as can be seen in row 5, column 3, but since record one is used to determine what columns are to be produced, it better have all the properties it needs to produce the desired set of columns. The default column width for all the columns is 100 points.

### Border
To envision the formatted text to look more like a table, borders can be applied. The simplest form of the _border_ option is to set its value to the boolean _true_.

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'simpleTable.pdf');

const contents = [{
    }, ...     // Not all shown here for simplicity.
];

recipe
    .createPage('letter')
    .table(50, 52, contents, {border:true})
    .endPage()
    .endPDF();
```
[[images/simple-tableWithBorder.png|Simple Table With Border]]

It can also be an object with properties that can change the line thickness, or color of the line as shown below.

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'simpleTable.pdf');

const contents = [{
    }, ...     // Not all shown here for simplicity.
];

recipe
    .createPage('letter')
    .table(50, 52, contents, {border:{stroke:'#000000', width:1}})
    .endPage()
    .endPDF();
```
[[images/simple-tableWithBorderColor.png|Simple Table With Color Border]]

### Header
To produce a header for the table, use the _header_ option. Its value can be as simple as a boolean _true_, or a complicated object which honors all the **text** interface options. (Now don't get carried away here, the _rotation_ option will certainly be honored, but all that will happen is that the cell will get rotated and the results won't be pretty). Note what happens when _header_ is set to _true_. The names of the object record properties become the column titles, in bold, and centered. (The _border_ is included to enhance the visual presentation)

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'simpleTable.pdf');

const contents = [{
    name: "Steven Haehn",
    address: "257 Banana Ave.",
    city: "Colorado Springs",
    state: "Colorado",
    job: "computer programmer"
    }, ...     // Not all shown here for simplicity.
];

recipe
    .createPage('letter')
    .table(50, 52, contents, {header:true, border:true})
    .endPage()
    .endPDF();
```
[[images/simple-tableWithHeader.png|Simple Table With Header]]

Now let's change the _header_ option into an object with cell defining attributes. In the example below, each header cell will get some _padding_, have its text aligned to the left and change the cell text color. (Think of the _cell_ option as an alternate name for the **text** interface's _textBox_ option.)

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'simpleTable.pdf');

const contents = [{
    }, ...     // Not all shown here for simplicity.
];

recipe
    .createPage('letter')
    .table(50, 52, contents, {
        border: true,
        header:{
            color:'red', 
            cell:{padding:[8,2,8,2], textAlign:'left'}}})
    .endPage()
    .endPDF();
```
[[images/simple-tableWithCustomHeader.png|Simple Table With Custom Header]]

### Row
The _row_ option gives the user the ability to specify text properties that can be applied to all the cells in a table row. Its 2 important properties are _cell_ and _nth_. The _cell_ property is used to apply text properties to the individual rows, the same as the _cell_ property used in the _header_ option. The _nth_ option can take on 2 values; 'even' or 'odd'. When the _nth_ is used, then the row _cell_ properties are only applied to the even rows or the odd rows, dependent on the value of _nth_.

So now to make the example table a little more sophisticated, let's add a background color to every odd row in the table.

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'simpleTable.pdf');

const contents = [{
    }, ...     // Not all shown here for simplicity.
];

recipe
    .createPage('letter')
    .chroma('gray', "#dddddd")
    .table(50, 52, contents, {
        header: {cell:{padding:[8,2,8,2], textAlign:'left'}}, 
        border: {stroke:'gray'},
        row: {nth:'odd', cell:{style:{fill:'gray'}}})
    .endPage()
    .endPDF();
```
[[images/table-oddrow.png|Table With Custom Odd Row]]

### Column Customization
Now its time to start moving away from the simple defaults of the **table** interface to get more control over the resulting format. The first option to help with this is called _columns_. The _columns_ option points to an array of objects which describe the attributes that are to be applied to an individual table column. These attributes are as follows:

* **name** - its value is the name of the content data field to be associated to the column (**mandatory**).
* **text** - is the text for the title to be applied to the column header (when header is exposed)
* **width** - the width of the table column
* **cell** - holds all the options that can be applied to a column table cell
* **color** - text color used in the column
* **opacity** - column text opacity
* **font** - column font
* **size** - column font size
* **renderer** - call back function for individual cell rendering

Now we take our previous table example and add a columns option.

```javascript
const HummusRecipe = require('hummus-recipe');
const recipe = new HummusRecipe('new', 'customTable.pdf');

const contents = [{
    }, ...     // Not all shown here for simplicity.
];

const columns = [

    //      Column          Associated     Other
    //      Title           Data Field     Attributes

    { text: "Name",       name: "name",    width: 110 },
    { text: "Address",    name: "address", width: 130 },
    { text: "City/Town",  name: "city",    width: 100 },
    { text: "State",      name: "state",   width: 80  },
    { text: "Occupation", name: "job",     width: 100, color: 'red', size: 10 }
];

recipe
    .createPage('letter')
    .chroma('gray', "#dddddd")
    .table(50, 52, contents, {
        columns: columns,    // customizes columns of table
        header: {cell:{padding:[8,2,8,2], textAlign:'left'}}, 
        border: {stroke:'gray'},
        row: {nth:'odd', cell:{style:{fill:'gray'}}})
    .endPage()
    .endPDF();
```
[[images/table-customColumns.png|Table With Custom Columns]]

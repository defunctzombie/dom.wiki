## dom(selector | html | array)

The ```dom``` function wraps the value for a single or set of HTML Elements for access through all of the documented functions for traversing, manipulating, and otherwise working with the matched elements.

All of the functions on the return value return either the requested value or the List itself. To access the raw HTMLElements, use the ```[ ]``` operator.

## [ ] operator for raw HTMLElement

The return value of ```dom``` is a ```List``` object which behaves similar to the ```Array``` javascript class. To access the raw HTMLElements from the list use the ```[ ]``` operator.

```javascript
var list = dom('<div>foo></div><div>bar</div>');

list[0]; /// HTMLDivElement for foo
list[1]; /// HTMLDivElement for bar
```

This also works with selectors.

```javascript
var list = dom('<ul><li>foo</li><li>bar</li></ul>');

var lis = list.find('li');
lis[0]; // HTMLLiElement for foo
lis[1]; // HTMLLiElement for bar
```

## .length property

Because the result of a call to ```dom``` is similar to an array, you can also access the ```.length``` property to see how many top level elements are matched.

```javascript
// since we created two divs at the top level
dom('<div>foo></div><div>bar</div>') === 2;

// the `li` do not impact the number of top level elements
dom('<ul><li>foo</li><li>bar</li></ul>') === 1;

// if we look for `li` elements then we get the number found
dom('<ul><li>foo</li><li>bar</li></ul>').find('li').length === 2;
```


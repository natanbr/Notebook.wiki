### Adding class dynamically:
* `[ngClass]="{ 'has-danger': boolean , 'has-success': object.isValid && .. }"` - boolean for adding a class
* `[ngClass]=colorBadgeStyle(item)` - Calling a function to return the css class as a string
  Can be used inside `ngFor` loops where `item is one of items` 
* `class="btn btn-{{btnClass}}"` - Adding class from parameter [example](https://codepen.io/rakeshsharma/pen/KpeOda)
* `[class.hide]="bool_param"` add class `.hide {display: none;}`
 
### Hide element
* `[ngShow]="bool_param"` (not tested)
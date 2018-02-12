### Adding class dynamically:
* Calling a function to return the css class as a string:
`[ngClass]=colorBadgeStyle(item)`.
  Can be used inside `ngFor` loops where `item is one of items` 
* Adding class from parameter [example](https://codepen.io/rakeshsharma/pen/KpeOda)
`class="btn btn-{{btnClass}}"` 
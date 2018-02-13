### Reactive Forms
``` 
class ReactiveModelFormComponent implements OnInit {

  searchField: FormControl; // <-
  searches: string[] = []; 

  ngOnInit() {
    this.searchField = new FormControl();
  }
}
```
` <input ... [formControl]="searchField"> `
```
ngOnInit() {
    this.searchField = new FormControl();
    this.searchField.valueChanges
        .debounceTime(400)
        .distinctUntilChanged()
        .subscribe(term => {
          this.searches.push(term);
        });
  }
```
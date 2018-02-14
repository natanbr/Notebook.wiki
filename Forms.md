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

### Using Observables
* using async pipe `ngFor="let result of results | async"
* `private results: Observable<SearchItem[]>;`

### Form control
* `import {ReactiveFormsModule, FormControl, FormsModule} from '@angular/forms';`
* 
```
this.searchField.valueChanges
  .debounceTime(400)
  .distinctUntilChanged()
  .subscribe(); // Need to call subscribe to make it hot!
```
### [Linking two observables together](https://codecraft.tv/courses/angular/http/http-with-observables/#_linking_two_observables_together)
calling `.distinctUntilChanged().map( term => this.service.search(term)).subscribe(value=>...)` emits `Observable<Observable<SearchItem[]>>` (value is Observable<SearchItem[]>)

Using `.switchMap( term => this.service.search(term))` emits `Observable<SearchItem[]>`
(when using async pipe we don't need subscribe)

> import 'rxjs/add/operator/switchMap';

Final version:
```
ngOnInit() {
  this.searchField = new FormControl();
  this.results = this.searchField.valueChanges 
    .debounceTime(400)
    .distinctUntilChanged()
    .switchMap( term => this.service.search(term));
}
```
> We use `do` to create side effects in our application, it lets us do things outside of just manipulating items via streams. It should be used infrequently but this is a perfect example, setting state on our component depending on where we are in the processing chain
```
    .do( () => this.loading = true)
    .switchMap( term => this.itunes.search(term))
    .do( () => this.loading = false )
```
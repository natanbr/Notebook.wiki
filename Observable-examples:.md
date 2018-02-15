### Usefull imports
```
import { Observable } from 'rxjs/Observable';
import { Subject } from 'rxjs/Subject';
import 'rxjs/add/operator/map';
import 'rxjs/add/operator/merge';
import 'rxjs/add/operator/switchMap';
import 'rxjs/add/operator/filter';
import 'rxjs/add/operator/debounceTime';
import 'rxjs/add/operator/distinctUntilChanged';
```

### Form control example
```
this.searchField.valueChanges
  .debounceTime(this.DEBOUNCE_TIME)
  .distinctUntilChanged()
  .do(input => this....)
  .filter(input => this....) // can be used also like if else
  .switchMap(term => this... return new observalbe)
  .subscribe(res => { // can be replaced with |async pipe
    this...
    this....
  });
```

### Timer example
```
import { Observable } from 'rxjs/Observable';
...
Observable.timer(0, 1000).
  .switchMap(() => OtherObservable())
  .subscribe(() => { ... })
```
### ng-container
The Angular `<ng-container>` is a grouping element that doesn't interfere with styles or layout because Angular doesn't put it in the DOM.

### ng-template
```
<ng-template>
  <p>Hip!</p>
</ng-template>
```

### ngIf
```
<.. ngIf="observable$ | async as something; else load" ...>
<ng-template #load>
```

[declare varibale in template](https://stackoverflow.com/questions/38582293/how-to-declare-a-variable-in-a-template-in-angular2/43172992#43172992)
* let
```
<.. div *ngIf="{ a: 1, b: 2 }; let variable" ...>
  <span>{{variable.a}}</span>
  <span>{{variable.b}}</span>
```
* as
```
<.. div *ngIf="{ a: 1, b: 2, c: 3 + x } as variable" ...>
  <span>{{variable.a}}</span>
  <span>{{variable.b}}</span>

export class AppComponent {
  x = 5;
}
```
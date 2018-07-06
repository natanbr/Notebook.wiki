## Option 1: Page with 2 observables: (1) main list, (2) error observables
```html
<ng-container *ngIf="list$ | async as list; else notLoaded">
    <!-- Empty List -->
    <div
        *ngIf="list.length === 0"
        class="q-empty">
        <span>{{ 'Empty List' | translate }}</span>
    </div>

    <!-- Create the list -->
    <ul>
        <li *ngFor="item of list">
            <!-- item -->
        </li>
    </ul>
</ng-container>

<!-- main container not loaded yet (must be outside the main ngIf) -->
<ng-template #notLoaded>
    <!-- Error-->
    <div *ngIf="error$ | async as error; else loading">
        <div class="q-error" #error>
            <span>{{ error | translate }}</span>
        </div>
    </div>
    <!-- Loading -->
    <ng-template #loading
        class="q-loading">
        <span>{{ '' | translate }}</span>
        <i class="m-loader"></i>
    </ng-template>

</ng-template>
```
## Option 2: single observable, error inside the main observable
```html
<ng-container *ngIf="list$ | async as list; else loading">
    <!-- Error   -->
    <div *ngIf="list.error; else noErrors">
        <div class="q-error" #error>
            <span>{{ error | translate }}</span>
        </div>
    </div>

    <ng-template #noErrors>
        <!-- Empty List -->
        <div
            *ngIf="list.length === 0"
            class="q-empty">
            <span>{{ 'Empty List' | translate }}</span>
        </div>

        <!-- Create the list -->
        <ul>
            <li *ngFor="item of list">
                <!-- item -->
            </li>
        </ul>
    </ng-template>
</ng-container>

<!-- Loading -->
<ng-template #loading
    class="q-loading">
    <span>{{ '' | translate }}</span>
    <i class="m-loader"></i>
</ng-template>
```
## Option 3: Page with 2 observables: (1) main list, (2) error observables merged to single observable
```html
<ng-container *ngIf="{ list: list$ | async, error: error$ | async } as loaded; else loading">
    <!-- Error   -->
    <div *ngIf="loaded.error; else noErrors">
        <div class="q-error" #error>
            <span>{{ error | translate }}</span>
        </div>
    </div>

    <ng-template #noErrors>
        <!-- Empty List -->
        <div
            *ngIf="list.length === 0"
            class="q-empty">
            <span>{{ 'Empty List' | translate }}</span>
        </div>

        <!-- Create the list -->
        <ul>
            <li *ngFor="item of list">
                <!-- item -->
            </li>
        </ul>
    </ng-template>
</ng-container>

<!-- Loading -->
<ng-template #loading
    class="q-loading">
    <span>{{ '' | translate }}</span>
    <i class="m-loader"></i>
</ng-template>
```
or can be merge with code with `combineLatest`
https://coryrylan.com/blog/subscribing-to-multiple-observables-in-angular-components
https://angular.io/guide/testing#testing

# Service testing
### Outside angular
```
// Straight Jasmine testing without Angular's testing support
describe('ValueService', () => {
  let service: ValueService;
  beforeEach(() => { service = new ValueService(); });
```
### Using spy service
> Prefer spies as they are usually the easiest way to mock services
```
it('#getValue should return stubbed value from a spy', () => {
    // create `getValue` spy on an object representing the ValueService
    const valueServiceSpy =
      jasmine.createSpyObj('ValueService', ['getValue']);
 
    // set the value to return when the `getValue` spy is called.
    const stubValue = 'stub value';
    valueServiceSpy.getValue.and.returnValue(stubValue);
 
    masterService = new MasterService(valueServiceSpy);
```

## Angular TestBed
```
let masterService: MasterService;
let valueServiceSpy: jasmine.SpyObj<ValueService>;

beforeEach(() => {
  const spy = jasmine.createSpyObj('ValueService', ['getValue']);

  TestBed.configureTestingModule({
    // Provide both the service-to-test and its (spy) dependency
    providers: [
      MasterService,
      { provide: ValueService, useValue: spy }
    ]
  });
  // Inject both the service-to-test and its (spy) dependency
  masterService = TestBed.get(MasterService);
  valueServiceSpy = TestBed.get(ValueService);
});
```
### Testing (services) without beforeEach()
[Testing without before each](https://angular.io/guide/testing#testing-without-beforeeach)

### Testing HTTP services
[docs](https://angular.io/guide/testing#testing-http-services)
```
let httpClientSpy: { get: jasmine.Spy };
let heroService: HeroService;
 
beforeEach(() => {
  httpClientSpy = jasmine.createSpyObj('HttpClient', ['get']);
  heroService = new HeroService(<any> httpClientSpy);
```
**for returning async data as sync function:**
```
it('should return expected heroes (HttpClient called once)', () => {
  const expectedHeroes: Hero[] =
    [{ id: 1, name: 'A' }, { id: 2, name: 'B' }];
 
  httpClientSpy.get.and.returnValue(asyncData(expectedHeroes));
 
  heroService.getHeroes().subscribe(
    heroes => expect(heroes).toEqual(expectedHeroes, 'expected heroes')
  );
  expect(httpClientSpy.get.calls.count()).toBe(1, 'one call');
});
```

# Component Test
without testing the Dom
```
const comp = new LightswitchComponent();
comp.click()
```

### @Inputs()
```
component.input = { ... }
```
> ⭐️ ...remembering to call the lifecycle hook methods as Angular does when running the app.
```
it('should welcome logged in user after Angular calls ngOnInit', () => {
  comp.ngOnInit();
  expect(comp.welcome).toContain(userService.user.name);
});
```

###  @Outputs()
```
it('raises the selected event when clicked', () => {
   comp.selected.subscribe(selectedHero => expect(selectedHero).toBe(hero));
```
## [Component DOM testing](https://angular.io/guide/testing#component-dom-testing)
> The tests in this guide are designed to run in a browser so a **nativeElement** value will always be an `HTMLElement`
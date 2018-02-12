[Link](https://codecraft.tv/courses/angular/unit-testing)

# Pipe testing
For testing pipes with no dependencies no need to create module
Just define the pip and beforeEach create new `pip = new <name>Pipt()`
Pip has only one function to test and it is the transform

# Mocks and Spies
1. Create mock object 
2. Extend the real class
`class MockService extends RealService { …override only the function we need }`
3. Spy - replace 
``` 
spyOn(service, 'functionWeSpyOn').and.returnValue(false);
expect(service.functionWeSpyOn).toHAaveeenCalled();
```

# Angular Test Bed
Easy way to create components
* used for test interaction between directive or component with it's template
* Test change detection (inputs)
* Allows use dependency injector
* Test NgModule
* User interaction

In the before each: 
* we use TestBed.configureTestingModule as a real module
* Creating a fixture - wrapper for component and templateby calling TestBed.createComponent()
* Getting the component we get the componentInstance
* Getting the injected service we call TestBed.get(Service)

# Change Detection
## Inspect components view
* El - reference to debug `element = fixture.debugElement.query(By.css('…'))`
* `Fixture` (is the component wrapper) and holds reference to debug element
  * Debug element wrapper to DOM
* `El.nativeElement.textContent`
Trigger changes
* Control changes `via: fixture.detectChanges();`

We need to call components life cycle hooks
	- `Component.ngOnInit();` + `detect`

# Async code - [link ](https://codecraft.tv/courses/angular/unit-testing/asynchronous/)
We need to resolve async calls
	- Jasmin doneThe first parameter we pass is done (done)=>{ test } in the code body:spy.calls.mostRecent().returnValue.then(() => {        fixture.detectChanges();        expect….       done() }

	- Alternative async and whenStable (from core)async tacks all the promises until when stableit('..', async(() => {   fixture.whenStable().then(() => {         fixture.detectChanges();         expect…   })})
	
	- Fake async it('..', fakeAsync(() => {   tick();   fixture.detecChanges();   expect(..)})

# Testing Dependency Injection
## How to configure injectors
* Test bed acts ad dummy module, then we ask reslove tokens by TestBed
  * used if all the tests uses the same tokens
* Inject function
  * Explicit in each the test
  * wrap the test with inject function
  * inject first param - ([list of the tokens - Service] second param is the executable function 
`[list of the tokens - Service] , (injected services) => { … }`
		○ Decorator: inject([X],(x:X)=>{}) --> @Inject((x:X)=> {})
		○ Used custom spies 
	- Expect(injectedService).toBe(moduleService) // true
	- Override the compnents providers, before creating component
		○ TestBed.overrideComponent(Compoennet,MetaData {Set: { providers: [{ provide: , useClass: mock}
	- When overriding component it creates injector and not forwarded the request to the TestBAd injector
		○ In we want to get the same instance to the component injector, we can do that throw the component fixture.fixture = TestBed.createComponent(LoginComponent);componentService = fixture.debugElement.injector.get(AuthService);expect(compoenntService instance MockService).toBeTrue
	- how to mock with injector?

Testing Components 
Input 
	• @Input() prop = x;component.prop = y;fixture.detectChanges...// test the DOM elementexpect(el.nativeElement.disabled)…
Outputs
	• Description: "Doing X Testing emits event"@Output() action = new EventEmitter<Data>();// set datael.nativeElement.value = …// component.action.subscibe(data => save data localy)//triggertriggerEl.triggerEventHandler('click',null)Synchronous expect(data).toBe(…)

Test Directive
	1. TestBed.configuredeclarations:[HoverFocuseDirective]
	2. Create component with template and the directive inside @Component({ template: `<input type="text" hoverfocuse>` })class TestHoverFocusComponent { }
	3. Add the component to declarations
	4. Get the fixture and the componentfixture = TestBed.createComponent(TestHoverFocusComponent)component = fixture.componentInstance;// reference to the input elelementel = fixture.debugElement.query(By.css
	5. Triggerel.triggerEventHandler('.…',null)fixture.detectChanges()// testexpect(nativeEl.style.background)…

Test Form
Skip

HTTP
Configure mock HTTP and send fake

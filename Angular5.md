Angular: 
Angular is a JavaScript frame work which allows you to create reactive single page application.

Advantages 
Two-way data bindings
To write less code.
Type script to enable type safe language.

Decorators: Are function that modify java script class.
Metadata: Metadata tells angular how to process a class.
Ng Module: Is a decorator function that takes a single meta data object whose properties describe the module.
Module: Bundle of functionality of our app and it gives basically angular info.

Declaration:component, directive, pipe
Imports:other modles whose export
Exports: [RouterModule]
Providers: [Serviecs]
Bootstrap:main application Of view
entryComponents: the set of components to compile when this ng Module is defined, they can be dynamically loaded into view.

Entry Components: Two types of entry components
	.the bootstrapped root component
	.A component you specify in route definition.
A component can also be bootstrapped imperatively in the module's ngDoBootstrap() method

From <https://angular.io/guide/entry-components> 


Angular1 vs 2
Nested scope:
Directive vs controller
Controller and services implementation
Module system
Typescript (transpiler)
Mobile

It makes it very easy interact with your Dom

Data binding:
Communication between template and typescript code.
Output Data:
String interpolation
Property binding ( [prop ] = " " )
React Events:
Event binding (event)

Property binding
Event binding

Dependency injection is a way to create objects that depend upon other objects. Dependency system supplies the dependent object when it creates an instance of an object.

DI has some probelm

Internal cache: 
Namespace collision:
Built into the frame work:

DI in angular basically consists of 3 things
Injector-
Provider-
Dependency-
ReflectiveInjector has been deprecated
StaticInjector
Injector.create()

ReflectiveInjector
.resloveAnd Create()
.resloveAndCreateChild()

Angular router:
Provide the navigation and url manipulation capabilities.
It is faster.(we not loading whole page)

Activate route: Is an object that contains information about route parameters, query parameter and URL fragment.

Contain information about a route associated component loaded in an outlet.
An ActivatedRoute can also be used to traverse the route state tree.

Snapshot: The current snapshot of this route.
This.route.snapshot.parmMap.get('id')

const appRoutes:Routes=[{
path:'hero/:id', component:   hero}
]
routerLink:['/contact', id] or "/"
This.route.snapshot.params['id'];

routerLinkActive:
[routerLinkActiveOptions]="{exact:true}"
This will add the class only URL matches the link exactly

 this.route.navigate(['/user'), {relativeTo: this. route}];

RouterOutlet: Where angular router to load.
RouterModule.forRoot
RouterModule.forChild 
[routerLink]="['/user', 'v']
Passing query parameter to route
[queryParams]="{allowedit : 1}"
fragment="loading"
this.route.navigate(['/user', 'id ', 'edit '], {queryParms: {allowedit : 1 } }, fragment="loading", queryParmsHandling: 'preseve'  );
retrieving query parameter and fragment  to route

This.route.snapshot.queryParams
This.route.snapshot.fragment

Route state snapshot

During a navigation, after redirect have been applied, the router creates a router state snapshot 

Passing parameter to route
{path: 'users/:id/:name' , component: Usercomponent}

Fetching route parameters
This.route.snapshot.params['id']
Fecthing route parameter reactively
[routerLink]="['/users', 10, 'aana']"

This.route.params.subscribe(
(parms)=>{
This.user.id  = parms['id'];
});
Rediecting and wildcard router
Top to bottom
{path:'**', component:notfound}

Guards:
Protecting routes with canActive:

CanActivate guard: Checking router access
CanactiveChild:
CanLoad guard: Check before loading feature module assests.
CanDeactivate guard: Ask permission to discard unsaved changes.

Passing static data to a route:
{path:'payee', component: 'payee', data:{name:'cname'}}
This.route.snapshot.data[ ]
This.route.data.subscribe( )

Reslove dynamic data with reslove guard:
Resolve :{resolve: 'payeereslove'}
Understanding location strategies: 
RouteModule.forRoot(appRoutes, {useHash: true})
Configuring query parameter handling
This.router.navigate(['edit'], {relativeTo:this.route, queryParamsHandling: 'preserve'})
Relative path vs absoulate path

Preloading lazy loaded routes:
RouterModule.forRoot( appRoutes, { preloadingStrategy: PreloadAllModules })
Chunk.js will be loaded.

Provider:
 ->Create a provider either on your @NgModule, @component, @directive
-> inject the service in the component constructor where it needed using that configured token.
Provider: [data service, {provide: ROOTdataserice, userExisting: DataService}]

{provide:' some value ' useValue: 'hello}
{provide: 'service', deps:[]}

Providing aliases:
{}
Mutli: True = if true, then injector return  array of instances. This useful to allow multiple providers spread across many files to provide configuration information to a common token.

useClass:  class to instantiate for the token.
userExisting: Existing token Return. Define an alias token for but returns the same instance as the orignaltoken.
Prevent name collisions

useValue: 
useFactory: Factory might its own dependencies. Passing dependencies to factories is as easy as adding a list of token to the factory.
Factories can return instances of classes. Those won't be singletons. 
{
provide: engine,
useFactory: ()=> { 
return ()=> return new Engine();
}
}

It allows us to add provider to a spiecfic component (and its children component)
Constructor (@Host() playerService: PlayerService)
@Host = restricting depeency lookup
Viewproviders:[{provide:'', useClass:''}]

Http client:
Is available as an injectable class. With methods to perform http request.

This.httpclient.get('url', {headers:  })
Set headers:
Header= new httpHeaders().set()
Http Parameters:
Params =new HttpParams().set('auth', 'token')
Progress:
req= new HttpRequest('put', url, res, { reportProgress: true}
Return this.httpClient.request(req);
Interceptor:
We have to do this on every request. Every outgoing request to manipulating
inrercept(req: HttpRequest, next: HttpHandler ) { 
  authreq = req.clone({headers: req.headers.set( ) } )
   return next.handle( authreq )}

By defult req are immutable .
Multiple interceptor:
Return next.handle( req).do( event => { console.log(event)  }


ViewProvides we can tell the di system very specifically which providers are avaliable to which child injectors.

viewProviders are also only available in component. Not in directives. That is simply because directive does not have its own view.

Constructor(): Called before any other lifecycle hook. Use it to inject Dependencies, but avoid any serious work here

ngOnInit() called after the constructor, initializing input properties and first call to ngOnChanges.

Polyfills.bundle.js
Main.bundle.js
Style.bundle.js
Vendor.bundle.js
Inline.bundle.js

Just-in-time(jit): which complies your app in the browser at runtime.

This terms means that the compilation happens in time of the arrival of bundles to the browser.

Ahead of time(aot): which complies your app at bulid time.

 We want the templates to be pre-compiled into java script before bundle are created.

Faster startup sind parsing and compilation does not happen in browse.

template get checked during development.

Smaller file size: As unused feature can stripped out and the compiler it self is not shipped.

ng build  --prod  --aot

Advantages of aot: 
1. The browser can render the ui as soon as your app is loaded. There is no need to wait for code compilation.
2. The ngc compiler is not included in the vendor bundle.js and resulting size of your app might be smaller.

@input :(receive data values) An input property is a settable property with an @input decorator.
Input as used for getting data from the parent component
@output: (expose event producers) An output property is observable property annotated with an @output decorator. The property always return an angular EventEmitter.
Output are used for sending event and data from a component.

You can only bind to another component or directive though its input and output properties.

Tempalate reference variable
Is often a refrence to a Dom element with in template. It can also be a reference to an angular component or directive or webcomponent.
<input #phone>

Async pipe: Render an Observable with the Async Pipe. Angular templates use a special Async pipe to be able to render out Observables.
When a network call arrives to controller you need not do .subscribe () to an Observable, asyn pipe will do for us
Reslove async data directly in the template.



Async pipe:
The async pipe subscribes to an observable or promise and return the latest value it has emitted. When a new value is emitted the adync pipe marks component to be checked for changes.

Pipes: A pipe takes in data as input and transform it to a desired output.

Angular router:

RouterModule.forRoot in the root AppRoitingModule.
import: [RouterModule.forRoot(appRoutes, {enableTracing: true})
enableTracing for debugging purpose only

RouterModule.forChild to register additional routes. 

router-outlet: Wher to load component

Angular cli is tool for managing angular projects.
Buliding code bundles for dev and prod deployment.
ng new hello-cli

Promise vs observable

Promises:
Returns a single vlaue
No Cancellable
Observable: 
Observable will create observar which is used to emit data and event.
Work with mulitable values over time
Cancellable
Supports map,filter,switchmap filter.

Is just a funtion, No state
Code run for each observer.
Create only observable.
Usage: Simple observable with only one observer.
Subject:
Has state. Stores data in memory.
Same code run only once for all observers.
Can create and also observable.
Usage: Store data and modifyfequenty.
Multiple observer listen to data.
Proxy b/w observable and observer.

@viewChild( classname ): To access child component , Directive, or Dom element with in our parent component.

@ViewChild('selector ' ) ph: ElementRef;
this.ph.nativeElement.vlaue;

it is just to access a child component and call methods or access instance variables that are available on the child.

We can then call that method form with in our component class with viewChild.
<ng-conent select='app-footer'><ng-content>
Component: Component are main way we build and specify elements and logic on the page.
A component is a controller class with a template and styles that belong to it.

Shadow Dom gives us dom tree encapsulation and style boundaries.

ViewEncapsulation.none
To use global CSS without any encapsulation
ViewEncapsulation.Emulated 
To use shimmed that emulates the native behavior.
ViewEnacapsulation.Native
To use shadow only works if natively available on the platform 

Improve angular performance:

Aot (a head of time)
Lazy loading by using loadChildren on route.(chunk.js)
Roolup
Reducing http request
Webpack provide efficient bundling
Uglify
Avoid memory leakage
Destroy component 

Notes: Angular unidirectional flow rule prevents updating the parent view"s in same cycle.

In angular a module is a mechanisum to groupof components, directives, pipes and services that are related

What are modules?
BrowserModule
NgModule
FormsModule
HttpModule
RouterModule

Angular routes enable navigation to a correspoding page

[hidden]="false" for toggle

EventEmitter
Use by directives and component to emit custom events.
EventEmitter class that is used when publising values from a component thorough output decorator.
HTTP request are cancellable throgh the unsubscribe() method.

Codecraft
forwardRef: It takes function as parameter that return a class.

Constructor(@inject(forwardRef(()=> se)) nameService)

Life cycle hooks
ngOnChanges: Called after a bound input property.

ngOnChanges(changes:SimpleChange) { changes.name.currentValue;
 }

ngOnInit: Called once the component initialized.

ngDoCheck: Called during every change detection run.

ngAfterContentInit: Called after content (ng-content) has been projects into view.

ngAfterContentChecked: Called every time the content has been checked.

ngAftetViewInit
ngAfterViewChecked
ngDestroy

Directives:
1 component-directive with a template.
Component extends directive.

2 structural directives - change the Dom layout by adding and removing Dom elements. (*ngIf, *ngFor)
*ngIf ="true; else #tempref"

3 attribute directives- change the appearance or behavior of an elements, component or another diretive.(ngStyle, ngClass)
[ngStyle]="{backgroundcolor:getcolor()}"
ElementRef- grant access to the host Dom element.
HostListener- add event by the HL.

The DOM event that the diretive listens to.

host: { '( click  )': ' onClick($event.target )'  }

Selector declartion way
 element-name
 .class
 [attribute]
 [attribute=value]
 :not(sub_selector]
 selector1, selector2

Angular + Switch Map for one by one HTTP calls

Observables in angular:

Event emitter
HTTP
Async pipe
Router
Reactive form

Use ngModel to create two-way data bindings for reading and writing input control vlaues

One way binding  to give u control a default value.
Two way binding to instanlay output do what eve you do with that value.

Template driven form:
Angular will create formgroup and form control objects based applied diretive like ngForm , ngModel, ngModelGroup and template reference variables from a form template.

Angular infers the form from the Dom.
This.userForm.setVlaue({});
This.userForm.form.patchValue({});

Reactive form:
Instead of angular We need to create form group and form controllers mapping between ui and form model.

Form is created programmatically and synchronized with the Dom.

NgForm- will create a top - level form group instance and binds it to form to track update/ validations.

Ng Model - will creates a form control instance and will track input field track value, event and validation rules. It will keep view and model in sync.

NgModelgroup- will create a sub group form contrloller to maintain nested structured model.

Directives :
Directives are insruction in the Dom.
Components
Structural directive ngIf, ngFor
Attribute directives ngStyle


HttpInterceptor:
Intercepts Httprequest and handle them.
Next.handle()

Angular-cli.json
"styles":["../node_module/bootstrap.css"]

Matrial angular
Modules:
Modules are great  way to organize an application and extend it with capabilities from external libraries.

Feature module:
Common module: You have to add common module features module. It gives you to these common directive like ngIf , ngFor.

You must not components pipes or directive in more than one module.

you import same module.

you can not provide same service into module but you must not duplicate your declaration.

Shared Module:
You can share directive two module by using shared modules.

Ex : ngModule ( {
 declaration: [dropdowndirective ],
 exports: [commonModule, dropdowndirective]
 })
Selector vs Routing: 
Selector you have to declare it in the module.
 another way you have move to share module.

In router way you have to make sure that the component you try to load.

Lazy loading:
We want to load dynamically lazy only at the point of time we visit this route.

{ path : 'reccipes ', 
loadChildren: ' ./recipe.module#className '

Modules and service injection:

Core module:
Core module will only be imported by the root module the app module.

Project setup:
Type script: Strong typing
It contains types, classes, interface 
Node Js:
We need to install angular cli
Npm install -g @angular/cli
ng new projectname
ng serve : It will build all our source code or type script which needs to be compiled to JavaScript.

Change detection strategy
changeDetection: ChangeDetectionStrategy.OnPush
Perform change detection on view only if input has changed
ChangeDetectorRef.derectChanges()
.markForCheck()
.detach()
.reatrach()
Cd graph is direct tree.
CD always performs from top to bottom.
Vm

Project floder structure:
 app

Pipe:
@pipe( )
PipeTransform( value ) { }

Entry component:

**Observables** are not executed until a consumer subscribes. The subscribe() executes the defined behavior once, and it can be called again. Each subscription has its own computation.

Observable subscriptions are cancellable. Unsubscribing removes the listener from receiving further values, and notifies the subscriber function to cancel work.

**Promises** execute immediately, and just once. The computation of the result is initiated when the promise is created. 

Promises are not cancellable.

**Observables in Angular**

The EventEmitter class extends Observable.

The HTTP module uses observables to handle AJAX requests and responses.

The Router and Forms modules use observables to listen for and respond to user-input events.

Constructor vs ngOnInit()

Constructor is default method of the class that is executed when class is instantied.


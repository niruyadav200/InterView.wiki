Rxjs: Rxjs is a library for composing asynchronous and event based program by using observable sequences.

Observable significant benefits:-

	1. Event handling,
	2. Asynchronous programing,
	3. Handling multiple values.

Observer provide Three call backs

next() to push the next data element to the observer.
error() to push the error message to the observer.
complete() to send a signal to the observer about end of stream.

Observable: Represent the idea of an invokable collection of feature of values or events.
HttpClient.get call return an observable.
An observable can return muliple values over time.

Observer: Is a collection of call backs that knows how to listen values delivers by obseverable.
Subscription: Represent the executions of an observable, is primary useful for cancelling the executionm
Cold observable: Net flix create a new producer to strem a movie just for u.

Hot observable: The producer is created.

flatMap(): flatMap() unwraps and merges all the values emitted by the outer observable.

switchMap(): Operator handle the values from the outer observable but cancel the inner subscription being processed if the outer observable emits a new value.

Subcribe():-then you can subscribe

Unsubscribe():-to cancel subscription.

Obsersevable:  data stream that pushes data over time

An observable is an object that can send multiable values to a consumer. An observable has subscribe method which accepts a generator and can send it any number of values.

Observer: Consumer of an observable stream.
Subscriber: Connects obsever with observable.
Operator: A function for the en-route data transformation.

Creating Observables:

Observable.create()
Observable.of(1,2,3)
Observable.from()
Observable.fromEvent(myInput, 'keyup')
Observable.interval(1000)


Observable:
Each operator takes an observable as an input performs its action and retuns a new observable as an output.

Map() operator transforms one value to another.
Filter() operator takes a function predicate as an argument which retuns true if the emitted value meet the criteria. Or else other wise.

An observer is an object that implement one or more of these functions next(),   error(), and complete().

Function getObservableBeer() {
 ruturn Rx.Observable.Create(observer=>{
const beers=[
{name: 'sam', country: 'india', price:60}];

beers.forEach(beer=> observer.next(beer));
observer.compete();
});

}
getObservableBeer().subscribe( 
beer=>,

Rxjs subject is an object that Contains the the observable and observers. This means that you can push the data to its observer using next as well subscribe to it.
Observable
Subject:
A subject like an observable , but can multi cast to many observer. Subject are like eventemitter they maintain a registry of many listener.

Behavior Subject:
It store the latest value emitted to it consumers and when ever a new observer subscribes it will immediately recive the current value from the behavior subject.

Replay subject:
A repaly subject is similar to behavior subject.
A Replay subject records muliple vlaues from objservable exuction and replays them to new subscribers.

Async Subject: 
The async subject is a variant where only the last value of the observable execution sent to observer, when the exection completes.
Observer:
1) Listens to observable
2)An Object that contains 3 callbacks
3) Created on subscribe()

Observable vs subject
Observable can produce data over time.

Where each subscription causes an independent execution of each observable.

Subject is data producer and consumer.

Produce same data it will receive the same data.

Share operator
Take until

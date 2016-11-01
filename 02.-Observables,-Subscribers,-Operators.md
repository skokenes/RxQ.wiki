In order to use RxQAP, you need some background on how Observables, Subscribers, and Operators work. The previously linked post [The introduction to Reactive Programming you've been missing](https://gist.github.com/staltz/868e7e9bc2a7b8c1f754) does a great job of explaining this concept. We briefly reiterate a few points from that here.

An **Observable** represents values over time. It can be thought of as a "stream" of values. On the other side we have observers, who consume the values coming from a stream. These are known as **Subscribers**. A Subscriber can subscribe to an Observable, meaning it will now listen to what the Observable is outputting and do something with the results.

Observables are not implemented natively in JS ([yet](https://github.com/tc39/proposal-observable)), so for RxQAP and for the examples here we will use the RxJS implementation of them.

Here is a simple implementation of an Observable that will model values from an array and deliver them to an observer:

```javascript
var myObservable = Rx.Observable.from(["a","b","c"]);
// -> produces an Observable stream that will spit out a, b, c

var myObserver = myObservable.subscribe(function(s) {
    console.log("received value: " + s);
});
// -> will listen on the myObservable stream and execute this function for each value that it receives.
// -> consoles out:
//// > received value: a
//// > received value: b
//// > received value: c
```

Observables have methods on them that allow you to create new Observables based on previously provided Observables. These methods are called **operators**. Operators always produce a new Observable. These operators allow us to compose streams through complex combination logic. Let's take the previous example, and use an operator to produce a new stream of data.

```javascript
var myObservable = Rx.Observable.from(["a","b","c"]);
// -> produces an Observable stream that will spit out a, b, c

var myObservableUpper = myObservable
    .map(function(m) {
        return m.toUpperCase();    
    });
// -> produces an Observable stream that will spit out uppercase values of any value received from myObservable

var myObserver = myObservableUpper.subscribe(function(s) {
    console.log("received value: " + s);
});
// -> will listen on the myObservableUpper stream and execute this function for each value that it receives.
// -> consoles out:
//// > received value: A
//// > received value: B
//// > received value: C
```

Operators are an extremely powerful concept in functional reactive programming as they will enable the modeling of our data flow logic.

For a deeper dive on Observables and RxJS, we highly recommend these [Egghead.io videos](https://egghead.io/technologies/rx).
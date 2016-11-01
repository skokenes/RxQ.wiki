RxQAP implements the Observable pattern with Qix Engine API calls primarily through extending Observables into sub-classes that are Qix-specific. Specifically, the following observable sub-classes are made available:

* AppObservable
* FieldObservable
* GenericBookmarkObservable
* GenericDimensionObservable
* GenericMeasureObservable
* GenericObjectObservable
* GenericVariableObservable
* GlobalObservable
* VariableObservable

Each of these Observables assumes that the data it is transmitting is of type QixClass. Therefore, it can implement operators that use methods from QixClass to produce a new observable of the result of that method.

For example, the `AppObservable` has operators corresponding with the API methods for the Qix App Class. It assumes that it is receiving values of QixClass with type "Doc", so it will execute the method on the instance it receives and return the resulting observable. For example, if you want to get app properties, you could something like:
```javascript
myAppObservable$; // -> assume you have an AppObservable that streams `QixClass`es with type "Doc"

var appProperties$ = myAppObservable$
    .getAppProperties(); // -> returns an Observable that streams the properties of apps coming from myAppObservable$
```

When using the Qix Observable sub-classes, be careful with what operators you are using. It is very easy to convert a QixObservable like `AppObservable` back into an `Observable` using certain operators, primarily ones that do transformations. We do this on purpose since `QixObservables` should really only be implemented for streams that transmit `Qix` data types.

As of v0.2.0, the following operators will convert a QixObservable back into a standard Observable:
* buffer
* bufferCount
* bufferTime
* bufferToggle
* bufferWhen
* concatMap
* concatMapTo
* exhaustMap
* expand
* groupBy
* map
* mapTo
* mergeMap
* mergeMapTo
* mergeScan
* pairwise
* partition
* pluck
* scan
* switchMap
* switchMapTo
* window
* windowCount
* windowTime
* windowToggle
* windowWhen
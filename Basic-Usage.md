So we have these QixObservables, but how do you get them? Basically, certain methods and operators will return QixObservables. It all starts with connecting to a server initially to get a GlobalObservable for interacting with a server.

To get a GlobalObservable, use the `RxQ.connectEngine` method:
```javascript
var config = {
    host: "sense.axisgroup.com",
    isSecure: false
};

var engine$ = RxQ.connectEngine(config);
// -> returns a GlobalObservable, using the config object that was fed in to connect to the appropriate server
```

With this `GlobalObservable`, we can now make API calls against the global class for that server using operators. For example, if we want the product version of the server, we can do:
```javascript
var productVersion$ = engine$
    .productVersion();
    // -> returns an Observable that streams the product version of the server to subscribers
```

Most Qix operators return standard observables. But how do we get AppObservables, GenericObjectObservables, etc. then? Well, certain Qix operators run methods on the server that get instances of a Qix class. When this happens, our operator returns an appropriate observable for that class instead.

A good example is the `Global` class method `openDoc`. `openDoc` returns an instance of the App class, based on which app was opened. When using this call in RxQAP, we will get back an AppObservable for that class:
```javascript
var app$ = engine$
    .openDoc("<doc-id>");
    // -> returns an AppObservable that streams QixClasses with type "Doc"
```

Now that we have an AppObservable, we can call App class methods. We can continue this pattern to get fields, objects, etc:

```javascript
var dim1$ = app$
    .getField("Dim1");
    // -> returns a FieldObservable that streams QixClasses with type "Field"

var object$ = app$
    .getObject("<obj-id>");
    // -> returns a GenericObjectObservable that streams QixClasses with type "GenericObject";

var objProp$ = object$
    .getProperties();
    // -> returns an Observable that streams the properties of objects coming from object$
```

Now you just have to subscribe to these streams to do things with them!
```javascript
objProp$.subscribe(function(prop) {
    // do something with the prop here
});
```

### Word to the wise: watch your temperature! 
When adding subscribers, be careful with how you handle cold vs. hot observables (or even warm ones). For more details on cold vs. hot observables, we recommend [this article](http://blog.thoughtram.io/angular/2016/06/16/cold-vs-hot-observables.html).

In v0.2.0 of RxQAP, all observables are cold except for the GlobalObservable returned by `connectEngine`. In general, it is beneficial to deal with warm/hot observables when dealing with the Qix Engine. This can easily be accomplished with using multicast operators as outlined in the article above:

```javascript
var productVersion$ = engine$
    .productVersion();
    // -> each subscriber to this stream will cause a new product version call to be made

var productVersionHot$ = engine$
    .productVersion()
    .publishLast()
    .refCount();
   // -> when this gets its first subscriber, it will make a product version call. subsequent subscribers will share the response from that initial call
```
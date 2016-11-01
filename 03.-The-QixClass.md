Before we continue with our discussion of observables and how RxQAP uses them, we need to take a step back and talk about an underlying data type that RxQAP uses under the hood. 

In the QIX Engine, [there are various classes that you can call API methods against](http://help.qlik.com/en-US/sense-developer/3.1/Subsystems/EngineAPI/Content/Classes/classes.htm). They are:
* App class - represents an application. referenced internally as type "Doc"

* Field class - represents a field

* GenericBookmark class - represents a bookmark

* GenericDimension class - represents a dimension

* GenericObject class - represents an object

* GenericMeasure class - represents a measure

* GenericVariable class - represents a variable

* Global class - represents the engine/session

* Variable class - represents a variable

Each of these classes has it's own set of API calls you can make against an instance of that class. For example, if I have an App instance, I can make an API call like `clearAll` that will clear all selections in the app. This same method does not exist under other classes, like the variable class where `clearAll` does not apply.

Under the hood, RxQAP implements a JS class called "QixClass" that models the classes from the server. An instance of a `QixClass` will have a type (corresponding with the above list of classes), a session, handle, and methods that can be called on it. These methods correspond with the Engine API calls documented for each class. So for example, I could have an instance of `QixClass` for an app that I have open on a server. I can call a `clearAll` method on that instance to execute the clearAll Engine API call:
```javascript
myApp; // -> assume we've got a QixClass of type "Doc" (App) for an open session with the Engine

myApp.clearAll() // -> executes Engine API call to clearAll on that app
// -> returns an Observable that streams the results of the api call
```

While using RxQAP, you may or may not directly interact with QixClass instances. However, its important to understand what they are as RxQAP has operators designed to work only with observables that deliver this data type.
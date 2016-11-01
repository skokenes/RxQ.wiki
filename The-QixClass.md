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




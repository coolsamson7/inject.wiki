# Inject

`Inject` is a dependency injection container written in Swift hat implements - most of - the basic features as available in the original `Spring` container. In addition to a xml based configuration it adds a public fluent interface that can be used as well.

In addition to the plain container a number of other concepts - either used by the kernel or simply added for convenience - are explained as well. This is
* introspective classes to maintain bean structures and to offer refection features    
* a generic configuration mechanism
* a simple xml parser
* logging
* threading classes

# BeanDescriptor

`BeanDescriptor` maintains bean structures by analyzing classes with respect to properties and their corresponding types as well as the superclass hierarchy. In addition it offers reflection features.

A `BeanDescriptor` is created by calling either the class function

`BeanDescriptor.forClass(clazz : AnyClass) throws -> BeanDescriptor` 

or 

`BeanDescriptor.forClass(className : String) throws -> BeanDescriptor`

once constructed, it offers a number of functions
* `getBeanClass() -> AnyClass` returns the referenced class
* `getProperties() -> [PropertyDescriptor]` returns a list of elements that describe local properties of the class
* `getAllProperties() -> [PropertyDescriptor]` returns a list including properties of superclasses
* `getProperty(name : String) -> PropertyDescriptor` lookup and return a property by name. It will throw an error, if not found. A subscript operator is provided that calls this method!
*  `findProperty(name : String) -> PropertyDescriptor?` will return `nil` if the property is not found

In order to analyze a class, this class is currently forced to use the `Mirror` feature of Swift which requires an instance as a mirror argument. Since creating instances based on an `AnyClass` arguments also does not work ( oh boy... ) there is a special protocol

```swift
public protocol Initializable : class {
    init()
}
```

that the corresponding classes need to implement! `NSObject` already implements this protocol.
 
A `PropertyDescriptor ` offers the following interface
* `getName() -> String` return the name
* `getPropertyType() -> Any.Type` return the property type. If the original type is an `Optional`, the delegate too is stored here.
* `get(object: AnyObject!) -> Any?` returns the property value given an object
* `set(object: AnyObject, value: Any?) throws -> Void` set a property value given an object

The current limitation for the reflection is the it only works for `NSObject`'s!

**Example**: 

```swift
class Foo : NSObject {
        // instance data
        
        var string : String = ""
        var int : Int = 0
        var float : Float = 0.0
        var double : Double = 0.0
        var strings : [String] = []
    }

...
let foo = Foo()
let bean = try BeanDescriptor.forClass(Foo.self)

try! bean["string"].set(foo, value: "hello")
```
# ConfigurationManager

# XMLParser

# Logging

# Threading Classes
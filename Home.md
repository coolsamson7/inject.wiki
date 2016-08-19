# Table of Contents

  * [Inject](#inject)
  * [BeanDescriptor](#beandescriptor)
  * [Configuration](#configuration)
    * [API](#api)
      * [ConfigurationProvider](#configurationprovider)
      * [ConfigurationSource](#configurationsource)
        * [ProcessInfoConfigurationSource](#processinfoconfigurationsource)
        * [PlistConfigurationSource](#plistconfigurationsource)
      * [ConfigurationManager](#configurationmanager)
  * [XMLParser](#xmlparser)
  * [Logging](#logging)
    * [LogLevel](#loglevel)
    * [LogManager](#logmanager)
    * [LogFormatter](#logformatter)
    * [Log](#log)
      * [ConsoleLog](#consolelog)
      * [FileLog](#filelog)
      * [NSLogLog](#nsloglog)
      * [QueuedLog](#queuedlog)
    * [Logger](#logger)
  * [Threading Classes](#threading-classes)
  * [Dependency Injection Container](#dependency-injection-container)
    * [Basic Idea](#basic-idea)
    * [Environment](#environment)
      * [Defining Beans](#defining-beans)
      * [XML Configuration](#xml-configuration)
      * [Configuration](#configuration-1)
      * [Reflection Requirements](#reflection-requirements)
      * [Abstract Beans](#abstract-beans)
      * [Bean Scopes](#bean-scopes)
      * [Bean Post Processors](#bean-post-processors)
      * [Lifecycle](#lifecycle)
      * [Factory Beans](#factory-beans)
      * [Environment Startup](#environment-startup)
      * [Retrieving Beans](#retrieving-beans)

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
* `getSuperBean() -> BeanDescriptor?` the descriptor of the direct superclass, if any
* `getSubBeans() -> [BeanDescriptor]` list of direct inherited classes
* `getProperties() -> [PropertyDescriptor]` returns a list of elements that describe local properties of the class
* `getAllProperties() -> [PropertyDescriptor]` returns a list including properties of superclasses
* `getProperty(name : String) -> PropertyDescriptor` lookup and return a property by name. It will throw an error, if not found. A subscript operator is provided that calls this method!
*  `findProperty(name : String) -> PropertyDescriptor?` will return `nil` if the property is not found

**Warning**: the func `getSubBeans()` returns only instances with respect to already analyzed classes, since Swift does not offer any functions to retrieve subclasses ( Only superclasses work ). This may cause some strange effects!

In order to analyze a class, this class is currently forced to use the `Mirror` feature of Swift which requires an instance as a mirror argument. Since creating instances based on an `AnyClass` arguments also does not work ( oh boy... ) there is a special protocol

```swift
public protocol Initializable : class {
    init()
}
```

that the corresponding classes need to implement! `NSObject` is already extended with this protocol, btw.!
 
The other possibility is to simply call the constructor with a already constructed instance. This all analyze the class and all superclasses.
 
A `PropertyDescriptor ` offers the following interface
* `getName() -> String` return the name
* `getPropertyType() -> Any.Type` return the property type. If the original type is an `Optional`, the delegate is stored here, while an optional flag stores the information.
* `isOptional() -> Bool` return `true`, if the original type was optional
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
# Configuration

The purpose of this configuration mechanism is to provide a uniform api to access configuration values and at the same time allows different implementations to act as providers - process info, plists, etc. - for concrete values. In addition to static values, dynamic configuration values are supported by letting the programmer install callbacks that react on changes of particular values.

Let's look at an example first:

```Swift
let configurationManager = ConfigurationManager()
configurationManager.addSource(PlistConfigurationSource(name: "Info")) // Info.Plist

let url = try configurationManager.getValue(String.self, key: "url")
let port = try configurationManager.getValue(Int.self, key: "port", defaultValue: 8080) // a default value
```
As you can see, the int value is automatically covered to the requested type ( if possible )

Every configuration value is defined by several properties

* `namespace`
an optional "." separated path or ""
* `key`
the configuration name
* `type`
the configuration type
* `value`
the configuration value
* `dynamic`
a boolean property that specifies if the value is considered static or dynamic

The namespace and key properties uniquely identify a configuration item. In addition a property scope - a '.' separated path - may be supplied that is also part of the key.

The idea is that when fetching configuration values given a specific scope, the exact key is looked up. If not available all parent scopes are traversed and the first result will be returned.
The mechanism allows for inheritance of configuration values and simplifies configuration of similar processes - e.g. nodes in a cluster - by defining common values and overriding values that are bound to a specific environment which would be coded as a specific scope.

**Example**:
* `scope: ""` ( default ) 
namespace "a.b" key: "key" value: 0 scope: "foo" namespace "a.b" key: "key" value: 1
* `scope "foo.bar"`
 namespace "a.b" key: "key" value: 2

retrieving the configuration value "a.b:key" ( ':' simply separates the namespace from the key) would result in different values for a supplied scope

* `scope=""`: 0, the default
* `scope="foo"`: 1
* `scope="foo.bar"`: 2
* `scope="foo.bazong"`: 1, the inherited value from scope "foo"

Normally it is treated as an exception if identical configuration value specifications are encountered. As an exception system variables are always allowed to override existing values!

## API

### ConfigurationProvider
```Swift
protocol ConfigurationProvider {
    func getConfigurationItem(namespace : String, key : String) -> ConfigurationItem?

    func hasValue(namespace : String, key : String,  scope : Scope?) -> Bool

    func getValue(type : Any.Type, namespace : String, key : String, defaultValue: Any?, scope : Scope?) throws -> Any
    
    func addListener(namespace : String, key : String,  listener : ConfigurationListener , expectedType : Any.Type, scope : Scope) -> Void
}
```
defines the protocol that is used to retrieve configuration values.

### ConfigurationSource
```Swift
public protocol ConfigurationSource {
    func load(configurationManager : ConfigurationManager) throws -> Void

    func startListening(configurationManager : ConfigurationManager, seconds : Int) -> Void
    
    var url : String { get }

    var mutable : Bool { get }

    var canOverrule: Bool { get }
}
```

defines a source of configuration values.

#### ProcessInfoConfigurationSource

`ProcessInfoConfigurationSource` is a source that collects process info values ( `NSProcessInfo.processInfo()` ) 

#### PlistConfigurationSource

`PlistConfigurationSource ` is a source that reads a plist file. The constructor is

`init(name : String)` where
* `name`: is the file name excluding the ".plist" which will be looked up in the main bundle

### ConfigurationManager

`ConfigurationManager` is the central class that collects different sources and will retrieve values. It implements the interface `ConfigurationProvider` and the administrative protocol

```Swift
public protocol ConfigurationAdministration {
    func addSource(source : ConfigurationSource) throws -> Void
    
    func configurationAdded(item: ConfigurationItem , source : ConfigurationSource) throws -> Void
    
    func configurationChanged(item : ConfigurationItem) throws -> Void
}
```

and also adds generic functions.

# XMLParser

Usually there are two types of xml parsers:
* callback based ( SAX parser )
* dom based

While handling with callbacks is a mess, the dom approach is also not the best solution, since dealing with anonymous elements is still pretty clumsy. The approach here offers a simple mapping from xml to user defined classes, which can be traversed in a second step. 

The class 

`XMLParser`  

offers the function

`register(classes : ClassDefinition...) -> Self`  

for this purpose which takes a number of `ClassDefinition`instances that describe the mapping of an individual class and is constructed by calling the class func

`func mapping(clazz: AnyClass, element : String) -> ClassDefinition`

where `element` is the xml element name.

This class in turn offers the func 

` func property(property : String, xml : String? = nil, conversion : Conversion? = nil) throws -> ClassDefinition`

that is used to define property mappings. The parameters are

* `property`: the property name of the corresponding class
* `xml`: the xml name. If not specified, it will be the property name
* `conversion`: An optional conversion between a string and the expected property type

If not provided a number of internal conversions are applied. This covers
* all numeric types
* boolean type

Declared properties are recognized both as elements or attributes!

Once the parser is configured the following func will trigger the parsing and return the root object

`public func parse(data : NSData) throws -> AnyObject?` 

Lets look at a simple example:

```Swift
class Define : NSObject {
   // MARK: instance data
        
   var namespace : String?
   var key : String?
   var type : String?
   var value : String?  
}

...

let parser = XMLParser()

parser.register(  
            mapping(Define.self, element: "configuration:define")
                .property("namespace")
                .property("key")
                .property("type")
                .property("value")
)

let data = ...
let define = parser.parse(data) as! Define.self
```
A number of protocols are defined that - attached to classes - will control the parse process. These are

```Swift
public protocol Ancestor {
    func addChild(child : AnyObject) -> Void
}
```
If this protocol is implemented, any child nodes are attached to the direct parent

```Swift
public protocol OriginAware {
    var origin : Origin? { get set }
}
```
If this protocol is implemented, the line and column information - in form of a `Origin` struct - is passed to the class.

```Swift
public protocol AttributeContainer {
    subscript(name: String) -> AnyObject { get set }
}
```
If this protocol is implemented, all attributes which are not mapped to properties will be passed to the setter! 

**Example**: 
```Swift
class Configuration : NSObject, Ancestor, NamespaceAware, OriginAware {
        // MARK: instance data
        
        var _namespace : String?
        var _origin : Origin?
        var configurationNamespace : String?
        
        var definitions = [Define]()
        
        // Ancestor
        
        func addChild(child : AnyObject) -> Void {
            if let define = child as? Define {
                definitions.append(define)
            }
        }
        
        // OriginAware
        
        var origin : Origin? {
            get {
                return _origin
            }
            set {
                _origin = newValue
            }
        }
        
        // NamespaceAware
        
        var namespace : String? {
            get {
                return _namespace
            }
            set {
                _namespace = newValue
            }
        }
    }
```

# Logging

Before describing the api we need to elaborate on the different concepts
* a _log_ is an endpoint where log messages are sent to ( console, file, etc. )
* every _log_ can reference a _log formatter_ that is used to generate a string representation of a log entry 
* a _logger_ is a named object that is used to emit log messages and references a list of log's. Every logger is also specified by a _log level_ which filters log entries by comparing the levels.
* a _log manager_ collects different loggers and is used to retrieve an appropriate logger given a specific name

Logger form a hierarchy whenever two names have a common prefix (usually separated by a '.') . In those cases all associated logs are inherited ( unless specified otherwise ).

When retrieving a logger by name the manager will return the logger with the longest matching prefix.

**Example**: 

Declared loggers are 
* "" ( the root logger )
* "com"
* "com.foo"

When asking for logger named "com.bar" it will return "com"
Asking for "foo.bar" will return the root logger.

## LogLevel

A log level - `LogManager.Level` - is an enum with the following - sorted - values

* `ALL`
* `DEBUG`
* `INFO`
* `WARN`
* `ERROR`
* `FATAL`
* `OFF`

## LogManager

The central class is `LogManager` wich stores all loggers. A static variable stores a singleton object. Whenever a new instance is created, it will overwrite the singleton. Internally a default manager is created on startup with a root logger without a log.

Retrieving the singleton is done by calling

```swift
LogManager.getSingleton()
```

Registering logs is done with the - fluent - function

`registerLogger(path : String, level : Level, logs: [Log] = [], inherit : Bool = true) -> Self`

The parameters are
* `path`: the path, a "." separated string
* `level`: the level
* `logs`: a list of associated `Log`'s
* `inherit`: if `true`, the logger will inherit all logs of its parent

if not explicitly registered, every log manager will define a root logger ( path="" ) with level `.OFF` and no associated logs.

Loggers from a hierarchy by analyzing the constituents of the path. A logger "com.foo.bar" is a child of "com.foo". All loggers are children of the root logger ( path = "" ) 

## LogFormatter

The class `LogFormatter` is used to compose an object that specifies the layout of a log entry. 
The class offers a number of functions that reference individual aspects of a log entry:
* `func level()`: the level of the logger that emitted the log request
* `func logger()`: the name of the logger
* `func thread()`: the name of the current thread
* `func file()`: the file name of the log request
* `func function()`: the current function of the log request
* `func line()`: the line number
* `func column()`: the column number
* `func timestamp(pattern : String = "dd/M/yyyy, H:mm:s")`: the timestamp of the log request
* `func message()`: the log message

Loggers are composed by simply using the `+` operator with a second formatter or a plain string.

**Example**: 

The default log formatter is created like this:

`LogFormatter.timestamp() + " [" + LogFormatter.logger() + "] " + LogFormatter.level() + " - " + LogFormatter.message()`

For color lovers: A static func

`func colorize<T>(object: T, level: LogManager.Level) -> String` 

is implemented that may be used to take advantage of Xcode terminal coloring! ( Though it is not part of the standard logger implementations )

## Log

All logs derive from the base class `Logger.Log`  which offers the constructor

`init(name : String, formatter : LogFormatter? = nil)`

the method 

`func log(entry : LogManager.LogEntry) -> Void`

must be implemented by subclasses. In order to get a string representation, the function

`func format(entry : LogManager.LogEntry) -> String`

can be called that applies the defined format to the payload data.

Implemented subclasses are:

### ConsoleLog

 A log that simply calls `print`. The constructor is

`init(name : String, formatter: LogFormatter, synchronize : Bool = true)` with parameters
* `name`: the name
* `formatter`: the associated formatter
* `synchronize`: if `true`, the log entry is synchronized with a `Mutex`

### FileLog

A log that write to a file. The constructor is:

`init(name : String, fileName : String, formatter: LogFormatter, synchronize : Bool = true) throws` with parameters
* `name`: the name
* `fileName`: the file name
* `formatter`: the associated formatter
* `synchronize`: if `true`, the log entry is synchronized with a `Mutex`

### NSLogLog

A log that uses `NSLog(...)`. The constructor is:

`init(name : String, formatter: LogFormatter, synchronize : Bool = true)` with parameters
* `name`: the name
* `formatter`: the associated formatter
* `synchronize`: if `true`, the log entry is synchronized with a `Mutex`

### QueuedLog

This log is a _delegating_ log the delegates all requests to another log. The constructor is

`init(name : String, delegate : LogManager.Log, queue : dispatch_queue_t? = nil)` with parameters
* `name`: the name
* `delegate`: the delegate log
* `queue`: a `dispatch_queue_t ` that is used to asynchronously trigger the delegate logging. If not supplied an internal serial dispatch queue is created.

**Example**:

```swift
let logManager = ...
logManager .registerLogger("", level : .OFF, logs: [QueuedLog(name: "async-console", delegate: ConsoleLog(name: "console", synchronize: false))])
```
## Logger

Loggers are retrieved from a manager with the static functions

`func getLogger(forName name : String) -> Logger` or
`func getLogger(forClass clazz : AnyClass) -> Logger`

The second function will do the lookup with the fully qualified name of the class ( which is the bundle name + "." + class name ) 

Log requests are executed by one the following functions:

* `func info<T>(@autoclosure message: () -> T, file: String = #file, function: String = #function, line: Int = #line, column: Int = #column) -> Void `
* `func warn<T>(@autoclosure message: () -> T, file: String = #file, function: String = #function, line: Int = #line, column: Int = #column) -> Void `
* `func debug<T>(@autoclosure message: () -> T, file: String = #file, function: String = #function, line: Int = #line, column: Int = #column) -> Void `
* `func error<T>(@autoclosure message: () -> T, file: String = #file, function: String = #function, line: Int = #line, column: Int = #column) -> Void `
* `func fatal<T>(@autoclosure message: () -> T, file: String = #file, function: String = #function, line: Int = #line, column: Int = #column) -> Void `

The requests will fetch the best matching logger and execute the log request if the level of the logger equal or smaller than the requested level.

Since the `message` is declared as an auto closure, the following expression is valid:

`logger.warn("ouch!")`

# Threading Classes

A number of simple threading classes are implemented. Please take a look at the corresponding API
* [Semaphore](http://cocoadocs.org/docsets/inject/0.9.4/Classes/Semaphore.html) 
* [Condition](http://cocoadocs.org/docsets/inject/0.9.4/Classes/Condition.html)
* [Future](http://cocoadocs.org/docsets/inject/0.9.4/Classes/Future.html)
* [ThreadLocal](http://cocoadocs.org/docsets/inject/0.9.4/Classes/ThreadLocal.html)
* [Promise](http://cocoadocs.org/docsets/inject/0.9.4/Classes/Promise.html)

# Dependency Injection Container

## Basic Idea

The basic idea is to have a central instance that acts as a registry for different objects by storing recipes, that describe how to build them. Every recipe on the other hand may define dependencies on other objects ( by id or by type ) that will be resolved by the container. In order to do that the container will sort the dependency graph topologically, and start building objects starting with objects without dependencies. Resolving dependencies by type will regard the class hierarchy and will as well assure that only one candidate is available.

As soon, as the container is up and running, a simple api is provided that is used to retrieve the stored objects.

Different factors determine the lifecycle of objects
* object scopes determine how often objects and when are created: a singleton scope will create one instance of any type ( and do that when the container starts ). A prototype scope will create new objects on every request. Other custom scopes may be added that are based on a session concept, etc.
* lazy objects are created only on demand. ( this is a different concept than the scope! ) 

Let's look at the api

## Environment

`Environment` is the central container. It is created with the constructor

` init(name: String, parent : Environment? = nil) throws`

* `name`: a suitable name
* `parent`: an optional parent environment.

Whenever a parent is specified all of its definitions and other internals - configuration manager, etc. - are inherited

### Defining Beans

The basic - fluent - function to define a bean is

`func define(declaration : Environment.BeanDeclaration) throws -> Environment`

This inner class is created by different `bean(...)` functions and in turn offers an api, that can be used to add additional configuration options such as property declarations. 

**Example**:

```Swift
let environment = try Environment(name: "environment")
try parent
   .define(environment.bean(Foo.self, id: "foo")
      .property("id", value: "foo")
      .property("number", value: 1))

   .define(environment.bean(Bar.self)
      .property("id", value: "bar")
      .property("age", value: 4711))
```

Let's look at the possible parameters of every bean

| Name  | Description |
| ------------- | ------------- |
| class  | the class of the bean.  |
| id | an optional id that may be used to reference specific instances  |
| lazy| boolean value. if `true`, the instance will be created on demand |
| abstract | the bean declaration is only a template and will not be instantiated |
| scope | the scope will determine the lifecycle of beans. Builtin scopes are "singleton" and "prototype". Others may be added |
| factory | the factory will create instances. Depending on the configuration, different flavors exist. ( e.g. call init, call closure, return value, etc. ) |

The following functions are provided

* `func bean(instance : AnyObject, id : String? = nil) -> Environment.BeanDeclaration`
Specify a singleton - non lazy - bean by passing a constructed object and an optional id
* `func bean(className : String, id : String? = nil, lazy : Bool = false, abstract : Bool = false) throws -> Environment.BeanDeclaration`
Specify a bean given the - fully qualified - class name, an optional id, and parameters for the lazy and abstract attributes
* `func bean<T>(clazz : T.Type, id : String? = nil, lazy : Bool = false, abstract : Bool = false, factory : (() throws -> T)? = nil)`
Specify a bean with the appropriate type by passing a factory closure function.

The `Environment.BeanDeclaration` offers a number of additional fluent functions

* `func id(id : String) -> Self`
set the id
* `func lazy(lazy : Bool = true) -> Self`
set the lazy attribute
* `func abstract(abstract : Bool = true) -> Self`
set the abstract attribute
* `func parent(parent : String) -> Self`
set the id of an abstract bean definition that acts as a template
* `func scope(scope : BeanScope) -> Self`
set the bean scope. In order to retrieve it the environment defines the function `scope(scopeName : String)`
* `func requires(id id: String) -> Self`
specifies that this bean needs to be constructed after specified bean given the id
* `func requires(class clazz: AnyClass) -> Self`
specifies that this bean needs to be constructed after a bean of the specified type
* `func target(clazz : AnyClass) throws -> Self`
this will determine the target class for `FactoryBean`'s.
* `func property(name: String, value : Any? = nil, ref : String? = nil, resolve : String? = nil, bean : BeanDeclaration? = nil, inject : InjectBean? = nil)`
this function will define a property injection. Given a property name, different parameters determine the injection type. Only one of the following optional parameters may be specified:
   * `value` a value
   * `ref` the id of a referenced bean 
   * `resolve` a string that contains configuration placeholder that will be resolved with the internal configuration manager and possibly converted to the expected type
   * `bean` a recursive bean definition
   * `inject` an `InjectBean` instance - that optionally contains an id -. The result is that a the container will find a matching candidate ( and will throw an error if multiple candidates exist ) and inject it 

Another possibility to store injection information is to attach it the the bean itself by manipulating the corresponding bean descriptor. For this purpose a protocol

```Swift
/// this protocol defines a callback function that will be invoked by the bean descriptor whnever it analyzes an object of this type.
public protocol BeanDescriptorInitializer {
    /// implement any code to add information to the bean descriptor
    func initializeBeanDescriptor(beanDescriptor : BeanDescriptor) -> Void
}
```

has been defined that gives the programmer the chance to modify bean descriptor information

**Example**:

```Swift
class Bar : NSObject, BeanDescriptorInitializer {
   // MARK: instance data

   var foo : Foo?

   ...

   // MARK: implement BeanDescriptorInitializer

     func initializeBeanDescriptor(beanDescriptor :  BeanDescriptor) {
        beanDescriptor["foo"].inject(InjectBean()) // or InjectBean(id: "bar")
    }
} 
```

`inject` will tell the environment to respect this injection as well!

### XML Configuration

The environment function

`loadXML(data : NSData) throws -> Self`

loads a xml file according to the basic spring syntax. Not supported are
* constructor injections
* method injections
* all property injections other than literal values ( e.g. dictionary... )

### Configuration

Every environment stores a configuration manager that keeps track of different configuration sources and will return configuration values ( via api or within xml ). 

The environment function 

`addConfigurationSource(source : ConfigurationSource)` 

may be used to add different sources. On the other hand the public function

` getValue<T>(type : T.Type, namespace : String = "", key : String, defaultValue: T? = nil, scope : Scope? = nil) throws -> T`

is used to retrieve values. 

### Reflection Requirements

Depending on the exact configuration, reflection may be used or not. 
Any property definition will make use of a reflection feature in order to set the property value. In the current Swift version ( 2.x ) this requires the objects to derive from `NSObject`!

In all other cases at least the bean structure needed to be determined - see the chapter on `BeanDescriptor`'s -. The requirement here is that a prototype objects needs to be constructed in order to analyze ist structure. The default is to look for a `Initializable` protocol that simply defines a `init()`constructor.
( Or by calling the `BeanDescriptor` constructor in advance given an instance )

### Abstract Beans

An abstract bean defines a construction template which may be completed or altered by child beans.

**Example**:

```Swift
let environment = Environment()

environment
   .define(environment.bean(Bar.self, id: "bar-template", abstract: true)
      .property("flavor", value: "vanilla")

   .define(environment.bean(Bar.self, id: "bar-1", parent: "bar-template")
      .property("id", value: "1")

   .define(environment.bean(Bar.self, id: "bar-1", parent: "bar-template")
      .property("id", value: "2")
)

let bar = environmet.getBean(Bar.self, byId: "bar-1")
```

The property "flavor" is inherited in the example, while "id" is separately set.

### Bean Scopes

A bean scope defines the lifecycle of beans and ist define be the following protocol.

```Swift
public protocol BeanScope {
    /// the name of the scope
    var name : String {
        get
    }

    /// prepare a bean declaration of an environment after validation
    /// specific implementing classes may use this callback to create instacnes on demand
    /// - Parameter bean: the `BeanDeclaration`
    /// - Parameter factory: the factory that cerates an instance
    func prepare(bean : Environment.BeanDeclaration, factory : BeanFactory) throws

    /// return a new or possibly cached instance given the bean declaration
    /// - Parameter bean: the `BeanDeclaration`
    /// - Parameter factory: the factory that cerates an instance
    func get(bean : Environment.BeanDeclaration, factory : BeanFactory) throws -> AnyObject

    /// execute any cleanup code after a scope has ended. ( e.g. after session removal )
    func finish()
}
```

Builtin scopes are
* "singleton"
whenever a bean is created that instance is cached as a singleton
* "prototype"
whenever a bean is requested a new instance will be created.

If new scopes need to be implemented the environment function

`registerScope(scope : beanScope) -> Self`

needs to be called.

### Bean Post Processors

All beans of type 

```Swift
protocol BeanPostProcessor {
    // post process the given object
    // - Parameter bean: the bean
    // - Returns: the possibly modified object
    // - Throws any error
    func process(bean : AnyObject) throws -> AnyObject
}
```
will be called by the container giving it the possibility to modify or completely replace an instance ( e.g. proxy ). Different post processors are possible. The order is defined by the definition order!

### Lifecycle Callbacks

All classes that implement the following protocol

```Swift
public protocol Bean {
    /// called after the instance is constructed including all injections
    func postConstruct() throws -> Void ;
}
```
will get called after all injections and prost processors have been executed.

All classes that implement the following protocol

```Swift
protocol EnvironmentAware {
    /// the setter will be called by the environment

    var environment: Environment? { get set }
}
```

will be notified by the container about the current environment. 

### Factory Beans

The following protocol

```Swift
public protocol FactoryBean {
    /// create the corresponding bean
    /// - Returns: the bean instance
    /// - Throws: any possible error
    func create() throws -> AnyObject
}
```

may be implemented and is used to create instances of the target type ( which needs to be part of the definition ).

**Example**:

```Swift
class BarFactoryBean: NSObject, FactoryBean {
   // MARK: instance data

   var flavor : String = ""
 
   // MARK: implement FactoryBean

    func create() throws -> AnyObject {
        let result = Bar()

        result.flavor = flavor

        return result
    }
}

...


let environment = Environment()

environment.define(environment.bean(BarFactoryBean.self)
   .property("flavor", value: "vanilla")
   .target(Bar.self)
)

let bar = environment.getBean(Bar.self) // this is created by the factory
```

### Environment Startup

An environment will startup, if any one of the functions that retrieve beans is called or if the function

`startup()`

is called manually.

The following steps occur:
* all definitions are analyzed with respect to their dependencies. A dependency is established be one of the following constructs
   * injection as expressed in the bean descriptor 
   * explicit dependency expressed by `requires(...)` or `dependsOn()`, `ref()` or `bean()`
* the resulting graph is sorted topologically and traversed starting with beans without dependencies. Every bean that with singleton scope which are not lazy are resolved - e.g. constructed - directly.
* the construction process involves
   * the creation of the instance 
   * execution of all property injections
   * execution of all prost processors. The environment self is a prost processor which includes the steps
      * execution of injections
      * callback execution for the protocols `Bean` and `EnvironmentAware`

### Retrieving Beans

The public api is pretty simple:

* `func getBean<T>(type : T.Type, byId id : String? = nil) throws -> T`
return a suitable object instance given a type and an optional id.
* `func getBeansByType(type : Any.Type) throws -> [AnyObject]`
return a list of beans that are assignable to the class.
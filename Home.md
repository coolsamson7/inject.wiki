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
* `path`: the path
* `level`: the level
* `logs`: a list of associated `Log`'s
* `inherit`: if `true`, the logger will inherit all logs of its parent ( with the longest prefix )

if not explicitly registered, every log manager will define a root logger ( path="" ) with level `.OFF` and no associated logs.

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

A static func

`func colorize<T>(object: T, level: LogManager.Level) -> String` 

is implemented that may be used to take advantage of Xcode terminal coloring.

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

This log is a delegating log the delegates all requests to another log. The constructor is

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

The second function will do the lookup with the fully qualified name of the class ( <bundle>.<class> ) 

Log requests are executed by one the following functions:

* `func info<T>(@autoclosure message: () -> T, file: String = #file, function: String = #function, line: Int = #line, column: Int = #column) -> Void `
* `func warn<T>(@autoclosure message: () -> T, file: String = #file, function: String = #function, line: Int = #line, column: Int = #column) -> Void `
* `func debug<T>(@autoclosure message: () -> T, file: String = #file, function: String = #function, line: Int = #line, column: Int = #column) -> Void `
* `func error<T>(@autoclosure message: () -> T, file: String = #file, function: String = #function, line: Int = #line, column: Int = #column) -> Void `
* `func fatal<T>(@autoclosure message: () -> T, file: String = #file, function: String = #function, line: Int = #line, column: Int = #column) -> Void `

The requests will fetch the best matching logger and execute the log request if the level of the logger equal or smaller than the requested level.

# Threading Classes

TODO 
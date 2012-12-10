# General Primitive Construction

**UTTERLY INCOMPLETE; COMING SOON**

Here's an adapted example from `ExportWorld`
```
val hook = {
  (stream: Streamer) =>
    val writer = new PrintWriter(stream)
    try extContext.workspace.exportWorld(writer)
    finally writer.close()
}

...

protected class WorldExporter(hook: (Streamer) => Unit) extends Requester {

  self: WebIntegration =>

  override protected def generateAddedExportData = {
    val outputStream = new ByteArrayOutputStream()
    try {
      EventEvaluator(outputStream, hook)
      Option(outputStream.toString("UTF-8"))
    }
    catch {
      case ex: Exception =>
        ...
        None
    }
    finally outputStream.close()
  }

}
```



```
object ImportWorldFine extends WebCommand with CommonWebPrimitive with RequesterGenerator {

  override protected type RequesterCons = (InputStream => Unit)
  override protected def generateRequester = (hook: InputStream => Unit) => new WorldImporter(hook) with Integration

  override def perform(args: Array[Argument])(implicit context: Context, ignore: DummyImplicit) {
    ensuringExtensionContext { (extContext: ExtensionContext) =>
      val workspace = extContext.workspace()
      val hook = (stream: InputStream) => workspace.importWorld(new InputStreamReader(stream))
      val (dest, requestMethod, paramMap) = processArguments(args)
      generateRequester(hook)(dest, requestMethod, paramMap)
    }
  }

  protected class WorldImporter(hook: InputStream => Unit) extends Requester {
    self: WebIntegration =>
    override def apply(dest: String, httpMethod: http.RequestMethod, params: Map[String, String]) : (InputStream, String) = {
      val (responseStream, statusCode) = super.apply(dest, httpMethod, params)
      EventEvaluator(responseStream, hook)
      (responseStream, statusCode)
    }
  }

}
```

# Utility Constructs

Within the extension, several constructs exist for the sake of making it easier to create primitives and perform common operations with them.  This section will walk you through those constructs.

## `/src/prim`

### Requester

A trait that primarily exists to seamlessly solve the "exporting problem" of needing to hook into NetLogo, extract some information from a workspace, and then send it off through the HTTP library.  Does this through the enforcement of the `protected def generateAddedExportData: Option[String]` method.  Also has a basic implementation for compiling HTTP parameters together, adding the `data` and cookies (if any) to the request, and tapping into the HTTP library to make the request.  If present, will read a cookie value from the `netlogo.web.cookie` Java system property and a request URL from the `netlogo.export_destination` system property.  System properties, however, have lower priority than passed-in arguments, so, if you both pass the `Request.apply` method a destination URL and set the `netlogo.export_destination` system property, so the passed-in method argument will be used.

### RequesterGenerator

Enforces the existence of a `protected def generateRequester: (RequesterCons) => Requester with Integration` method, which is used to create a `Requester` that will take in a hook, read NetLogo data through the hook, and export the data through the `Requester`'s access to the HTTP library.

### WebIntegration

Provides an interface for defining extra properties that one might need to integration with some form of web interface.  There are two existing implementations of `WebIntegration`:
* `SimpleWebIntegration`
  * Very simple, basic implementation.  Pretty much nothing there.
* `WISEIntegration`
  * For uploading data to [WISE](http://wise.berkeley.edu/webapp/index.html).

### WebPrimitive

This trait provides many conveniences for making it easier to write NetLogo web primitives.  If you add any primitives to this extension, they should probably extend `WebPrimitive` in some way.  `CommonWebPrimitive` exists to simplify the parsing of most primitives—the ones of the syntactical format `<prim name> <URL> <method> <param list>`.  `SimpleWebPrimitive` exists to streamline the parsing of the "simple" primitives (i.e. `ImportWorld`).  What that all ultimately boils down to is that you can take the `args: Array[Argument]` that is passed into `perform`/`report` and run it through the inherited `processArguments` method to get back a correctly-typed, pattern-matchable `List` of the arguments.

Furthermore, `WebCommand` streamlines the implementation of NetLogo `Command`s in the extension, and `WebReporter` does likewise for NetLogo `Reporter`s.  More specifically `WebCommand` and `WebReporter` allow smooth use of `EnsuranceAgent` within the bodies of their respective `perform`/`report` methods by providing a version of `perform`/`report` that takes the `Context` implicitly.

## `/src/prim/http`

### EnsuranceAgent

A cornily-named object that provides some utility methods for simplifying common verifications:
* `ensuringExtensionContext`
  * Throws an exception if the current `Context` isn't an `ExtensionContext`.  Should virtually never happen.
* `ensuringGUIWorkspace`
  * Throws an exception if the workspace it is given isn't a `GUIWorkspace`.

**Example**:

```
object ImportDrawing extends WebCommand with SimpleWebPrimitive {
  override def perform(args: Array[Argument])(implicit context: Context, ignore: DummyImplicit) {
    ensuringExtensionContext { (extContext: ExtensionContext) =>
      ensuringGUIWorkspace(extContext.workspace) { (guiWS: GUIWorkspace) =>
        val (dest) = processArguments(args)
        val is = new URL(dest).openStream()
        guiWS.importDrawing(is)
      }
    }
  }
}
```

Examples like this are quite common throughout the code for the primitives.  In this example, when going to do `perform`, the implicit `context` is checked to ensure that it is an `ExtensionContext`, and, if it is, the code continues, assuming that an `ExtensionContext` known as `extContext` is in scope.  Similarly, it then checks to ensure that `extContext.workspace` is a `GUIWorkspace`, and, if it is, continues execution of the method body, assuming that there is a `GUIWorkspace`, `guiWS`, in scope.  If everything checked out, the drawing is then imported into `guiWS`.

### EventEvaluator

Manages the execution of jobs onto the event thread.  Generally speaking `EventEvaluator.apply` should get it done right for you, but, if it doesn't, `EventEvaluator.withinWorkspace` likely will.

### ImageToBase64

A typeclass that provides conversions to `ImageToBase64`, which is an interface with a single method: `def asBase64 : String`.  Currently only provides an instance of `ImageToBase64` for `BufferedImage`, but other instances could easily be added.

### StreamHandler

Kind of a silly trait.  As of right now, simply allows you to refer to `java.io.OutputStream`s as `Streamer`s.  If I'm in a bad mood one day, I might just delete it....

## `/src/prim/util`

### RequestMethod

Models HTTP request methods as Scala objects.  `RequestMethod` has an `apply` method that takes a string and returns an `Option` of the corresponding `RequestMethod` subclass object for that name, if any (i.e. `RequestMethod("post")` returns `Some(Post)`).

### RequestMethodConverter

Provides the ability to adapt `RequestMethod`s to the expected entity formats of different HTTP libraries.  Currently, the only HTTP library supported is the Apache Commons HTTP library, which is done through the `ToApacheConverter` object.  `EntityParams` and `URLParams` are also provided as common implementations of how to encode the transfer of parameters with the Apache Commons HTTP library.

### RequestSender

Provides an interface for sending HTTP requests.  **Virtually all HTTP requests sent in this extension should go through this object.**  Current implementation leaves it tightly coupled to the Apache Commons HTTP library.
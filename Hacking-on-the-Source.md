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
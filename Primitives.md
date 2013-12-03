## General Primitives

### <u>make-request</u> _url method params_

**Reporter** of `[response, http_status_code]`

Makes a general HTTP request of method `method` to URL `url` with the parameters given by `params`.  With `make-request` and the below primitives, `url` should be the string representing of a valid URL.  `method` should be a string representing an [HTTP request method](http://en.wikipedia.org/wiki/HTTP_method#Request_methods).  If the given `method` is capable of sending in the `multipart` MIME type, the request will be streamed as bytes in `multipart`.  __Be wary of sending large requests in HTTP methods that do not support the `multipart` MIME type.__  `params` should be a NetLogo list, with each item inside the list being yet another list—this one with exactly two items within it: a string containing a desired HTTP parameter key name, and a string containing the corresponding parameter's desired value.

**<u>Most other primitives in this extension essentially function as variations of this primitive.</u>**  The exporting primitives generally vary this up by correlating some extra data to the key name `data`.  Fine importing primitives generally vary this in that they use the body of the response to the HTTP request as input for some operation in NetLogo.  For example, `web:import-world-fine` would read the HTTP response as if it were an `export-world` file and try to update the world state accordingly.  Simple importing primitives (like `web:import-world`) take no HTTP parameters and perform an HTTP GET by default.

**Example**:
```
web:make-request "http://www.google.com" "POST" [["username" "jason"] ["password" "thewebextensionisawesome"] ["query" "turtles"] ["favorite_color" "green"]]
```

This will send an HTTP POST to `http://www.google.com`, with parameters `username=jason`, `password=thewebextensionisawesome`, `query=turtles`, and `favorite_color=green`.  Of course, that isn't at all to say that this request would necessarily accomplish much of anything....

### <u>download-file</u> _url filepath_

**Command**

A simple file-downloading primitive; sends an HTTP GET to `url` and streams the response into the file at the location given by `filepath`.  If `filepath` is a directory and the tail of `url` is a valid filename, the file will be written out to the file at the location given by `#{filepath}/#{url.tail}`.  If ever the primitive attempts to write a file out to a filepath that already exists, it will throw an exception.

### <u>download-file-fine</u> _url method params filepath_

**Command**

Sends an HTTP request to `url` and streams the response into the file at the location given by `filepath`.  If `filepath` is a directory and the tail of `url` is a valid filename, the file will be written out to the file at the location given by `#{filepath}/#{url.tail}`.  If ever the primitive attempts to write a file out to a filepath that already exists, it will throw an exception.

### <u>upload-file</u> _url method params filepath_

**Reporter** of `[response, http_status_code]`

Sends an HTTP request to `url` containing as `data` the contents of file given by the `filepath`.

## Exporting Primitives

### <u>export-interface</u> _url method params_

**Reporter** of `[response, http_status_code]`

Sends an HTTP request, attaching the Base64-encoded PNG representation of the NetLogo interface as `data`.

### <u>export-model</u> _url method params_

**Reporter** of `[response, http_status_code]`

Sends an HTTP request, attaching the `.nlogo`-format textual representation of the current model as `data`.

### <u>export-run</u> _url method params_

**Reporter** of `[response, http_status_code]`

Sends an HTTP request, attaching the Base64-encoded `.nlrun`-format binary-serialized representation of the currently-selected model run as `data`.

### <u>export-view</u> _url method params_

**Reporter** of `[response, http_status_code]`

Sends an HTTP request, attaching the Base64-encoded PNG representation of the NetLogo view as `data`.

### <u>export-world</u> _url method params_

**Reporter** of `[response, http_status_code]`

Sends an HTTP request, attaching the GZipped `export-world` file text as `data`.

## Importing Primitives

### <u>import-drawing</u> _url_

**Command**

A simple importing primitive; sends an HTTP GET to `url` and interprets the response as an image to be used as the background for the NetLogo view.

### <u>import-drawing-fine</u> _url method params_

**Command**

Sends an HTTP request, interpreting the response as an image to be used as the background for the NetLogo view.

### <u>import-model</u> _url_

**Command**

A simple importing primitive; sends an HTTP GET to `url` and interprets the response as an `.nlogo` file to open as the new current model.

### <u>import-run</u> _url_

**Command**

A simple importing primitive; sends an HTTP GET to `url` and interprets the response as saved model run text for a run of the currently-loaded model.  The imported run is accessible in the "Model Runs" tab.

### <u>import-run-fine</u> _url method params_

**Command**

Sends an HTTP request, interpreting the response as a saved model run text for a run of the currently-loaded model.  The imported run is accessible in the "Model Runs" tab.

### <u>import-world</u> _url_

**Command**

A simple importing primitive; sends an HTTP GET to `url` and interprets the response as `export-world` text for altering the state of the current model.

### <u>import-world-fine</u> _url method params_

**Command**

Sends an HTTP request, interpreting the response as `export-world` text for altering the state of the current model.
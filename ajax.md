`ajax` is an API that I wrote for dealing with PHP server requests in Javascript.

Method `ajax.request(x,y)`
--
Takes:

`x` -> Dictionary of items to submit to server. `{"hello":"world"}` is equiv. to `<input type="text" name="hello" value="world">`. Required.

`y` -> String. Two values, `get` and `post`. Sets the form method type when submitting to server. Required.

Submits the data in `x` to the server using the method defined by `y`.

Method `ajax.doneLoading()`
--
Takes:

_void_

Called by the server once it has finished processing the data. Updates the `ajax.result` global and evals the `ajax.doAfter` global.

Global `ajax.doAfter`
--
Contains: The Javascript function to run once the server runs an AJAX query. Known as a _promise_.

Global `ajax.result`
--
Contains: The result of an AJAX query as returned by the server.
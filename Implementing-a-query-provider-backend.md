Specify the query provider implementation with `.engine()`.

The engine should support the following methods:

 * `do_query(query_url, filters, group)`: execute a query on the provider, and return a promise of JSON data
   * `query_url`: function that takes a path/query string and constructs a URL to fetch the data. Nothing fancy, it just joins the given string to the server URL passed to the xfilter constructor using `'/'`
   * `filters`: an object containing the active filters. The keys are the dimension names which have filters active, and the values are filters. In turn, a filter is an object `{type, target}`. Current filter `type`s are `'set'` and `'interval'`; `target` contains the key(s) or range provided to one of the `dimension.filter*` functions.
   * `group` is an object containing the state of the group for which data is being fetched.

According to usual crossfilter semantics, [a group should not observe its own dimension's filters](https://github.com/crossfilter/crossfilter/wiki/Crossfilter-Gotchas#a-group-does-not-observe-its-dimensions-filters). So the provider should usually skip any filter dimension name `f` for which `group.dimension === f`.

`do_query` should return a promise which resolves to the data. The shape of this data is unspecified because `unpack_result` (below) will be used to transform the data into the `group.all` format.

 * `unpack_result(data)`: transform the result of `do_query` into standard crossfilter [group.all](https://github.com/crossfilter/crossfilter/wiki/API-Reference#group_all) data, i.e. an array of `{key,value}` objects.

 * `fetch_schema(query_url)`: fetch the schema (dimension definitions) from the server.
   * `query_url`: function that takes a path/query string and constructs a URL to fetch the schema

`fetch_schema` should return a promise which resolves to an object `{fields, xform}`
  * `fields` must be an object where the keys are names of fields which can have dimensions defined on them. Unlike in standard crossfilter, where a dimension is [defined using a key function](https://github.com/crossfilter/crossfilter/wiki/API-Reference#dimension), in xfilter, the dimension constructor takes the name of a field. The values are unspecified, but should be truthy.
  * `xform` must be an object with a subset of the same keys. The values are objects with two methods:
    * `to` converts a key passed to any of the filter functions, to the key format expected by the query provider
    * `fro` converts keys returned by the query provider, to the keys which the user will see when calling `group.all()`

 * `augment_group(anchor, group)` allows the query provider to further customize the group implementation. 
   * `anchor` is the internal state of the group, with members `{id, dimension, values, splitter}`
   * `group` is the public interface of the group

By default, xfilter will create group objects supporting only `.categorical()` (a no-op), `.dispose()`, and `.all()`

This method allows the query provider to add more specific methods, to bin data however the provider allows.

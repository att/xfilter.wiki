The general idea of xfilter is to provide a subset of the crossfilter API, suitable for charting libraries like [dc.js](https://dc-js.github.io/dc.js/). But instead of running the queries in the browser, xfilter will dispatch them to a server such as a conventional database, [Nanocubes](http://nanocubes.net), .

Currently an implementation for Nanocubes is included, as well as an example "fgb" (filter-groupby) database.

Since these queries will usually be asynchronous, xfilter requires you to "commit" each query. You can tie into dc.js' [commitHandler](https://dc-js.github.io/dc.js/docs/html/dc.baseMixin.html#commitHandler__anchor) so that the charts will wait to redraw until the results have been received.
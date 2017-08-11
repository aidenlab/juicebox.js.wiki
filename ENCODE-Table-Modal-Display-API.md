The ENCODE table modal display API is a general purpose table display widget. When presented the table looks like this:

[[/img/encode-modal-table.jpg|encode modal table]]

This is Boostrap modal widget. See `juicebox-current.html` at the comment `<!-- ENCODE Modal -->`

The Encode code base consists of three component objects.

### EncodeTable
`EncodeTable` creates the table markup that is hosted in the Bootstrap model. It also creates the event handlers and click handlers needed by the table.

### EncodeDataSource
`EncodeDataSource` is a general purpose object responsible for retrieving data and mapping it into a format suitable for presentation by `EncodeTable`.

### EncodeTableFormat
`EncodeTableFormat` is an object that supports `EncodeDataSource` in the mapping of it's into format suitable for presentation by `EncodeTable`. 

The objects are loosely coupled and can be designed however you like. The only real requirement are a handful of method signatures that must be implemented as follows:

`EncodeDataSource` must implement a data retrieval method called `retrieveData()` that takes a function object as a parameter. Here from within `EncodeTable` `retrieveData()` is called on `EncodeDataSource` instance `dataSource`. The `EncodeTable` instance method `createTableWithDataSource()` is called with `dataSource`:

```
dataSource.retrieveData(function () {
    self.createTableWithDataSource(dataSource);
});
```


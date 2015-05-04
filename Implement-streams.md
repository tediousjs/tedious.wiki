Tedious is built well to supply data to streams via the `row` event.

Return a stream from your `callProc` like so:

(note you will see some code in here for handling generic-pool... can delete that if you aren't using pools)
```javascript
exports.callProc = function(params, callback) {
  try {
    var Stream = require('stream');
    var s = new Stream;
    s.readable = true;

    pool.acquire(function(err, conn) {
      if(err) {
        //handle err
      }
      else {
        request = new Request(params.statement, function(err, rowCount) {
          if(err) {
            //handle error
          }
        });

        if(params.parameters) {
          for(var i = 0; i < params.parameters.length; i++) {
            var p = params.parameters[i];
            request.addParameter(p.name, p.type, p.value);
          }
        }

        request.on('row', function(row) {
          s.emit('data', JSON.stringify(row));
        });

        request.on('doneProc', function(rowCount, more, returnStatus) {
          if(!more) {
            pool.release(conn);
            s.emit('end');
            callback();
          }
        });
        
        conn.callProcedure(request);
      }
    });

    return s;
  }
  catch(err) {
    //handle error
  }
}
```

then you can consume that stream and pipe it to formatters, handlers, and eventually response like so:
```javascript
ted = require('myTediousProvider');
someHandler = require('handlerModule1');
anotherHandler = require('handlerModule2');
ted.callProc(options)
  .pipe(someHandler)
  .pipe(anotherHandler({whatIsThis:'a parameter passed to the constructor of "another handler"'}))
  .pipe(res);
```

Handler modules are coded like this:
```javascript
var Stream = require('stream');

function renameFieldToID(row,name) {
  if(!(row instanceof Array)) {
    row = [row];
  }
  var lowerName = name.toLowerCase();

  for(var i = 0; i < row.length; i++) {
    if(row[i].metadata.colName.toLowerCase() == lowerName) {
      row[i].metadata.colName = 'id';
    }
  }
}

module.exports = function(params) {
  var s = new Stream;
  s.readable = true;
  s.writable = true;
  s.write = function(row) {
    var rowObject = JSON.parse(row);
    renameFieldToID(rowObject,params.name);
    s.emit('data', JSON.stringify(rowObject));
  };
  s.end = function(row) {
    if(row) {
      s.write(row);
    }
    s.writable = false;
    s.emit('end');
  };
  s.destroy = function() {
    s.writable = false;
    s.emit('end');
  };
  return s;
}
```
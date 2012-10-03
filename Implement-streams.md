Tedious is built well to supply data to streams via the ```row event.

Return a stream from your callProc like so:

(note you will see some code in here for handling generic-pool... can delete that if you aren't using pools)
```javascript
exports.callProc = function(params, callback){
  try{
    var Stream = require('stream')
    var s = new Stream
    s.readable = true

    pool.acquire(function(err, conn) {
      if (err) {
        //handle err
      }
      else{
        request = new Request(params.statement , function(err,rowCount) {
          if (err) {
            //handle error
          }
        })

        if(params.parameters){
          for(var i = 0; i < params.parameters.length; i++){
            var p = params.parameters[i]
            request.addParameter(p.name, p.type, p.value)
          }
        }

        request.on('row', function(row) {
          s.emit('data',JSON.stringify(row))
        });

        request.on('doneProc',function (rowCount, more, returnStatus) {
          if(!more){
            pool.release(conn);
            s.emit('end')
            callback()
          }
        })
        
        conn.callProcedure(request)
      }
    })

    return s
  }
  catch(err){
    console.log(err,'caa-api-2.lib.data.tedious.tediousDataStream.callProc.catch error ')
  }
}
```
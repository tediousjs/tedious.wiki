generic-pool (`npm install generic-pool`) works great

use the following pattern:
```javascript
var Connection = require('tedious').Connection
var Request = require('tedious').Request

var TYPES = require('tedious').TYPES
exports.TYPES = TYPES  //used to form parameters to send in

var tediousConfig = require('./tediousConfig.json') 

var poolApi = require('generic-pool')
var poolConfig = require('./poolConfig.json')  
var pool = poolApi.Pool({
  name: poolConfig.name,
  max: poolConfig.max,
  min: poolConfig.min,
  idleTimeoutMillis: poolConfig.idleTimeoutMillis,
  create: function(callback) {
    try {
      new Connection(tediousConfig).on('connect', function(err) {
        if(err) {
          console.log(err)
        }
        else {
          callback(err,this)
        }
      })
    }
    catch(err) {
      console.log(err)
    }
  },
  destroy: function(conn) {
    conn.close()
  }
})
```

where poolConfig looks like:
```javascript
{
  "name": "tediousPool",
  "max": 100,
  "min": 2,
  "idleTimeoutMillis": 30000
}
```
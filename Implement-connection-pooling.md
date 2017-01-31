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
var poolFactory = {
  create: function() {
    return new Promise(function(resolve, reject) {
      try {
        new Connection(tediousConfig).on('connect', function(err) {
          if(err) {
            console.log(err)
            return reject(err)
          }
          resolve(this)
        })
    }
    catch(err) {
      console.log(err)
      reject(err)
    }
  },
  destroy: function(conn) {
    return Promise.resolve(conn.close())
  }
}

var pool = poolApi.createPool(poolFactory, poolConfig);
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
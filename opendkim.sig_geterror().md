## DESCRIPTION
This call retrieves the error code from the signature, which can be passed to `opendkim.get_errorstr` to get a string describing the error.  This function uses the signature handle found by `opendkim.get_signature()` to pull the selector from.  Internally, this function calls `opendkim.get_signature()`, so there is no need to explicitly call it yourself.

## ARGUMENTS
Type: `undefined`

## RETURN VALUES
* throws an error if there is no signature on the message.
* returns an integer representing one of the possible error values.

## NOTES
* none

## EXAMPLE (async/await)                                                                                 
                                                                                                         
```js                                                                                                    
const OpenDKIM = require('node-opendkim');                                                               
                                                                                                         
async function verify(message) {                                                                         
  var opendkim = new OpenDKIM();                                                                         
                                                                                                         
  try {                                                                                                  
    await opendkim.verify({id: undefined});                                                              
    await opendkim.chunk({                                                                               
      message: message,                                                                                  
      length: message.length                                                                             
    });                                                                                                  
    await opendkim.chunk_end();                                                                          
    var error = opendkim.sig_geterror();                                                                 
    if (error != 0) {                                                                                    
      throw error;                                                                                       
    }                                                                                                    
  } catch (err) {                                                                                        
    console.log(opendkim.sig_geterrorstr(opendkim.sig_geterror()););                                     
    console.log(err);                                                                                    
  }                                                                                                      
}                                                                                                        
```                                                                                                      
                                                                                                         
## EXAMPLE (sync)                                                                                        
                                                                                                         
```js                                                                                                    
const OpenDKIM = require('node-opendkim');                                                               
                                                                                                         
function verify_sync(message) {                                                                          
  var opendkim = new OpenDKIM();                                                                         
                                                                                                         
  try {                                                                                                  
    opendkim.verify_sync({id: undefined});                                                               
    opendkim.chunk_sync({                                                                                
      message: message,                                                                                  
      length: message.length                                                                             
    });                                                                                                  
    opendkim.chunk_end_sync();                                                                           
    var error = opendkim.sig_geterror();                                                                 
    if (error != 0) {                                                                                    
      throw error;                                                                                       
    }                                                                                                    
  } catch (err) {                                                                                        
    console.log(opendkim.sig_geterrorstr(opendkim.sig_geterror()););                                     
    console.log(err);                                                                                    
  }                                                                                                      
}                                                                                                        
```

## EXAMPLE (errback)                                                                                     
                                                                                                         
```js                                                                                                    
const OpenDKIM = require('node-opendkim');                                                               
                                                                                                         
function verify(message, callback) {                                                                     
  var opendkim = new OpenDKIM();                                                                         
                                                                                                         
  opendkim.verify({id: undefined}, function (err, result) {                                              
    if (err) {                                                                                           
      return callback(err, result);                                                                      
    }                                                                                                    
                                                                                                         
    var options = {                                                                                      
      message: message,                                                                                  
      length: message.length                                                                             
    };                                                                                                   
                                                                                                         
    opendkim.chunk(options, function (err, result) {                                                     
      if (err) {                                                                                         
        return callback(err, result);                                                                    
      }                                                                                                  
                                                                                                         
      opendkim.chunk_end(function (err, result) {                                                        
        if (err) {                                                                                       
          console.log(opendkim.sig_geterrorstr(opendkim.sig_geterror()););                               
          return callback(err, result);                                                                  
        }                                                                                                
                                                                                                         
        var error = opendkim.sig_geterror();                                                             
        if (error != 0) {                                                                                
          return callback(new Error(error), result);                                                     
        }                                                                                                
                                                                                                         
        return callback(err, result);                                                                    
      });                                                                                                
    });                                                                                                  
  });                                                                                                    
}                                                                                                        
                                                                                                         
verify(message, function (err, domain) {                                                                 
  if (err) {                                                                                             
    // handle error                                                                                      
    console.log(err);                                                                                    
    return;                                                                                              
  }                                                                                                      
                                                                                                         
  // success                                                                                             
});                                                                                                      
```
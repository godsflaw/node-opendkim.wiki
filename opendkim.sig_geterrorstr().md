## DESCRIPTION
This call returns a string describing the error for a specified error code, which can be found using `opendkim.get_error()`.  This method does not rely on any state to function.

## ARGUMENTS
Type: `undefined`

## RETURN VALUES
* returns a string describing the error code. 

## NOTES
* none

## EXAMPLE
```js                                                                           
try {
  var opendkim = new OpenDKIM();

  opendkim.verify({id: undefined});
  opendkim.chunk({
    message: message,
    length: message.length
  });
  opendkim.chunk_end();
} catch (err) {
  var err_code = opendkim.sig_geterror();
  if (err_code === 0) {
    console.log('Error: ' + err.message);
  } else {
    console.log(
      'Error: ' + err.message + ', ' +
      opendkim.sig_geterrorstr(err_code)
    );    
  }
}
```
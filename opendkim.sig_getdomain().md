## DESCRIPTION
This call retrieves the signing domain from the signature ultimately used to verify a message.  This can be called after `opendkim.eoh()`.  This function uses the signature handle found by `opendkim.get_signature()` to pull the domain from.  Internally, this function calls `opendkim.get_signature()`, so there is no need to explicitly call it yourself.

## ARGUMENTS
Type: `undefined`

## RETURN VALUES
* throws an error if
  * The function was called before `opendkim.eoh()` and thus `opendkim.verify()`
* returns the identity string on success, or empty string if there isn't one.

## NOTES
* throws an error if there is simply no signature on the message.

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
  var domain = opendkim.sig_getdomain();
} catch (err) {
  console.log(err);
}
```
## DESCRIPTION
This call retrieves the number of bytes of the canonicalized message and the number of bytes that were included in the signed message.  This can be called after `opendkim.eoh()`.  This function uses the signature handle found by `opendkim.get_signature()` to pull the selector from.  Internally, this function calls `opendkim.get_signature()`, so there is no need to explicitly call it yourself.

## ARGUMENTS
Type: `undefined`

## RETURN VALUES
* throws an error if
  * The function was called before `opendkim.eoh()` and thus `opendkim.verify()`
* returns the canonicalized message length in the following format:
```js
{
  "msglen": 512, // Number of bytes in the canonicalized form of the message. Note: for simple this should be about the size of the message and for relaxed this could be significantly less.
  "canonlen": 256, // Number of bytes in the canonicalized form of the message that were included in the signed messaged. 
  "signlen": -1 // The signature length limit for the signature. If none was provided then -1 is returned.
}
```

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
  var canonlen = opendkim.sig_getcanonlen();
} catch (err) {
  console.log(err);
}
```
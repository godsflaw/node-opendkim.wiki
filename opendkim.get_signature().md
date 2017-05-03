## DESCRIPTION
This call retrieves the signature ultimately used to verify a message.  This must be called after either `opendkim.chunk_end()` or `opendkim.eom()`, and all it does is set the internal sig handle with either the first signature found to be valid that was not flagged to be ignored by the caller, or if none were valid, the first signature not flagged to be ignored by the caller.

## ARGUMENTS
Type: `undefined`

## RETURN VALUES
* throws an error if
** The function was called before `opendkim.chunk_end()` or `opendkim.eom()` and thus `opendkim.verify()`
** The message represented was not signed.
* returns `self` if the internal signature handle is set, thus allowing interrogation of the signature.

## NOTES
* throws an error if there is simply no signature on the message.

## EXAMPLE
```js                                                                           
try {
  var opendkim = new OpenDKIM();

  opendkim.query_method('DKIM_QUERY_FILE');
  opendkim.query_info('../fixtures/testkeys');

  opendkim.verify({id: undefined});
  opendkim.chunk({
    message: messages.good,
    length: messages.good.length
  });
  opendkim.chunk_end();
  opendkim.get_signature();
} catch (err) {
  console.log(err);
}
```
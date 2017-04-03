## DESCRIPTION
This call terminates one or many calls to `opendkim.chunk()`, and will return the DKIM results the same way `opendkim.eom()` does.  When using `opendkim.chunk()`, one must validate the message using this call.                                  
                                                                                
`opendkim.chunk_end()` is called to validate a message when done calling `opendkim.chunk()`.                                                             

## ARGUMENTS
Type: `undefined`

## RETURN VALUES                                                              
* On failure, an exception is thrown that indicates the cause of the problem.

## NOTES
* All the same notes for `opendkim.eom()` apply here.

## EXAMPLE
```js                                                                           
try {
  var opendkim = new OpenDKIM();
  opendkim.verify({
    id: undefined // optional (default: undefined)
  });

  // Adding body chunks, when finished call opendkim.eom().  This too
  // can take many chunks.  Do NOT include the terminating DOT.
  var message = 'From: <herp@derp.com>\r\n';
  message += '\r\n';
  message += 'this is a test';
  opendkim.chunk({
    message: message,
    length: message.length
  });
  opendkim.chunk_end();
} catch (err) {
  console.log(err);
}
```
## DESCRIPTION
Handle a piece of a message's body. The body block should contain normal `CRLF` line termination and be in canonical form (e.g., with dot-stuffing removed, if any).  `opendkim.body()` is called zero or more times between `opendkim.eoh()` and `opendkim.eom()`.

**For more information:**                                                           
http://www.opendkim.org/libopendkim/dkim_body.html

## ARGUMENTS
Type: `Object`
- `body`: The body chunk with normal `CRLF` line termination, no dot-stuffing, and the terminating DOT removed.
- `length`: length of the body chunk.                                           

## RETURN VALUES                                                              
* On failure, an exception is thrown that indicates the cause of the problem.

## NOTES
* Dot stuffing and the terminating dot in the message body are expected to be removed by the caller.  If they appear within body, they are assumed to be part of the message body and will be included in the hashed data. This is true of any content modification that might be done by the MTA.                                                                    

## EXAMPLE
```js                                                                           
try {
  var opendkim = new OpenDKIM();
  opendkim.verify({
    id: undefined // optional (default: undefined)
  });

  // Adding one header at a time, when finished call opendkim.eoh()
  var header = 'From: <herp@derp.com>';
  opendkim.header({
      header: header,
      length: header.length
  });
  opendkim.eoh();

  // Adding body chunks, when finished call opendkim.eom().  This too
  // can take many chunks.  Do NOT include the terminating DOT.
  var body = 'this is a test';
  opendkim.body({
    body: body,
    length: body.length
  });
} catch (err) {
  console.log(err);
}
```
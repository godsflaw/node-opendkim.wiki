## DESCRIPTION
Denote end-of-headers for a message.  `opendkim.eoh()` is called when the delimiter between the message's headers and its body is encountered.  That is, when one is done processing the header section.                                                             

**For more information:**                                                           
http://www.opendkim.org/libopendkim/dkim_eoh.html

## ARGUMENTS
Type: `undefined`

## RETURN VALUES                                                              
* On failure, an exception is thrown that indicates the cause of the problem.

## NOTES
* This function may throw `DKIM_STAT_NOSIG` when verifying if no signature was present in the message headers. This is simply advisory; you must continue executing down to the `opendkim.eom()` call to determine whether or not a signature should have been present.                                         
* This function can throw `DKIM_STAT_SYNTAX` when verifying if a header that must be signed was not included in a received signature, or if the message appeared to contain no sender header field. In the latter case, the dkim handle is rendered unusable by future calls to `opendkim.body()` or `opendkim.eom()`.                                                           
* This function can throw `DKIM_STAT_CANTVRFY` when verifying if all discovered signatures were either marked to be ignored, contained syntax errors, or failed verification attempts. This is only tested if the `DKIM_LIBFLAG_EOHCHECK` library flag is set.                                
* This function can throw `DKIM_STAT_SYNTAX` in either mode if the input message does not conform to the header field count checks imposed by the `DKIM_LIBFLAG_STRICTHDRS` library flag.                                     
* This function can throw `DKIM_STAT_NORESOURCE` for a verifying handle if an attempt to construct a DNS query based on the selector and domain in a signature exceeded the maximum allowable query size.                                                             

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
} catch (err) {
  console.log(err);
}
```
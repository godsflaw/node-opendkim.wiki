## DESCRIPTION
Flush cached entries when caching is enabled in the library.  `opendkim.flush_cache()` can be called at any time.                             

**For more information:**                                                           
http://www.opendkim.org/libopendkim/dkim_flush_cache.html

## ARGUMENTS
Type: `undefined`

## RETURN VALUES                                                              
* `-1` if caching is not active for this library instance.                      
* Number of records flushed if caching is active.                               


## NOTES
* Caching is selected by setting the `DKIM_LIBFLAGS_CACHE` flag using the `opendkim.options()` method.                                                        
* Caching requires a special compile-time option to `libopendkim` since it also adds a library dependency to applications.                              
                                      
## EXAMPLE
```js                                                                           
try {
  var opendkim = new OpenDKIM();
  // TODO(godsflaw): fill this out so that it uses a cache
  opendkim.flush_cache();
} catch (err) {
  console.log(err);
}
```
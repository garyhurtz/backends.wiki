## Caches
Caches apply the FileSystem backends to provide simple FileSystem caches, which can be used (for example) in conjunction with the S3Backends to cache objects retrieved from S3 to the local FileSystem.

### JsonCache
The JsonCache is essentially a FileSystemJsonBackend with an additional *timeout* parameter. When objects are dumped to the FileSystem, they are wrapped in an extra dictionary which stores the expiration time of the object. When the object is retrieved it is unpacked, the expiration time is tested and, if the object is still valid, the object is returned.

When an object is retrieved from the cache one of the following happens:

* key is not in cache - return None
* key is in cache, expiration has passed - delete item from cache and return None
* key is in cache, expiration has not passed - deserialize and return the Python object

When the JsonCache is instantiated the default timeout is set, although this can be overridden on an object-by-object basis when the object is dumped into the cache.

### TextCache
The TextCache is essentially a FileSystemTextBackend with object expirations.

When an object is retrieved from the cache one of the following happens:

* key is not in cache - return None
* key is in cache, expiration has passed - delete item from cache and return None
* key is in cache, expiration has not passed - deserialize and return the Unicode string

Unicode strings are stored as-defined, and cache expiration is implemented by accessing the file age.
Unlike the JsonCache, per-object expiration is not supported.
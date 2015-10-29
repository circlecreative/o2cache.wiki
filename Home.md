O2Cache
=======
O2System features wrappers around some of the most popular forms of fast and dynamic caching. All but file-based caching require specific server requirements, and a Fatal Exception will be thrown if server requirements are not met. 

> Below are examples of various types of cache storage engine using single driver without fallback driver, following by example of its configuration.

Using Files Storage Engine
--------------------------
```php
use O2System\Cache

$cache = new Cache(array(
    'driver' => 'files', 
    'path' => 'path/to/cache/directory/'
));

if( ! $foo = $cache->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $cache->save('foo', $foo, 300);
}
```

Using APC Storage Engine
------------------------
```php
use O2System\Cache

$cache = new Cache(['driver' => 'apc']);

if( ! $foo = $cache->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $cache->save('foo', $foo, 300);
}
```

Using Memcached Storage Engine
------------------------------
```php
use O2System\Cache

$cache = new Cache(array(
    'driver' => 'memcached', 
    'host' => '127.0.0.1', 
    'port' => 11211, 
    'weight' => 1
));

if( ! $foo = $cache->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $cache->save('foo', $foo, 300);
}
```

Using Wincache Storage Engine
-----------------------------
```php
use O2System\Cache

$cache = new Cache(['driver' => 'wincache']);

if( ! $foo = $cache->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $cache->save('foo', $foo, 300);
}
```

Using Redis Storage Engine
--------------------------
```php
use O2System\Cache

$cache = new Cache(array(
   'driver' => 'redis', 
   'socket' => 'tcp' // 'tcp' or 'unix'
   'host' => '127.0.0.1', 
   'port' => 6379, 
   'password' => 'your-password' // (optional)
   'timeout' => 5
));

// 5 Minutes Redis Cache
if( ! $foo = $cache->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $cache->save('foo', $foo, 300);
}

// Static Redis Cache
if( ! $forever = $cache->get('forever') )
{
  echo 'Saving to the cache!<br />';
  $forever = 'static cache';

  // Save into the cache forever
  $cache->save('forever', $forever, FALSE);
}
```
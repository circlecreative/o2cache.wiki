O2Cache
=======
O2System features wrappers around some of the most popular forms of fast and dynamic caching. All but file-based caching require specific server requirements, and a Fatal Exception will be thrown if server requirements are not met.

Using Files Storage Engine
--------------------------
```php
use O2System\Cache
$cache = new Cache;
$files = $cache->setup(array(
    'driver' => 'files', 
    'path' => 'path/to/cache/directory/'
));

if( ! $foo = $files->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $files->save('foo', $foo, 300);
}
```

Using APC Storage Engine
------------------------
```php
use O2System\Cache
$cache = new Cache;
$apc = $cache->setup(['driver' => 'apc']);

if( ! $foo = $apc->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $apc->save('foo', $foo, 300);
}
```

Using Memcached Storage Engine
------------------------------
```php
use O2System\Cache
$cache = new Cache;
$memcached = $cache->setup(array(
    'driver' => 'memcached', 
    'host' => '127.0.0.1', 
    'port' => 11211, 
    'weight' => 1
));

if( ! $foo = $memcached->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $memcached->save('foo', $foo, 300);
}
```

Using Wincache Storage Engine
-----------------------------
```php
use O2System\Cache
$cache = new Cache;
$wincache = $cache->setup(['driver' => 'wincache']);

if( ! $foo = $wincache->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $wincache->save('foo', $foo, 300);
}
```

Using Redis Storage Engine
--------------------------
```php
use O2System\Cache
$cache = new Cache;
$redis = $cache->setup(array(
   'driver' => 'redis', 
   'socket' => 'tcp' // 'tcp' or 'unix'
   'host' => '127.0.0.1', 
   'port' => 6379, 
   'password' => 'your-password' // (optional)
   'timeout' => 5
));

// 5 Minutes Redis Cache
if( ! $foo = $redis->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $redis->save('foo', $foo, 300);
}

// Static Redis Cache
if( ! $forever = $redis->get('forever') )
{
  echo 'Saving to the cache!<br />';
  $forever = 'static cache';

  // Save into the cache forever
  $redis->save('forever', $forever, FALSE);
}
```
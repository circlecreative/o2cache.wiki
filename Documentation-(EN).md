Installation
------------
The best way to install [O2Cache](https://packagist.org/packages/o2system/o2cache) is to use [Composer](https://getcomposer.org)
```
composer require o2system/o2cache:"dev-master"
```

Initializing a Cache
----------------------
```php
use O2System\Cache;

// Without Fallback Driver
$cache = new Cache(['driver' => 'redis']);

// With Fallback Driver
$cache = new Cache(array(
    'storage' => ['driver' => 'redis'],
    'fallback' => ['driver' => 'files', 'path' => 'path/to/cache/']
));
```
> $cache will be used as an example variable at this documentation page.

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

Is Supported
------------
```php
/*
 * @return bool
 * @throws BadFunctionCallException
 */
$cache->is_supported();
```

Get Cache
---------
Look for cached item in the cache storage engine by ID. If item exists will returning the cached data and if not will returning FALSE.

```php
/*
 * @param string $id Cache ID
 *
 * @return bool
 */
$cache->get('CACHE_ID');
```

Save Cache
----------
Save an item into the cache storage engine. If saving item fails, the method will returning FALSE.

```php
/*
 * @param string    $id   Cache Item ID.
 * @param mixed     $data Cache Data, can be fill with string, array or object.
 * @param int|bool  $ttl  Cache Lifetime.
 * @param bool      $raw  Whether to store the raw value
 *
 * @return bool
 */
$cache->save('CACHE_ID', 'CACHE_DATA', 3600, FALSE);
```

Delete Cache
------------
Delete a specific item from the cache storage engine. If item deletion fails, the method will returning FALSE. 

```php
/*
 * @param string    $id   Cache Item ID.
 *
 * @return bool
 */
$cache->delete('CACHE_ID');
```

Atomic Increment
----------------
Performs atomic incrementation of a raw stored value.

```php
/*
 * @param string  $id      Cache Item ID.
 * @param int     $offset  Step / value to add
 * @return bool
 */

// example: 'iterator' has a value of 2

$cache->increment('iterator'); // result: 'iterator' is now 3.

$cache->increment('iterator', 3); // result: 'iterator' is now 6.
```

Atomic Decrement
----------------
Performs atomic decrementation of a raw stored value.

```php
/*
 * @param string  $id      Cache Item ID.
 * @param int     $offset  Step / value to add
 * @return bool
 */

// example: 'iterator' has a value of 6

$cache->decrement('iterator'); // result: 'iterator' is now 5.

$cache->decrement('iterator', 2); // result: 'iterator' is now 3.
```

Clean Cache
-----------
Clean entire cache. If the deletion of the cache items fails, the method will returning FALSE.

```php
/*
 * @return bool
 */
$cache->destroy();
```

Cache Info
----------
Returning metadata information off the entire cache. The information returned and the structure of the metadata is dependent on which storage engine is being used.

```php
/*
 * @return mixed
 */
var_dump( $cache->info() );
```

Cache Item Metadata
-------------------
Return detailed metadata information on a specific item in the storage engine. The information returned and the structure of the metadata is dependent on which storage engine is being used.

```php
/*
 * @param string $id Cache ID
 *
 * @return mixed
 */
var_dump( $cache->get_metadata('CACHE_ID') );
```
# Installation

The best way to install [O2Cache](https://packagist.org/packages/o2system/o2cache) is to use [Composer](https://getcomposer.org)
```
composer require o2system/o2cache
```

# Initializing a Cache

```php
use O2System\Cache;

// Single Initialization 
$cache = new Cache(
			[
				'handler'  => 'redis',
				'host'     => '127.0.0.1',
				'password' => NULL,
				'port'     => 6379,
				'timeout'  => 0,
				'prefix'   => '',
			] );

// Multiple Initialization
$cache = new Cache(
			[
				'default' => [
					'handler'  => 'redis',
					'host'     => '127.0.0.1',
					'password' => NULL,
					'port'     => 6379,
					'timeout'  => 0,
					'prefix'   => '',
				],
				'files'   => [
					'handler' => 'file',
					'path'    => 'path/to/files/cache/directory/',
				],
			] );
```
> $cache will be used as an example variable at this documentation page.

### Using File Storage Platform Configuration

```php
use O2System\Cache

$cache = new Cache(array(
    'handler' => 'file', 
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

### Using APC Storage Plaform Configuration

```php
use O2System\Cache

$cache = new Cache(['handler' => 'apc']);

if( ! $foo = $cache->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $cache->save('foo', $foo, 300);
}
```

### Using Memcached Storage Platform Configuration

```php
use O2System\Cache

$cache = new Cache([
    'handler' => 'memcached', 
    'host' => '127.0.0.1', 
    'port' => 11211, 
    'weight' => 1
]);

if( ! $foo = $cache->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $cache->save('foo', $foo, 300);
}
```

### Using Wincache Storage Platform Configuration

```php
use O2System\Cache

$cache = new Cache(['handler' => 'wincache']);

if( ! $foo = $cache->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $cache->save('foo', $foo, 300);
}
```

### Using XCache Storage Platform Configuration

```php
use O2System\Cache

$cache = new Cache(['handler' => 'xcache']);

if( ! $foo = $cache->get('foo') )
{
  echo 'Saving to the cache!<br />';
  $foo = 'foobar!';

  // Save into the cache for 5 minutes
  $cache->save('foo', $foo, 300);
}
```

### Using Redis Storage Platform Configuration

```php
use O2System\Cache

$cache = new Cache([
   'handler' => 'redis', 
   'socket' => 'tcp' // 'tcp' or 'unix'
   'host' => '127.0.0.1', 
   'port' => 6379, 
   'password' => NULL // (string|NULL)
   'timeout' => 5
]);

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

# O2System\Cache Class Reference

### Load Storage Platform
```php
/**
 * Load
 *
 * Cache storage handler loader
 *
 * @param string     $storage Object Handler Identifier
 * @param array|null $config  Handler config configuration, if null will be try to load from defined config
 *
 * @access  public
 * @return  mixed
 * @throws  \O2System\Cache\UnsupportedHandlerException
 */	
$files = $cache->load('files', array $config = []);
```

### Calling handler object using magic method
```php
$cache->files->get('CACHE_KEY');
```
> supported only if you're using multiple initialize.

### Is Supported
```php
/*
 * @return bool
 */
Cache::isSupported( 'redis' );
```

# Platform HandlerInterface Class Reference

### Get Current Platform
```php
/**
 * @return string
 */
$cache->getPlatform();
```

### Set Config and Initialize
Use to help manually initialize standalone cache platform handler.

```php
use O2System\Handlers\Files;
use O2System\Cache\Config;

$files = new Files;

/*
 * @return void
 */
$files->setConfig( new Config( ['path' => 'path/to/files/cache/directory/' ] );

/*
 * @return void
 */
$files->initialize();
```

### Set Key Prefix
```php
/*
 * @return HandlerInterface
 */
$cache->setPrefix('STRING_KEY_PREFIX');
```

### Get Cache
Look for cached item in the cache storage engine by ID. If item exists will returning the cached data and if not will returning FALSE.

```php
/*
 * @param string $key Cache key name
 *
 * @return mixed
 */
$cache->get('CACHE_KEY');
```

### Save Cache
Save an item into the cache storage engine. If saving item fails, the method will returning FALSE.

```php
/*
 * @param string    $key  Cache Item Key Name.
 * @param mixed     $data Cache Data, can be fill with string, array or object.
 * @param int|bool  $ttl  Cache Lifetime.
 * @param bool      $raw  Whether to store the raw value
 *
 * @return bool
 */
$cache->save('CACHE_KEY', 'CACHE_DATA', 3600, FALSE);
```

### Delete Cache
Delete a specific item from the cache storage engine. If item deletion fails, the method will returning FALSE. 

```php
/*
 * @param string    $id   Cache Item ID.
 *
 * @return bool
 */
$cache->delete('CACHE_ID');
```

### Atomic Increment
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

### Atomic Decrement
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

### Clean Cache
Clean entire cache. If the deletion of the cache items fails, the method will returning FALSE.

```php
/*
 * @return bool
 */
$cache->destroy();
```

### Cache Info
Returning metadata information off the entire cache. The information returned and the structure of the metadata is dependent on which storage platform is being used.

```php
/*
 * @return mixed
 */
var_dump( $cache->getInfo() );
```

### Cache Item Metadata
Return detailed metadata information on a specific item in the storage engine. The information returned and the structure of the metadata is dependent on which storage platform is being used.

```php
/*
 * @param string $key Cache Key
 *
 * @return mixed
 */
var_dump( $cache->getMetadata('CACHE_KEY') );
```

### Is Supported
```php
/*
 * @return bool
 */
$cache->isSupported();
```
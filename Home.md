Welcome to the o2cache wiki!

Installation
------------
The best way to install [O2Cache](https://packagist.org/packages/o2system/o2cache) is to use [Composer][9]
```
composer require o2system/o2cache:'dev-master'
```

Usage
-----
```php
use O2System\Cache;

// Without Fallback Driver
$cache = new Cache(['driver' => 'redis']);

// With Fallback Driver
$cache = new Cache(array(
    'storage' => ['driver' => 'redis'],
    'fallback' => ['driver' => 'files']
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

More details at the [Wiki](http://github.com/circlecreative/o2cache/wiki).

Ideas and Suggestions
---------------------
Please kindly mail us at [developer@o2system.in][7].

Bugs and Issues
---------------
Please kindly submit your [issues at Github][5] so we can track all the issues along development.

System Requirements
-------------------
- PHP 5.4+
- PHP Extension [Memcached (Optional)](http://php.net/memcached)
- PHP Extension [Redis (Optional)](http://redis.io/)
- PHP Extension [Wincache (Optional)](http://php.net/wincache)
- PHP Extension [APC (Optional)](http://php.net/apc)
- [Composer][9]

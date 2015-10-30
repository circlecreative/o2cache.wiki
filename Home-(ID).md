O2Cache
=======
O2System memiliki beberapa fitur cache populer, dan penggunaan nya cepat dan dinamis, kecuali caching yang berbasis file dan memerlukan persayaratan tertentu, Fatal Exception akan ditampilkan jika persyaratan server tidak terpenuhi

> dibawah ini adalah contoh dari berbagai jenis penyimpanan Cache Engine yang menggunakan satu driver, berikut konfigurasinya

Caching Menggunakan File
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

Caching menggunakan APC Engine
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

Caching menggunakan Memcached Engine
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

Caching menggunakan Wincache Engine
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

Caching menggunakan Redis Engine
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
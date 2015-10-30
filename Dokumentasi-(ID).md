Cara Install
------------
Cara terbaik untuk menginstall [O2Cache](https://packagist.org/packages/o2system/o2cache) dengan Menggunakan [Composer](https://getcomposer.org)
```
composer require o2system/o2cache:"dev-master"
```

Cara menginisialisasi O2Cache
----------------------
```php
use O2System\Cache;

// Tanpa Fallback Driver
$cache = new Cache(['driver' => 'redis']);

// Dengan Fallback Driver
$cache = new Cache(array(
    'storage' => ['driver' => 'redis'],
    'fallback' => ['driver' => 'files', 'path' => 'path/to/cache/']
));
```
> $cache akan digunakan sebagai contoh variabel  di halaman dokumentasi ini.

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
Cara Memeriksa dukungan
------------
cara memeriksa dukungan Engine Cache di server anda
```php
/*
 * @return bool
 * @throws BadFunctionCallException
 */
$cache->is_supported();
```

Cara Mendapatkan Hasil Cache
---------
Pencarian Cache didalam engine Cache harus menggunakan Identitas . jika data cache isi maka akan membalikan isi dari cache tersebut dan jika kosong maka akan membalikan (boolean) FALSE.

```php
/*
 * @param string $id Cache ID
 *
 * @return bool
 */
$cache->get('CACHE_ID');
```

Cara Menyimpan Cache
----------
Menyimpan data kedalam cache storage. Jika proses penyimpanan gagal maka akan membalikan (boolean) FALSE.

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

Cara Menghapus Cache
------------
Menghapus data dari cache storage. Jika proses penghapusan gagal maka akan membalikan (boolean) FALSE. 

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
Melakukan penambahan nilai atom dari data yang disimpan.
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
Melakukan pengurangan nilai atom dari data yang disimpan.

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

Membersihkan Cache
-----------
Membersihkan seluruh cache. Jika penghapusan item cache yang gagal, metode yang akan mengembalikan (boolean) FALSE.

```php
/*
 * @return bool
 */
$cache->destroy();
```

Mencari info Cache
----------
Membuat informasi dari seluruh cache dalam bentuk metadata. Informasi yang dikembalikan tergantung pada yang Engine Cache yang sedang digunakan.

```php
/*
 * @return mixed
 */
var_dump( $cache->info() );
```

cara Menggunakan Cache dengan teknik metadata
-------------------
Mengambil rincian informasi dalam bentuk metadata. Struktur informasi metadata tergantung dari storage engine cache yang digunakan.

```php
/*
 * @param string $id Cache ID
 *
 * @return mixed
 */
var_dump( $cache->get_metadata('CACHE_ID') );
```
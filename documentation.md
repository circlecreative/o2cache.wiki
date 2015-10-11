<div class="section" id="caching-driver">

# Caching Driver[¶](#caching-driver "Permalink to this headline")

CodeIgniter features wrappers around some of the most popular forms of fast and dynamic caching. All but file-based caching require specific server requirements, and a Fatal Exception will be thrown if server requirements are not met.

<div class="contents local topic" id="contents">

*   [Example Usage](#example-usage)
*   [Class Reference](#class-reference)
*   [Drivers](#drivers)
    *   [Alternative PHP Cache (APC) Caching](#alternative-php-cache-apc-caching)
    *   [File-based Caching](#file-based-caching)
    *   [Memcached Caching](#memcached-caching)
    *   [WinCache Caching](#wincache-caching)
    *   [Redis Caching](#redis-caching)
    *   [Dummy Cache](#dummy-cache)

</div>

<div class="section" id="example-usage">

## [Example Usage](#id1)[¶](#example-usage "Permalink to this headline")

The following example will load the cache driver, specify [APC](#alternative-php-cache-apc-caching) as the driver to use, and fall back to file-based caching if APC is not available in the hosting environment.

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nv">$this</span><span class="o">-></span><span class="na">load</span><span class="o">-></span><span class="na">driver</span><span class="p">(</span><span class="s1">'cache'</span><span class="p">,</span> <span class="k">array</span><span class="p">(</span><span class="s1">'adapter'</span> <span class="o">=></span> <span class="s1">'apc'</span><span class="p">,</span> <span class="s1">'backup'</span> <span class="o">=></span> <span class="s1">'file'</span><span class="p">));</span>

<span class="k">if</span> <span class="p">(</span> <span class="o">!</span> <span class="nv">$foo</span> <span class="o">=</span> <span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">get</span><span class="p">(</span><span class="s1">'foo'</span><span class="p">))</span>
<span class="p">{</span>
        <span class="k">echo</span> <span class="s1">'Saving to the cache!<br />'</span><span class="p">;</span>
        <span class="nv">$foo</span> <span class="o">=</span> <span class="s1">'foobarbaz!'</span><span class="p">;</span>

        <span class="c1">// Save into the cache for 5 minutes</span>
        <span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">save</span><span class="p">(</span><span class="s1">'foo'</span><span class="p">,</span> <span class="nv">$foo</span><span class="p">,</span> <span class="mi">300</span><span class="p">);</span>
<span class="p">}</span>

<span class="k">echo</span> <span class="nv">$foo</span><span class="p">;</span>
</pre>

</div>

</div>

You can also prefix cache item names via the **key_prefix** setting, which is useful to avoid collisions when you’re running multiple applications on the same environment.

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nv">$this</span><span class="o">-></span><span class="na">load</span><span class="o">-></span><span class="na">driver</span><span class="p">(</span><span class="s1">'cache'</span><span class="p">,</span>
        <span class="k">array</span><span class="p">(</span><span class="s1">'adapter'</span> <span class="o">=></span> <span class="s1">'apc'</span><span class="p">,</span> <span class="s1">'backup'</span> <span class="o">=></span> <span class="s1">'file'</span><span class="p">,</span> <span class="s1">'key_prefix'</span> <span class="o">=></span> <span class="s1">'my_'</span><span class="p">)</span>
<span class="p">);</span>

<span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">get</span><span class="p">(</span><span class="s1">'foo'</span><span class="p">);</span> <span class="c1">// Will get the cache entry named 'my_foo'</span>
</pre>

</div>

</div>

</div>

<div class="section" id="class-reference">

## [Class Reference](#id2)[¶](#class-reference "Permalink to this headline")

<dl class="class">

<dt id="CI_Cache">_class_ <tt class="descname">CI_Cache</tt>[¶](#CI_Cache "Permalink to this definition")</dt>

<dd>

<dl class="method">

<dt id="CI_Cache::is_supported"><tt class="descname">is_supported</tt><big>(</big>_$driver_<big>)</big>[¶](#CI_Cache::is_supported "Permalink to this definition")</dt>

<dd>

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"></colgroup>

<tbody valign="top">

<tr class="field-odd field">

<th class="field-name">Parameters:</th>

<td class="field-body">

*   **$driver** (_string_) – the name of the caching driver

</td>

</tr>

<tr class="field-even field">

<th class="field-name">Returns:</th>

<td class="field-body">

TRUE if supported, FALSE if not

</td>

</tr>

<tr class="field-odd field">

<th class="field-name">Return type:</th>

<td class="field-body">

bool

</td>

</tr>

</tbody>

</table>

This method is automatically called when accessing drivers via <tt class="docutils literal"><span class="pre">$this->cache->get()</span></tt>. However, if the individual drivers are used, make sure to call this method to ensure the driver is supported in the hosting environment.

<div class="highlight-ci">

<div class="highlight">

<pre><span class="k">if</span> <span class="p">(</span><span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">apc</span><span class="o">-></span><span class="na">is_supported</span><span class="p">())</span>
<span class="p">{</span>
        <span class="k">if</span> <span class="p">(</span><span class="nv">$data</span> <span class="o">=</span> <span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">apc</span><span class="o">-></span><span class="na">get</span><span class="p">(</span><span class="s1">'my_cache'</span><span class="p">))</span>
        <span class="p">{</span>
                <span class="c1">// do things.</span>
        <span class="p">}</span>
<span class="p">}</span>
</pre>

</div>

</div>

</dd>

</dl>

<dl class="method">

<dt id="CI_Cache::get"><tt class="descname">get</tt><big>(</big>_$id_<big>)</big>[¶](#CI_Cache::get "Permalink to this definition")</dt>

<dd>

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"></colgroup>

<tbody valign="top">

<tr class="field-odd field">

<th class="field-name">Parameters:</th>

<td class="field-body">

*   **$id** (_string_) – Cache item name

</td>

</tr>

<tr class="field-even field">

<th class="field-name">Returns:</th>

<td class="field-body">

Item value or FALSE if not found

</td>

</tr>

<tr class="field-odd field">

<th class="field-name">Return type:</th>

<td class="field-body">

mixed

</td>

</tr>

</tbody>

</table>

This method will attempt to fetch an item from the cache store. If the item does not exist, the method will return FALSE.

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nv">$foo</span> <span class="o">=</span> <span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">get</span><span class="p">(</span><span class="s1">'my_cached_item'</span><span class="p">);</span>
</pre>

</div>

</div>

</dd>

</dl>

<dl class="method">

<dt id="CI_Cache::save"><tt class="descname">save</tt><big>(</big>_$id_, _$data_<span class="optional">[</span>, _$ttl = 60_<span class="optional">[</span>, _$raw = FALSE_<span class="optional">]</span><span class="optional">]</span><big>)</big>[¶](#CI_Cache::save "Permalink to this definition")</dt>

<dd>

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"></colgroup>

<tbody valign="top">

<tr class="field-odd field">

<th class="field-name">Parameters:</th>

<td class="field-body">

*   **$id** (_string_) – Cache item name
*   **$data** (_mixed_) – the data to save
*   **$ttl** (_int_) – Time To Live, in seconds (default 60)
*   **$raw** (_bool_) – Whether to store the raw value

</td>

</tr>

<tr class="field-even field">

<th class="field-name">Returns:</th>

<td class="field-body">

TRUE on success, FALSE on failure

</td>

</tr>

<tr class="field-odd field">

<th class="field-name">Return type:</th>

<td class="field-body">

string

</td>

</tr>

</tbody>

</table>

This method will save an item to the cache store. If saving fails, the method will return FALSE.

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">save</span><span class="p">(</span><span class="s1">'cache_item_id'</span><span class="p">,</span> <span class="s1">'data_to_cache'</span><span class="p">);</span>
</pre>

</div>

</div>

<div class="admonition note">

Note

The <tt class="docutils literal"><span class="pre">$raw</span></tt> parameter is only utilized by APC and Memcache, in order to allow usage of <tt class="docutils literal"><span class="pre">increment()</span></tt> and <tt class="docutils literal"><span class="pre">decrement()</span></tt>.

</div>

</dd>

</dl>

<dl class="method">

<dt id="CI_Cache::delete"><tt class="descname">delete</tt><big>(</big>_$id_<big>)</big>[¶](#CI_Cache::delete "Permalink to this definition")</dt>

<dd>

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"></colgroup>

<tbody valign="top">

<tr class="field-odd field">

<th class="field-name">Parameters:</th>

<td class="field-body">

*   **$id** (_string_) – name of cached item

</td>

</tr>

<tr class="field-even field">

<th class="field-name">Returns:</th>

<td class="field-body">

TRUE on success, FALSE on failure

</td>

</tr>

<tr class="field-odd field">

<th class="field-name">Return type:</th>

<td class="field-body">

bool

</td>

</tr>

</tbody>

</table>

This method will delete a specific item from the cache store. If item deletion fails, the method will return FALSE.

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">delete</span><span class="p">(</span><span class="s1">'cache_item_id'</span><span class="p">);</span>
</pre>

</div>

</div>

</dd>

</dl>

<dl class="method">

<dt id="CI_Cache::increment"><tt class="descname">increment</tt><big>(</big>_$id_<span class="optional">[</span>, _$offset = 1_<span class="optional">]</span><big>)</big>[¶](#CI_Cache::increment "Permalink to this definition")</dt>

<dd>

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"></colgroup>

<tbody valign="top">

<tr class="field-odd field">

<th class="field-name">Parameters:</th>

<td class="field-body">

*   **$id** (_string_) – Cache ID
*   **$offset** (_int_) – Step/value to add

</td>

</tr>

<tr class="field-even field">

<th class="field-name">Returns:</th>

<td class="field-body">

New value on success, FALSE on failure

</td>

</tr>

<tr class="field-odd field">

<th class="field-name">Return type:</th>

<td class="field-body">

mixed

</td>

</tr>

</tbody>

</table>

Performs atomic incrementation of a raw stored value.

<div class="highlight-ci">

<div class="highlight">

<pre><span class="c1">// 'iterator' has a value of 2</span>

<span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">increment</span><span class="p">(</span><span class="s1">'iterator'</span><span class="p">);</span> <span class="c1">// 'iterator' is now 3</span>

<span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">increment</span><span class="p">(</span><span class="s1">'iterator'</span><span class="p">,</span> <span class="mi">3</span><span class="p">);</span> <span class="c1">// 'iterator' is now 6</span>
</pre>

</div>

</div>

</dd>

</dl>

<dl class="method">

<dt id="CI_Cache::decrement"><tt class="descname">decrement</tt><big>(</big>_$id_<span class="optional">[</span>, _$offset = 1_<span class="optional">]</span><big>)</big>[¶](#CI_Cache::decrement "Permalink to this definition")</dt>

<dd>

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"></colgroup>

<tbody valign="top">

<tr class="field-odd field">

<th class="field-name">Parameters:</th>

<td class="field-body">

*   **$id** (_string_) – Cache ID
*   **$offset** (_int_) – Step/value to reduce by

</td>

</tr>

<tr class="field-even field">

<th class="field-name">Returns:</th>

<td class="field-body">

New value on success, FALSE on failure

</td>

</tr>

<tr class="field-odd field">

<th class="field-name">Return type:</th>

<td class="field-body">

mixed

</td>

</tr>

</tbody>

</table>

Performs atomic decrementation of a raw stored value.

<div class="highlight-ci">

<div class="highlight">

<pre><span class="c1">// 'iterator' has a value of 6</span>

<span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">decrement</span><span class="p">(</span><span class="s1">'iterator'</span><span class="p">);</span> <span class="c1">// 'iterator' is now 5</span>

<span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">decrement</span><span class="p">(</span><span class="s1">'iterator'</span><span class="p">,</span> <span class="mi">2</span><span class="p">);</span> <span class="c1">// 'iterator' is now 3</span>
</pre>

</div>

</div>

</dd>

</dl>

<dl class="method">

<dt id="CI_Cache::clean"><tt class="descname">clean</tt><big>(</big><big>)</big>[¶](#CI_Cache::clean "Permalink to this definition")</dt>

<dd>

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"></colgroup>

<tbody valign="top">

<tr class="field-odd field">

<th class="field-name">Returns:</th>

<td class="field-body">TRUE on success, FALSE on failure</td>

</tr>

<tr class="field-even field">

<th class="field-name">Return type:</th>

<td class="field-body">bool</td>

</tr>

</tbody>

</table>

This method will ‘clean’ the entire cache. If the deletion of the cache files fails, the method will return FALSE.

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">clean</span><span class="p">();</span>
</pre>

</div>

</div>

</dd>

</dl>

<dl class="method">

<dt id="CI_Cache::cache_info"><tt class="descname">cache_info</tt><big>(</big><big>)</big>[¶](#CI_Cache::cache_info "Permalink to this definition")</dt>

<dd>

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"></colgroup>

<tbody valign="top">

<tr class="field-odd field">

<th class="field-name">Returns:</th>

<td class="field-body">Information on the entire cache database</td>

</tr>

<tr class="field-even field">

<th class="field-name">Return type:</th>

<td class="field-body">mixed</td>

</tr>

</tbody>

</table>

This method will return information on the entire cache.

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nb">var_dump</span><span class="p">(</span><span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">cache_info</span><span class="p">());</span>
</pre>

</div>

</div>

<div class="admonition note">

Note

The information returned and the structure of the data is dependent on which adapter is being used.

</div>

</dd>

</dl>

<dl class="method">

<dt id="CI_Cache::get_metadata"><tt class="descname">get_metadata</tt><big>(</big>_$id_<big>)</big>[¶](#CI_Cache::get_metadata "Permalink to this definition")</dt>

<dd>

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"></colgroup>

<tbody valign="top">

<tr class="field-odd field">

<th class="field-name">Parameters:</th>

<td class="field-body">

*   **$id** (_string_) – Cache item name

</td>

</tr>

<tr class="field-even field">

<th class="field-name">Returns:</th>

<td class="field-body">

Metadata for the cached item

</td>

</tr>

<tr class="field-odd field">

<th class="field-name">Return type:</th>

<td class="field-body">

mixed

</td>

</tr>

</tbody>

</table>

This method will return detailed information on a specific item in the cache.

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nb">var_dump</span><span class="p">(</span><span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">get_metadata</span><span class="p">(</span><span class="s1">'my_cached_item'</span><span class="p">));</span>
</pre>

</div>

</div>

<div class="admonition note">

Note

The information returned and the structure of the data is dependent on which adapter is being used.

</div>

</dd>

</dl>

</dd>

</dl>

</div>

<div class="section" id="drivers">

## [Drivers](#id3)[¶](#drivers "Permalink to this headline")

<div class="section" id="alternative-php-cache-apc-caching">

### [Alternative PHP Cache (APC) Caching](#id4)[¶](#alternative-php-cache-apc-caching "Permalink to this headline")

All of the methods listed above can be accessed without passing a specific adapter to the driver loader as follows:

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nv">$this</span><span class="o">-></span><span class="na">load</span><span class="o">-></span><span class="na">driver</span><span class="p">(</span><span class="s1">'cache'</span><span class="p">);</span>
<span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">apc</span><span class="o">-></span><span class="na">save</span><span class="p">(</span><span class="s1">'foo'</span><span class="p">,</span> <span class="s1">'bar'</span><span class="p">,</span> <span class="mi">10</span><span class="p">);</span>
</pre>

</div>

</div>

For more information on APC, please see [http://php.net/apc](http://php.net/apc).

</div>

<div class="section" id="file-based-caching">

### [File-based Caching](#id5)[¶](#file-based-caching "Permalink to this headline")

Unlike caching from the Output Class, the driver file-based caching allows for pieces of view files to be cached. Use this with care, and make sure to benchmark your application, as a point can come where disk I/O will negate positive gains by caching.

All of the methods listed above can be accessed without passing a specific adapter to the driver loader as follows:

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nv">$this</span><span class="o">-></span><span class="na">load</span><span class="o">-></span><span class="na">driver</span><span class="p">(</span><span class="s1">'cache'</span><span class="p">);</span>
<span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">file</span><span class="o">-></span><span class="na">save</span><span class="p">(</span><span class="s1">'foo'</span><span class="p">,</span> <span class="s1">'bar'</span><span class="p">,</span> <span class="mi">10</span><span class="p">);</span>
</pre>

</div>

</div>

</div>

<div class="section" id="memcached-caching">

### [Memcached Caching](#id6)[¶](#memcached-caching "Permalink to this headline")

Multiple Memcached servers can be specified in the memcached.php configuration file, located in the _application/config/* directory.

All of the methods listed above can be accessed without passing a specific adapter to the driver loader as follows:

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nv">$this</span><span class="o">-></span><span class="na">load</span><span class="o">-></span><span class="na">driver</span><span class="p">(</span><span class="s1">'cache'</span><span class="p">);</span>
<span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">memcached</span><span class="o">-></span><span class="na">save</span><span class="p">(</span><span class="s1">'foo'</span><span class="p">,</span> <span class="s1">'bar'</span><span class="p">,</span> <span class="mi">10</span><span class="p">);</span>
</pre>

</div>

</div>

For more information on Memcached, please see [http://php.net/memcached](http://php.net/memcached).

</div>

<div class="section" id="wincache-caching">

### [WinCache Caching](#id7)[¶](#wincache-caching "Permalink to this headline")

Under Windows, you can also utilize the WinCache driver.

All of the methods listed above can be accessed without passing a specific adapter to the driver loader as follows:

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nv">$this</span><span class="o">-></span><span class="na">load</span><span class="o">-></span><span class="na">driver</span><span class="p">(</span><span class="s1">'cache'</span><span class="p">);</span>
<span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">wincache</span><span class="o">-></span><span class="na">save</span><span class="p">(</span><span class="s1">'foo'</span><span class="p">,</span> <span class="s1">'bar'</span><span class="p">,</span> <span class="mi">10</span><span class="p">);</span>
</pre>

</div>

</div>

For more information on WinCache, please see [http://php.net/wincache](http://php.net/wincache).

</div>

<div class="section" id="redis-caching">

### [Redis Caching](#id8)[¶](#redis-caching "Permalink to this headline")

Redis is an in-memory key-value store which can operate in LRU cache mode. To use it, you need [Redis server and phpredis PHP extension](https://github.com/phpredis/phpredis).

Config options to connect to redis server must be stored in the application/config/redis.php file. Available options are:

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nv">$config</span><span class="p">[</span><span class="s1">'socket_type'</span><span class="p">]</span> <span class="o">=</span> <span class="s1">'tcp'</span><span class="p">;</span> <span class="c1">//`tcp` or `unix`</span>
<span class="nv">$config</span><span class="p">[</span><span class="s1">'socket'</span><span class="p">]</span> <span class="o">=</span> <span class="s1">'/var/run/redis.sock'</span><span class="p">;</span> <span class="c1">// in case of `unix` socket type</span>
<span class="nv">$config</span><span class="p">[</span><span class="s1">'host'</span><span class="p">]</span> <span class="o">=</span> <span class="s1">'127.0.0.1'</span><span class="p">;</span>
<span class="nv">$config</span><span class="p">[</span><span class="s1">'password'</span><span class="p">]</span> <span class="o">=</span> <span class="k">NULL</span><span class="p">;</span>
<span class="nv">$config</span><span class="p">[</span><span class="s1">'port'</span><span class="p">]</span> <span class="o">=</span> <span class="mi">6379</span><span class="p">;</span>
<span class="nv">$config</span><span class="p">[</span><span class="s1">'timeout'</span><span class="p">]</span> <span class="o">=</span> <span class="mi">0</span><span class="p">;</span>
</pre>

</div>

</div>

All of the methods listed above can be accessed without passing a specific adapter to the driver loader as follows:

<div class="highlight-ci">

<div class="highlight">

<pre><span class="nv">$this</span><span class="o">-></span><span class="na">load</span><span class="o">-></span><span class="na">driver</span><span class="p">(</span><span class="s1">'cache'</span><span class="p">);</span>
<span class="nv">$this</span><span class="o">-></span><span class="na">cache</span><span class="o">-></span><span class="na">redis</span><span class="o">-></span><span class="na">save</span><span class="p">(</span><span class="s1">'foo'</span><span class="p">,</span> <span class="s1">'bar'</span><span class="p">,</span> <span class="mi">10</span><span class="p">);</span>
</pre>

</div>

</div>

For more information on Redis, please see [http://redis.io](http://redis.io).

</div>

<div class="section" id="dummy-cache">

### [Dummy Cache](#id9)[¶](#dummy-cache "Permalink to this headline")

This is a caching backend that will always ‘miss.’ It stores no data, but lets you keep your caching code in place in environments that don’t support your chosen cache.

</div>

</div>

</div>
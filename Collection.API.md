<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Collection</h1>
<section>
<header>
<h2>
Collection
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Collection"><span class="type-signature"></span>new Collection<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>A bare minimum set of utilities for working with collections</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/any-code/javascript-collection-paraphernalia/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/any-code/javascript-collection-paraphernalia/blob/master/index.js#L15">lineno 15</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="each"><span class="type-signature"></span>each<span class="signature">(collection, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Iterate over each element in a collection.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>collection</code></td>
<td class="type">
<span class="param-type">object</span>
|
<span class="param-type">array</span>
</td>
<td class="description last"><p>The collection to iterate over can be either an array or an object</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">callback(index, element)</span>
</td>
<td class="description last"><p>is executed for each element in the collection</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/any-code/javascript-collection-paraphernalia/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/any-code/javascript-collection-paraphernalia/blob/master/index.js#L25">lineno 25</a>
</li>
</ul></dd>
<dt class="tag-tutorial">Tutorials:</dt>
<dd class="tag-tutorial">
<ul>
<li><em class="disabled">Tutorial: collection.each</em></li>
</ul>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="filter"><span class="type-signature"></span>filter<span class="signature">(collection, callback, <span class="optional">empty</span>)</span><span class="type-signature"> &rarr; {object|array}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return a new collection being a filtered subset of elements from a collection</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Argument</th>
<th>Default</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>collection</code></td>
<td class="type">
<span class="param-type">object</span>
|
<span class="param-type">array</span>
</td>
<td class="attributes">
</td>
<td class="default">
</td>
<td class="description last"><p>The collection to iterate over can be either an array or an object</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">callback(element)</span>
</td>
<td class="attributes">
</td>
<td class="default">
</td>
<td class="description last"><p>Predicate callback is executed for each element in the collection and must
return true if the element will be included in the filter</p></td>
</tr>
<tr>
<td class="name"><code>empty</code></td>
<td class="type">
<span class="param-type">Object</span>
|
<span class="param-type">Array</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
empty array
</td>
<td class="description last"><p>You can provide an empty array or object to be populated by the filter procedure. By
default the returned collection is an array however you can populate properties on an object by specifying an
object as the empty.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/any-code/javascript-collection-paraphernalia/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/any-code/javascript-collection-paraphernalia/blob/master/index.js#L43">lineno 43</a>
</li>
</ul></dd>
<dt class="tag-tutorial">Tutorials:</dt>
<dd class="tag-tutorial">
<ul>
<li><em class="disabled">Tutorial: collection.filter</em></li>
</ul>
</dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>collection</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">object</span>
|
<span class="param-type">array</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="find"><span class="type-signature"></span>find<span class="signature">(collection, callback)</span><span class="type-signature"> &rarr; {*|null}</span></h4>
</dt>
<dd>
<div class="description">
<p>Find the first item satisfied by predicate callback in the provided collection</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>collection</code></td>
<td class="type">
<span class="param-type">object</span>
|
<span class="param-type">array</span>
</td>
<td class="description last"><p>The collection to iterate over can be either an array or an object</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">callback(element)</span>
</td>
<td class="description last"><p>Predicate callback is executed for each element in the collection and must
return true if the element will be included in the filter</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/any-code/javascript-collection-paraphernalia/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/any-code/javascript-collection-paraphernalia/blob/master/index.js#L65">lineno 65</a>
</li>
</ul></dd>
<dt class="tag-tutorial">Tutorials:</dt>
<dd class="tag-tutorial">
<ul>
<li><em class="disabled">Tutorial: collection.find</em></li>
</ul>
</dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>returns the found element or null if no element wa found</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">*</span>
|
<span class="param-type">null</span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>
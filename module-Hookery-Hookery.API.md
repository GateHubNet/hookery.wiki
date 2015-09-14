<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: Hookery](#class-hookery)
  - [
Hookery~
Hookery
](#hookery~
hookery)
      - [new Hookery()](#new-hookery)
    - [Methods](#methods)
      - [from(source)](#fromsource)
      - [on(key, handler)](#onkey-handler)
      - [to(sink)](#tosink)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Hookery</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-Hookery.html">Hookery</a>~</span>
Hookery
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Hookery"><span class="type-signature"></span>new Hookery<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Hookery class</p>
<pre><code>var hook = new Hookery();</code></pre>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/hookery.js">hookery.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/hookery.js#L28">lineno 28</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="from"><span class="type-signature"></span>from<span class="signature">(source)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Subscribes hookery to messages from source</p>
<pre><code>hook.from(ampq.queue('bunnies').bindTo('bunnies'));</code></pre>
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
<td class="name"><code>source</code></td>
<td class="type">
<span class="param-type"><a href="Source.html">Source</a></span>
</td>
<td class="description last"><p>Message source</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/hookery.js">hookery.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/hookery.js#L57">lineno 57</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="on"><span class="type-signature"></span>on<span class="signature">(key, handler)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Subscribes for messages</p>
<pre><code>hook.on('some.{message}.key', function(msg, matchKey) {
console.log('Received message with key: ' + msg.key + ' and data:
' + msg.data);
console.log('You message embedded in key is: ' + matchKey.message);
});
hook.on('error', function(err) {
throw err;
});</code></pre>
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
<td class="name"><code>key</code></td>
<td class="type">
<span class="param-type">key</span>
</td>
<td class="description last"><p>Message keys to subscribe to or <code>error</code> to subscribe on
error events.</p>
<p>This parameter can be in fromat of <code>some.key.{match}</code></p></td>
</tr>
<tr>
<td class="name"><code>handler</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Event handler</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/hookery.js">hookery.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/hookery.js#L116">lineno 116</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="to"><span class="type-signature"></span>to<span class="signature">(sink)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Adds hookery message sink</p>
<pre><code>hook.to(rabbit.exchange('bunnies').durable().key('bunnies.*'));</code></pre>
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
<td class="name"><code>sink</code></td>
<td class="type">
<span class="param-type"><a href="Sink.html">Sink</a></span>
</td>
<td class="description last"><p>Message sink</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/hookery.js">hookery.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/hookery.js#L82">lineno 82</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>
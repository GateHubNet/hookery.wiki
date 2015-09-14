<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: AmpqSource](#class-ampqsource)
  - [
Hookery.Amqp~
AmpqSource
](#hookeryamqp~
ampqsource)
      - [new AmpqSource(amqp, name, options)](#new-ampqsourceamqp-name-options)
    - [Extends](#extends)
    - [Methods](#methods)
      - [ack()](#ack)
      - [durable()](#durable)
      - [onError()](#onerror)
      - [prefetch(count)](#prefetchcount)
      - [subscribe()](#subscribe)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: AmpqSource</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="Hookery.html">Hookery</a><a href="Amqp.html">.Amqp</a>~</span>
AmpqSource
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="AmpqSource"><span class="type-signature"></span>new AmpqSource<span class="signature">(amqp, name, <span class="optional">options</span>)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Ampq source</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Argument</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>amqp</code></td>
<td class="type">
<span class="param-type">Ampq</span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>Ampq instance</p></td>
</tr>
<tr>
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>Exchange name</p></td>
</tr>
<tr>
<td class="name"><code>options</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Ampq queue options</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js">backends/ampq.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js#L129">lineno 129</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Extends</h3>
<ul>
<li><a href="Source.html">Source</a></li>
</ul>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="ack"><span class="type-signature"></span>ack<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Marks rabbitmq exchange messages as persistant</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js">backends/ampq.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js#L207">lineno 207</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="durable"><span class="type-signature"></span>durable<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Prefetch messages from queue</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js">backends/ampq.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js#L199">lineno 199</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="onError"><span class="type-signature"></span>onError<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Function to be executed when error is triggered</p>
</div>
<dl class="details">
<dt class="inherited-from">Inherited From:</dt>
<dd class="inherited-from"><ul class="dummy"><li>
<a href="Source.html#onError">Source#onError</a>
</li></ul></dd>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/source.js">source.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/source.js#L34">lineno 34</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="prefetch"><span class="type-signature"></span>prefetch<span class="signature">(<span class="optional">count</span>)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Sets the number of messages to prefetch from rabbitmq queue</p>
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
<td class="name"><code>count</code></td>
<td class="type">
<span class="param-type">number</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
1
</td>
<td class="description last"><p>Number of messages to prefetch</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js">backends/ampq.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js#L216">lineno 216</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="subscribe"><span class="type-signature"></span>subscribe<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Subscribes source for messages</p>
</div>
<dl class="details">
<dt class="inherited-from">Inherited From:</dt>
<dd class="inherited-from"><ul class="dummy"><li>
<a href="Source.html#subscribe">Source#subscribe</a>
</li></ul></dd>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/source.js">source.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/source.js#L18">lineno 18</a>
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
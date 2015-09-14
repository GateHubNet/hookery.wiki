<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: Ampq](#class-ampq)
  - [
Hookery.Amqp~
Ampq
](#hookeryamqp~
ampq)
      - [new Ampq(config)](#new-ampqconfig)
    - [Methods](#methods)
      - [exchange(name, options) → {AmpqSink}](#exchangename-options-→-ampqsink)
      - [queue(name, options) → {AmpqSource}](#queuename-options-→-ampqsource)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Ampq</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="Hookery.html">Hookery</a><a href="Amqp.html">.Amqp</a>~</span>
Ampq
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Ampq"><span class="type-signature"></span>new Ampq<span class="signature">(config)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Ampq class constructor</p>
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
<td class="name"><code>config</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Ampq connection config
<a href="https://github.com/postwait/node-amqp#connection">options</a></p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js">backends/ampq.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js#L226">lineno 226</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="exchange"><span class="type-signature"></span>exchange<span class="signature">(name, <span class="optional">options</span>)</span><span class="type-signature"> &rarr; {AmpqSink}</span></h4>
</dt>
<dd>
<div class="description">
<p>Gets rabbitmq exchange object</p>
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
<td class="description last"><p>Exchange
<a href="https://github.com/postwait/node-amqp#connectionexchangename-options-opencallback">options</a></p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js">backends/ampq.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js#L252">lineno 252</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>sink object usable with hookery</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">AmpqSink</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="queue"><span class="type-signature"></span>queue<span class="signature">(name, <span class="optional">options</span>)</span><span class="type-signature"> &rarr; {AmpqSource}</span></h4>
</dt>
<dd>
<div class="description">
<p>Gets rabbitmq queue object</p>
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
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>Queue name</p></td>
</tr>
<tr>
<td class="name"><code>options</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Queue
<a href="https://github.com/postwait/node-amqp#connectionqueuename-options-opencallback">options</a></p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js">backends/ampq.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js#L263">lineno 263</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>source object usable with hookery</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">AmpqSource</span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>
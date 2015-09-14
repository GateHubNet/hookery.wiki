<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: AmpqSink](#class-ampqsink)
  - [
Hookery.Amqp~
AmpqSink
](#hookeryamqp~
ampqsink)
      - [new AmpqSink(amqp, name, options)](#new-ampqsinkamqp-name-options)
    - [Extends](#extends)
    - [Methods](#methods)
      - [ack()](#ack)
      - [durable()](#durable)
      - [isNew() → {boolean}](#isnew-→-boolean)
      - [isPublished() → {boolean}](#ispublished-→-boolean)
      - [persistent()](#persistent)
      - [reject(requeue)](#rejectrequeue)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: AmpqSink</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="Hookery.html">Hookery</a><a href="Amqp.html">.Amqp</a>~</span>
AmpqSink
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="AmpqSink"><span class="type-signature"></span>new AmpqSink<span class="signature">(amqp, name, <span class="optional">options</span>)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Ampq sink</p>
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
<td class="description last"><p>Ampq exchange options</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js">backends/ampq.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js#L51">lineno 51</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Extends</h3>
<ul>
<li><a href="Message.html">Message</a></li>
</ul>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="ack"><span class="type-signature"></span>ack<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Acknowledges message</p>
</div>
<dl class="details">
<dt class="inherited-from">Inherited From:</dt>
<dd class="inherited-from"><ul class="dummy"><li>
<a href="Message.html#ack">Message#ack</a>
</li></ul></dd>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/message.js">message.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/message.js#L42">lineno 42</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="durable"><span class="type-signature"></span>durable<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Marks rabbitmq exchange as durable</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js">backends/ampq.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js#L108">lineno 108</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="isNew"><span class="type-signature"></span>isNew<span class="signature">()</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Check whether message is new (not sent)</p>
</div>
<dl class="details">
<dt class="inherited-from">Inherited From:</dt>
<dd class="inherited-from"><ul class="dummy"><li>
<a href="Message.html#isNew">Message#isNew</a>
</li></ul></dd>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/message.js">message.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/message.js#L27">lineno 27</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Whether message is new</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="isPublished"><span class="type-signature"></span>isPublished<span class="signature">()</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Checks whether message was already sent</p>
</div>
<dl class="details">
<dt class="inherited-from">Inherited From:</dt>
<dd class="inherited-from"><ul class="dummy"><li>
<a href="Message.html#isPublished">Message#isPublished</a>
</li></ul></dd>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/message.js">message.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/message.js#L35">lineno 35</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Whether message is sent</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="persistent"><span class="type-signature"></span>persistent<span class="signature">()</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/GateHubNet/hookery/blob/master/backends/ampq.js#L116">lineno 116</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="reject"><span class="type-signature"></span>reject<span class="signature">(requeue)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Rejects message and puts is back on the queue for processing if requeue is
true</p>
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
<td class="name"><code>requeue</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"><p>Whether to requeue message</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="inherited-from">Inherited From:</dt>
<dd class="inherited-from"><ul class="dummy"><li>
<a href="Message.html#reject">Message#reject</a>
</li></ul></dd>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/message.js">message.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/message.js#L51">lineno 51</a>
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
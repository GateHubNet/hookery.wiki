<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: Message](#class-message)
  - [
Message
](#message)
      - [new Message(key, data)](#new-messagekey-data)
    - [Methods](#methods)
      - [ack()](#ack)
      - [isNew() → {boolean}](#isnew-→-boolean)
      - [isPublished() → {boolean}](#ispublished-→-boolean)
      - [reject(requeue)](#rejectrequeue)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Message</h1>
<section>
<header>
<h2>
Message
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Message"><span class="type-signature"></span>new Message<span class="signature">(key, data)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Message</p>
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
<span class="param-type">string</span>
</td>
<td class="description last"><p>Message routing key</p></td>
</tr>
<tr>
<td class="name"><code>data</code></td>
<td class="type">
<span class="param-type">Object</span>
|
<span class="param-type">String</span>
|
<span class="param-type">Number</span>
</td>
<td class="description last"><p>Message data</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/message.js">message.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/message.js#L14">lineno 14</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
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
<h4 class="name" id="isNew"><span class="type-signature"></span>isNew<span class="signature">()</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Check whether message is new (not sent)</p>
</div>
<dl class="details">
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
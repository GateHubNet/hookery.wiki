<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: Sink](#class-sink)
  - [
Sink
](#sink)
      - [new Sink()](#new-sink)
    - [Methods](#methods)
      - [key(key) → {Object}](#keykey-→-object)
      - [match(Message)](#matchmessage)
      - [onError()](#onerror)
      - [publish(Message) → {Promise}](#publishmessage-→-promise)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Sink</h1>
<section>
<header>
<h2>
Sink
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Sink"><span class="type-signature"></span>new Sink<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Message sink</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/sink.js">sink.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/sink.js#L13">lineno 13</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="key"><span class="type-signature"></span>key<span class="signature">(key)</span><span class="type-signature"> &rarr; {Object}</span></h4>
</dt>
<dd>
<div class="description">
<p>Sets the key that sink should match to send message</p>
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
<td class="description last"><p>Template to match</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/sink.js">sink.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/sink.js#L24">lineno 24</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Sink</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Object</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="match"><span class="type-signature"></span>match<span class="signature">(Message)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Match message with a sink</p>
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
<td class="name"><code>Message</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>instance</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/sink.js">sink.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/sink.js#L33">lineno 33</a>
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
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/sink.js">sink.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/sink.js#L49">lineno 49</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="publish"><span class="type-signature"></span>publish<span class="signature">(Message)</span><span class="type-signature"> &rarr; {Promise}</span></h4>
</dt>
<dd>
<div class="description">
<p>Publish message down the sink</p>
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
<td class="name"><code>Message</code></td>
<td class="type">
<span class="param-type"><a href="Message.html">Message</a></span>
</td>
<td class="description last"><p>to publish</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/GateHubNet/hookery/blob/master/sink.js">sink.js</a>
<span>, </span>
<a href="https://github.com/GateHubNet/hookery/blob/master/sink.js#L42">lineno 42</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Promise</span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>
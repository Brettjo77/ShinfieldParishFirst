---
layout: layouts/base.njk
title: "About us · Shinfield Parish First"
description: "Why Shinfield Parish First exists, what a parish council can achieve when its members work together rather than along party lines, and who is behind it."
permalink: /about/
cta: advocate
---
<section class="section">
<div class="wrap prose">
<p class="eyebrow">About us</p>
<h1>Why Shinfield Parish First?</h1>

Parish councils should be run by people who answer to the parish. We want a full team of capable local candidates on the ballot in May 2027, so residents have a real choice.

Shinfield Parish First is open to anyone who lives or works in the parish and shares our aims. We are not part of any national party and we do not tell our councillors how to vote. What links us is a commitment to put the parish first, to work together across the wards, and to give residents straight answers.

{% if site.ecRegistered %}We are registered with the Electoral Commission as a local party, only for Shinfield Parish Council elections.{% else %}We are registering as a local party with the Electoral Commission, only for Shinfield Parish Council elections.{% endif %} That is simply what lets independents share a name and emblem on the ballot paper.

## Teamwork, not party lines

It doesn't matter how you vote in borough or general elections. Parish work doesn't split along party lines: it's about getting things done for the people who live here. That needs a team with a real mix of ages, backgrounds and skills, where everyone brings something new and each person makes their own call on what's right for the parish.

</div>
</section>

<section class="section section-alt">
<div class="wrap prose">
<h2>What a parish council can do when people work together</h2>

Most of Shinfield Parish Council's current councillors were elected without a party label. Here is some of what the council and its committees have been working on. These are the council's decisions and the council's work, not ours. We show them because they show what a parish council can achieve when its members work together on projects rather than along party lines.

<ol class="record">
{%- for item in achievements | published %}
<li class="record-item">
<h3>{{ item.title }}</h3>
<p>{{ item.text }}</p>
<p class="record-status"><strong>Status:</strong> {{ item.statusText | ph | safe }}</p>
<p class="record-source">Source: {{ item.source }}. Last checked {{ item.lastChecked | longDate }}.{% if item.role %} {{ item.role }}{% endif %}</p>
</li>
{%- endfor %}
</ol>
<p class="small-note">These were decisions of Shinfield Parish Council and its committees. Current councillors are not part of Shinfield Parish First unless they say so, and nothing here means they support us. This site is not run by or connected with the parish council.</p>
</div>
</section>

<section class="section">
<div class="wrap prose">
<h2>Who started it</h2>

Shinfield Parish First was started by {{ site.founder.name }}, a long-time resident who joined the parish council in 2025 with no background in local government and now chairs its Facilities Committee.

<figure class="pull-quote">
<blockquote><p>“It's been rewarding, demanding and worthwhile.”</p></blockquote>
<figcaption>{{ site.founder.name }}, {{ site.founder.role }}</figcaption>
</figure>

<h2>Who else is involved</h2>
{%- set people = people | consented %}
{%- if people.length %}
<ul class="people">
{%- for person in people %}
<li class="person">{% if person.photo %}<img src="{{ person.photo }}" alt="" width="96" height="96">{% endif %}<h3>{{ person.name }}</h3><p class="person-ward">{{ person.ward }}</p><p>{{ person.line }}</p></li>
{%- endfor %}
</ul>
{%- else %}
<p>Steering group members, added after the launch meeting with their permission.</p>
{%- endif %}
</div>
</section>

---
layout: layouts/base.njk
title: "About us · Shinfield Parish Independents"
description: "Why Shinfield Parish Independents exists, what a parish council can achieve when its members work together rather than along party lines, and who is behind it."
permalink: /about/
cta: advocate
---
<section class="section">
<div class="wrap prose">
<p class="eyebrow">About us</p>
<h1>Why Shinfield Parish Independents?</h1>

Parish councils should be run by people who answer to the parish. We want a full team of capable local candidates on the ballot in May 2027, so residents have a real choice.

Shinfield Parish Independents is open to anyone who lives or works in the parish and shares our aims. We are not part of any national party and we do not tell our councillors how to vote. What links us is a commitment to put the parish first, to work together across the wards, and to give residents straight answers.

{% if site.ecRegistered %}We are registered with the Electoral Commission as a local party, only for Shinfield Parish Council elections.{% else %}We are registering as a local party with the Electoral Commission, only for Shinfield Parish Council elections.{% endif %} That is simply what lets independents share a name and emblem on the ballot paper.

## Teamwork, not party lines

It doesn't matter how you vote in borough or general elections. Parish work doesn't split along party lines: it's about getting things done for the people who live here. That needs a team with a real mix of ages, backgrounds and skills, where everyone brings something new and each person makes their own call on what's right for the parish.

</div>
</section>

<section class="section section-alt" aria-labelledby="statement">
<div class="wrap prose">
<h2 id="statement">Our founding statement</h2>

**Local people, local decisions, no party whip.**

Shinfield Parish Council looks after the things residents use every day: sports pitches and pavilions, play areas, open spaces, allotments, community buildings, and the parish's voice on planning. It spends about {{ site.figures.precept }} a year, paid by every household through council tax.

None of that is left or right. A floodlit padel court, a safe cycling trail for children or a long lease that secures a sports site does not belong to any national party. We believe parish decisions should be made by residents answering to residents, not to a party line set somewhere else. We are not against any party. We are for Shinfield parish.

We stand for the parish council only. We will not stand for the borough council or Parliament.

We deliberately don't publish a long list of policy positions, because a free vote means each councillor makes up their own mind. Our manifesto will set out a few shared priorities, taken from what residents tell us in our survey.

## How we are run

Our draft rules will be agreed at our founding meeting. They say:

- **Membership is free** and open to anyone who lives, works or studies in the parish and supports the founding statement. Members can't belong to another registered party.
- **A committee of 4 to 10 members** runs the group, including a Chair, Secretary and Treasurer, all elected each year at an annual general meeting that every member can attend.
- **No whip.** Nobody in the group, no rule and no meeting can tell a councillor how to vote. Councillors follow the parish council's Code of Conduct, which always comes first.
- **Candidates are chosen fairly.** Members apply, a panel of at least three committee members talks with them, and the committee approves candidates by majority.
- **Open money.** Our money is held in a bank account in the group's name, and every payment needs two unrelated signatories. We will publish where larger donations come from, and we won't take money from any national party.
- **Unpaid.** Nobody is paid. Reasonable expenses are repaid against receipts.

</div>
</section>

<section class="section" aria-labelledby="questions">
<div class="wrap prose">
<h2 id="questions">Questions people ask</h2>
<div class="faq">
<details>
<summary>Aren't you just another party?</summary>
<p>No. We're not linked to any national party, and there is no whip. The law only lets a group of candidates share a name and emblem on the ballot paper if the group registers with the Electoral Commission as a party. So {% if site.ecRegistered %}we have registered{% else %}we are registering{% endif %}, but only for Shinfield Parish Council elections. It's paperwork, not politics.</p>
</details>
<details>
<summary>Will someone tell your councillors how to vote?</summary>
<p>No. Every councillor elected for Shinfield Parish Independents votes the way they think is right for the parish. We share a name and three simple principles, not a party line.</p>
</details>
<details>
<summary>Are you against the political parties?</summary>
<p>No. We're not here to oppose anyone. People from any party can make good parish councillors. We just think the parish council works best with a strong independent voice, and that no single party should run it.</p>
</details>
<details>
<summary>Do I have to give up my own politics to join or help?</summary>
<p>No. How you vote in borough or general elections is your business, and we'll never ask.</p>
</details>
<details>
<summary>Are you part of the parish council?</summary>
<p>No. We're a separate, independent group of residents. If you're looking for Shinfield Parish Council itself, see our <a href="/contact/">contact page</a> for where to find it.</p>
</details>
<details>
<summary>What can a parish councillor actually change?</summary>
<p>More than most people think, and less than some promise. Read <a href="/what-a-councillor-does/">what a parish councillor does</a>, including what the parish council can't do.</p>
</details>
<details>
<summary>How do I vote for you?</summary>
<p>On {{ site.electionDateText }}, look for Shinfield Parish Independents next to candidates' names on your ballot paper{% if not site.ecRegistered %}, once our registration is confirmed{% endif %}.</p>
</details>
</div>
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
<p class="small-note">These were decisions of Shinfield Parish Council and its committees. Current councillors are not part of Shinfield Parish Independents unless they say so, and nothing here means they support us. This site is not run by or connected with the parish council.</p>
</div>
</section>

<section class="section">
<div class="wrap prose">
<h2>Who started it</h2>

Shinfield Parish Independents was started by {{ site.founder.name }}, a long-time resident who joined the parish council in 2025 with no background in local government and now chairs its Facilities Committee.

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

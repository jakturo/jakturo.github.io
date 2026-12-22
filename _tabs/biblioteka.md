---
layout: page
title: Baza wiedzy
icon: fas fa-book-open
order: 3
permalink: /library/
---


<p>Moja autorska baza wiedzy. <br>Korzystasz? [☕ Postaw mi kawę](https://buycoffee.to/psychologodniechcenia)</p>



{% assign groups = site.library | group_by: "category" | sort: "name" %}

{% for group in groups %}

<h2>{{ group.name }}</h2>

{% assign articles = group.items | sort: "title" %}

{% for article in articles %}
<div class="mb-3">
<a href="{{ article.url | relative_url }}">{{ article.title }}</a>
<p class="text-muted">{{ article.description }}</p>
</div>
{% endfor %}

{% endfor %}
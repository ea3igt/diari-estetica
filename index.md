---
layout: default
title: Inici
---

<header class="entrada-capcalera">
  <p class="entrada-tema">ERAM · Universitat de Girona · 2026-27</p>
  <h1>Diari creatiu-reflexiu</h1>
  <p class="entrada-subtitol">Estètica i Teoria de l'Art</p>
</header>

Aquest diari recull, sessió a sessió, el meu recorregut per l'assignatura: els apunts presos a classe, els conceptes que he volgut aprofundir, les obres amb què els he relacionat i el que n'he pensat.
{: .en-una-frase}

Com he fet el diari i com hi he fet servir la IA: [Metodologia]({{ '/metodologia/' | relative_url }}).

Els meus projectes i les persones que hi surten: [Projectes i persones]({{ '/projectes/' | relative_url }}).

Textos de referència del diari: [Bibliografia]({{ '/bibliografia/' | relative_url }}).

## Entrades i informes

Cada sessió de classe és una entrada del diari. Quan un tema m'ha portat a estudiar-lo més a fons, l'informe complet hi apareix al costat com a annex.

El treball a classe, els exemples que hem visionat, les converses creuades i les preguntes de la professora m'han portat sovint a connexions amb conceptes previs o amb projectes actuals. Aquestes connexions m'han fet explorar camins que m'han semblat interessants. A cada tema he decidit aprofundir en determinats aspectes que, per una raó o una altra, em cridaven l'atenció i enriquien i eixamplaven el meu coneixement artístic. Els annexos són aquests aprofundiments; si es té poc temps, la síntesi i la reflexió personal de cada entrada en recullen l'essencial.

{% assign entrades = site.pages | where: "layout", "entrada" | where: "tipus", "classe" | sort: "date" %}
{% assign annexos = site.pages | where: "tipus", "annex" | sort: "tema" %}
{% capture temes_amb_entrada %}{% for e in entrades %}|{{ e.tema }}|{% endfor %}{% endcapture %}
<div class="index-temes">
<table class="taula-temes">
<thead>
<tr><th class="col-tema">Tema</th><th>Entrada</th><th>Annex</th></tr>
</thead>
<tbody>
{% for e in entrades %}
{% assign anx = annexos | where: "tema", e.tema | sort: "title" %}
<tr>
{% assign t = site.data.temes | where: "num", e.tema | first %}
<td class="col-tema"><span class="num-tema">{% if t.etiqueta %}{{ t.etiqueta }}{% else %}{{ e.tema | prepend: "0" | slice: -2, 2 }}{% endif %}</span>{% if t %}<span class="titol-tema">{% if t.moodle %}<a href="{{ t.moodle }}" target="_blank" rel="noopener" title="Diapositives de la professora al Moodle (cal accés al curs)">{{ t.titol }}</a>{% else %}{{ t.titol }}{% endif %}</span>{% endif %}</td>
<td class="col-entrada"><a href="{{ e.url | relative_url }}">{{ e.title }}</a><span class="meta">{{ e.date | date: "%d/%m/%Y" }}</span></td>
<td class="col-annex">{% if anx.size > 0 %}{% for a in anx %}{% assign parts = a.title | split: " · " %}<span class="etiqueta-annex">{{ parts.first }}</span><a href="{{ a.url | relative_url }}">{{ parts.last }}</a>{% endfor %}{% else %}<span class="sense-annex">—</span>{% endif %}</td>
</tr>
{% endfor %}
{% for a in annexos %}{% capture clau %}|{{ a.tema }}|{% endcapture %}{% unless temes_amb_entrada contains clau %}{% assign parts = a.title | split: " · " %}{% assign t = site.data.temes | where: "num", a.tema | first %}
<tr>
<td class="col-tema"><span class="num-tema">{% if t.etiqueta %}{{ t.etiqueta }}{% else %}{{ a.tema | prepend: "0" | slice: -2, 2 }}{% endif %}</span>{% if t %}<span class="titol-tema">{% if t.moodle %}<a href="{{ t.moodle }}" target="_blank" rel="noopener" title="Diapositives de la professora al Moodle (cal accés al curs)">{{ t.titol }}</a>{% else %}{{ t.titol }}{% endif %}</span>{% endif %}</td>
<td class="col-entrada"><span class="sense-annex">—</span></td>
<td class="col-annex"><span class="etiqueta-annex">{{ parts.first }}</span><a href="{{ a.url | relative_url }}">{{ parts.last }}</a></td>
</tr>
{% endunless %}{% endfor %}
</tbody>
</table>
</div>

## Síntesi

Per tancar el diari: [Què ha canviat en la meva manera de mirar]({{ '/entrades/2026-12-16-sintesi/' | relative_url }}).


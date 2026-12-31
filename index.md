---
layout: default
title: "Awesome Online Tools — Free Community Tools Directory"
description: "Browse 100+ free online tools submitted by their makers — calculators, image, PDF, developer and finance tools. Free to use, free to submit your tool."
---

<div class="toolbar">
  <input id="toolSearch" class="search" type="search" placeholder="🔍 Search {{ site.data.tools | size }} tools… try 'pdf', 'calculator', 'json'" aria-label="Search tools">
  <div class="chips">
  {% assign categories = site.data.tools | group_by: "category" %}
  {% for group in categories %}<a class="chip" href="/category/{{ group.name | slugify }}/">{{ group.name }}</a> {% endfor %}
  </div>
</div>

<h2>What is Awesome Online Tools?</h2>
<p style="color:var(--muted);max-width:760px"><strong>Awesome Online Tools is a free community directory of online tools submitted by their makers.</strong> Every listing is reviewed live before it appears, works right in your browser, and is free or freemium with no signup needed to browse. In short: find a calculator, image, PDF, developer or finance tool below, click through, and use it instantly. Learn more <a href="/about/">about the directory</a>, read the <a href="/terms/">listing terms</a>, or <a href="/contact/">contact us</a>.</p>

<p style="color:var(--muted);max-width:760px">Welcome to <strong>Awesome Online Tools</strong> — a community directory of free online tools submitted by their makers. Every tool below was submitted by its creator, reviewed live before listing, and works right in your browser — free or freemium, no signup needed to browse. Built a tool yourself? <a href="https://github.com/utilzyhubtools/awesome-online-tools">Submit it free</a> and get listed here with a dofollow link.</p>

{% for group in categories %}
<section class="cat" id="{{ group.name | slugify }}">
  <h2>{{ group.name }} <span class="count">· {{ group.items | size }} tools</span></h2>
  <div class="grid">
  {% for tool in group.items %}
    {% assign domain = tool.url | remove: "https://" | remove: "http://" | split: "/" | first %}
    <div class="tool{% if tool.featured %} featured{% endif %}">
      <!-- Plain link, no rel attribute = dofollow on this GitHub Pages site.
           Do NOT add rel="nofollow" or rel="sponsored" here for free listings. -->
      <div class="tool-head">
        <img src="https://www.google.com/s2/favicons?domain={{ domain }}&sz=64" alt="{{ tool.name }} icon" width="22" height="22" loading="lazy">
        <a class="tool-name" href="{{ tool.url }}">{{ tool.name }}</a>
      </div>
      <p>{{ tool.description }}</p>
      <div class="meta">
        {% if tool.featured %}<span class="badge">⭐ Featured</span>{% endif %}
        <span class="price">{{ tool.pricing }}</span>
        <a class="visit" href="{{ tool.url }}">Visit →</a>
      </div>
    </div>
  {% endfor %}
  </div>
</section>
{% endfor %}

<div id="noResults" class="noresults">No tools match your search. Try another keyword — or <a href="https://github.com/utilzyhubtools/awesome-online-tools/issues/new/choose">submit it</a> if it should be here.</div>

<section class="cat" id="how-it-works">
  <h2>How listing your tool works</h2>
  <ol>
    <li>Submit your tool free on GitHub — one pull request or one issue form.</li>
    <li>We review it live: the tool must work instantly in the browser, with an honest description and pricing.</li>
    <li>Once merged, your tool appears on this website with a dofollow link and in the GitHub README.</li>
  </ol>
  <table>
    <thead><tr><th>Category</th><th>Tools listed</th></tr></thead>
    <tbody>
    {% for group in categories %}<tr><td><a href="/category/{{ group.name | slugify }}/">{{ group.name }}</a></td><td>{{ group.items | size }}</td></tr>
    {% endfor %}</tbody>
  </table>
</section>

<section class="cat" id="faq">
  <h2>Frequently Asked Questions</h2>
  <h3>Is it really free to list my tool?</h3>
  <p>Yes. Submitting a tool costs nothing — no submission fee, no badge and no reciprocal link required. Listings are reviewed for quality and must be live, working tools.</p>
  <h3>Do I get a dofollow backlink?</h3>
  <p>Yes, on this website your listing uses a standard dofollow link. In the GitHub README the same listing appears for discovery, but GitHub itself sets README links to nofollow — that is GitHub's policy for every repository.</p>
  <h3>How do I submit a tool?</h3>
  <p>Open a pull request on GitHub adding one entry to the data file, or use the "Submit a tool" issue form. Once your submission is reviewed and merged, your tool appears on this website and in the README automatically.</p>
</section>
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    { "@type": "Question", "name": "Is it really free to list my tool?", "acceptedAnswer": { "@type": "Answer", "text": "Yes. Submitting a tool costs nothing — no submission fee, no badge and no reciprocal link required. Listings are reviewed for quality and must be live, working tools." } },
    { "@type": "Question", "name": "Do I get a dofollow backlink?", "acceptedAnswer": { "@type": "Answer", "text": "Yes, on this website your listing uses a standard dofollow link. In the GitHub README the same listing appears for discovery, but GitHub itself sets README links to nofollow — that is GitHub's policy for every repository." } },
    { "@type": "Question", "name": "How do I submit a tool?", "acceptedAnswer": { "@type": "Answer", "text": "Open a pull request on GitHub adding one entry to the data file, or use the Submit a tool issue form. Once your submission is reviewed and merged, your tool appears on this website and in the README automatically." } }
  ]
}
</script>

<div class="cta">
  <h2>Add your tool — free 🚀</h2>
  <p>Open a pull request on GitHub adding <strong>one entry</strong> to the data file (see CONTRIBUTING.md in the repo), or use the "Submit a tool" form. Once merged, your tool appears:</p>
  <ul>
    <li>In the GitHub README — great for discovery (GitHub sets those links to nofollow, that is GitHub's policy)</li>
    <li><strong>On this website — with a standard dofollow link</strong></li>
  </ul>
  <a class="btn ghost" href="https://github.com/utilzyhubtools/awesome-online-tools">Submit on GitHub</a>
  <p style="margin-top:14px;font-size:13.5px">No fee · No badge required · No reciprocal link required</p>
</div>

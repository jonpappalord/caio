---
layout: home
title: CAIO
description: CAIO studies how cities and artificial intelligence shape one another through feedback loops.
---
<section class="hero">
  <div><p class="eyebrow">City–AI Coevolution</p><h1>Understanding cities shaped by AI.</h1>
  <p class="lead">CAIO (City-AI Coevolution) is a five-year research project (2026–2031) funded with €1.4 million by the <i>Italian Ministry of University and Research (MUR)</i> through a <a href="https://fis-submission.mur.gov.it/">Fondo Italiano per la Scienza (FIS)</a> <strong>Consolidator Grant</strong>.</p>
  </div>
  <div class="hero-funding" aria-label="CAIO funding institutions">
    <img
      src="{{ '/assets/img/logo-fis.png' | relative_url }}"
      alt="FIS — Fondo Italiano per la Scienza"
    >
    <img
      src="{{ '/assets/img/logo-mur.jpg' | relative_url }}"
      alt="Ministero dell’Università e della Ricerca"
    >
    <dl class="grant-details">
      <div>
        <dt>Grant agreement</dt>
        <dd>FIS-2024-03129</dd>
      </div>
      <div>
        <dt>Call</dt>
        <dd><a href="https://fis-submission.mur.gov.it/" target="_blank" rel="noopener">FIS 3</a></dd>
      </div>
      <div>
        <dt>Total funding</dt>
        <dd>€1,400,000</dd>
      </div>
      <div>
        <dt>Duration</dt>
        <dd>5 years</dd>
      </div>
      <div>
        <dt>PI</dt>
        <dd><a href="https://jonpappalord.github.io/lucapappalardo/#top" target="_blank" rel="noopener">Luca Pappalardo</a></dd>
      </div>
      <div>
        <dt>Email</dt>
        <dd><a href="mailto:luca.pappalardo@cnr.it">luca.pappalardo @ cnr.it</a></dd>
      </div>
    </dl>
  </div>
</section>

<style>
  .hero-funding {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    align-self: center;
    gap: 2.25rem;
  }

  .hero-funding img {
    display: block;
    width: 240px;
    max-width: 100%;
    max-height: 115px;
    object-fit: contain;
  }

  .grant-details {
    width: 100%;
    max-width: 330px;
    margin: 0;
    padding-top: 1.4rem;
    border-top: 1px solid var(--line);
    font-size: 0.9rem;
  }

  .grant-details > div {
    display: grid;
    grid-template-columns: 130px 1fr;
    gap: 0.8rem;
    padding: 0.28rem 0;
  }

  .grant-details dt {
    color: var(--muted);
    font-weight: 600;
  }

  .grant-details dd {
    margin: 0;
    color: var(--ink);
    font-weight: 700;
  }

  .grant-details a {
    color: var(--teal-dark);
    text-decoration: none;
  }

  .grant-details a:hover {
    color: var(--brown);
    text-decoration: underline;
    text-underline-offset: 3px;
  }

  @media (max-width: 820px) {
    .hero-funding {
      align-items: flex-start;
      justify-content: flex-start;
      gap: 1.5rem;
    }

    .hero-funding img {
      width: 190px;
      max-height: 90px;
    }

    .grant-details {
      max-width: 330px;
    }
  }
</style>

<section class="project-description">
  <div class="research-questions">
    <h2 class="research-question-primary">
      How do AI-driven recommendations reshape cities, and how do cities
      reshape the algorithms that influence them?
    </h2>

    <div class="research-question-grid">
      <h3>
        When do systems optimized for individual convenience produce
        collective harms such as congestion, emissions, segregation,
        or inequality?
      </h3>

      <h3>
        How can AI systems be designed to promote the public good instead?
      </h3>
    </div>
  </div>

  <div class="project-answer">
    <p>
      CAIO addresses these questions by studying the <em>feedback loops</em>
      between people, algorithms, and urban environments across navigation,
      ride-hailing, housing, and location-based services.
    </p>

    <p>
      Combining large-scale data, controlled experiments, mathematical models,
      and simulations, the project aims to understand and predict the urban
      effects of AI and to develop complexity-informed recommender systems that
      balance individual preferences with collective goals.
    </p>
  </div>
</section>

<section class="section-band">
  <div class="news-heading">
    <div><p class="eyebrow">Latest updates</p><h2>News</h2></div>
  </div>

  <ol class="news-list">
    <li class="news-item">
      <time datetime="2026-11-27">27 Nov 2026</time>
      <span class="news-category">Event</span>
      <p>
        It was a pleasure welcoming Prof. Yoshihide Sekimoto to KDD-Lab to establish a collaboration. Thanks so much for visiting, we really enjoyed the conversation.
        <img src="/assets/img/Yoshihide-Pisa.jpg"
            alt="Yoshihide Sekimoto in Pisa"
            width="900" height="600" loading="lazy"
     style="display: block; width: 100%; max-width: 420px; height: auto; margin-top: 1rem; border-radius: 4px;">
      </p>
    </li>
    <li class="news-item">
      <time datetime="2026-11-13T16:30">13 Nov 2026, 4:30pm</time>
      <span class="news-category">Event</span>
      <p>
        Giovanni Mauro gave a seminar entitled <em>"L'impatto dell'Intelligenza Artificiale: opportunità, implicazioni e conseguenze nella società contemporanea"</em> as part of the Political Philosophy course (<em>Filosofia Politica</em>) at Magna Graecia University of Catanzaro. The seminar introduced the different forms of AI, then focused on recommender systems and their impact on society: how the suggestions we get from online platforms shape our individual choices and, through them, the collective outcomes of our societies.
        <img src="/assets/img/mauro-catanzaro-seminar.jpeg"
            alt="Giovanni Mauro presenting his seminar at Magna Graecia University of Catanzaro"
            width="900" height="600" loading="lazy"
     style="display: block; width: 100%; max-width: 420px; height: auto; margin-top: 1rem; border-radius: 4px;">
      </p>
    </li>
    <li class="news-item">
      <time datetime="2026-10-05">5 Nov 2026, 11:30am</time>
      <span class="news-category">Event</span>
      <p>Prof. Dino Pedreschi will have a talk entitled "Human, or human-like: Transparency for AI generated content" at Officine Garibaldi in Pisa. Prof. Pedreschi will share insights from his experience with the AI Office on developing implementation rules for the AI Act. He will provide an overview of the regulation and discuss its current status.</p>
    </li>
    <li class="news-item">
      <time datetime="2026">2026</time>
      <span class="news-category">Publication</span>
      <p><a href="https://arxiv.org/abs/2610.41911" target="_blank" rel="noopener">Recommendation Feedback Loops Shape Urban Income Segregation and Venue Visitation</a> is published in <em>Arxiv</em>. It is the outcome of a collaboration with Fondazione Bruno Kessler (<a href="https://www.fbk.eu/en/">FBK</a>) of Trento and <a href="https://www.northeastern.edu/">Northeastern University</a> of Boston.</p>
    </li>
    <li class="news-item">
      <time datetime="2026-10-25">25 Oct 2026, 2pm</time>
      <span class="news-category">Event</span>
      <p>Luca Pappalardo is set to present CAIO's latest findings on gentrification at the <a href="https://www.italiadelleregioni.it/2026/" target="_blank">Festival delle Regioni e delle Province autonome</a> in Palazzo Strozzi Sacrati, Florence, with a talk entitled <i>Chi abita la città domani? I sintomi invisibili della gentrificazione.</i> See the event <a href="https://github.com/jonpappalord/caio/blob/main/assets/img/Programma-A5_v8_VILLAGGIO.pdf" target="_blank">brochure</a> (page 48).</p>
    </li>
    <li class="news-item">
      <time datetime="2026-14-09">14 Sep 2026, 10am</time>
      <span class="news-category">Event</span>
      <p>Prof. <a href="https://scholar.google.it/citations?user=_CNYi6MAAAAJ&hl=it&oi=ao">Gourab Ghoshal</a> will have a CAIO seminar entitled "Information Transfer in Colocation Networks" at Officine Garibaldi.</p>
    </li>
    <li class="news-item">
      <time datetime="2026-22-09">22 Sep 2026</time>
      <span class="news-category">Event</span>
      <p>Luca Pappalardo will attend the third edition of the <a href="https://europeanmobilitysymposium.github.io/" target="_blank" rel="noopener">European Mobility Symposium</a>, which will be held in Exeter, UK, from September 22nd to September 24th.</p>
    </li>
    <li class="news-item">
      <time datetime="2026-09-03">3 Sep 2026</time>
      <span class="news-category">Press</span>
      <p><a href="https://www.corriere.it/cronache/26_settembre_03/i-gps-fanno-aumentare-inquinamento-ed-emissioni-di-co2-ecco-perche-tutti-sono-portati-a-scegliere-le-stesse-strade-dff569d3-13b9-42c5-aaf4-380bfa608xlk.shtml" target="_blank" rel="noopener">“I Gps fanno aumentare inquinamento ed emissioni di CO2. Ecco perché: tutti sono portati a scegliere le stesse strade”</a> — Marco Gasperetti discusses our research in <em>Corriere della Sera</em>.</p>
    </li>
    <li class="news-item">
      <time datetime="2026-09-02">2 Sep 2026</time>
      <span class="news-category">Press</span>
      <p><a href="https://www.guerredirete.it/google-maps-peggiora-il-traffico/" target="_blank" rel="noopener">“Google Maps peggiora il traffico?”</a> — Marta Abbà discusses our research in <em>Guerre di Rete</em>.</p>
    </li>
    <li class="news-item">
      <time datetime="2026">2026</time>
      <span class="news-category">Publication</span>
      <p><a href="https://doi.org/10.1038/s41467-026-75254-8" target="_blank" rel="noopener">The traffic concentration effects of urban navigation services</a> is published in <em>Nature Communications</em>.</p>
    </li>
    <li class="news-item">
      <time datetime="2026">2026</time>
      <span class="news-category">Project</span>
      <p>CAIO launches with a €1.4 million FIS Consolidator Grant to study city–AI coevolution over five years.</p>
    </li>
  </ol>
</section>
<section class="statement"><p>Tomorrow’s cities will not be shaped by people or algorithms alone, but by the feedback loops between them.</p></section>

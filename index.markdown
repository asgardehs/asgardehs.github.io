---
layout: landing
title: Asgard EHS
description: Open-source, local-first EHS compliance tools. Single-binary Go and Rust applications that work standalone or as an integrated ecosystem.
---

<section class="hero">
  <div class="hero-inner">
    <p class="hero-eyebrow">Open-source &middot; Local-first &middot; GPL-3.0</p>
    <h1>Compliance tools that live on your machine.</h1>
    <p class="hero-sub">Single-binary Go and Rust applications for Environmental Health &amp; Safety professionals. No cloud accounts, no subscriptions, and your data never leaves your machine.</p>
    <div class="hero-ctas">
      <a class="btn btn-primary" href="{{ '/ehs-ontology/' | relative_url }}">Explore the EHS Ontology</a>
      <a class="btn btn-secondary" href="https://github.com/asgardehs" rel="noopener">View on GitHub</a>
    </div>
  </div>
</section>

<section class="section section-alt">
  <div class="section-inner">
    <header class="section-header">
      <span class="section-eyebrow">Principles</span>
      <h2>Built on three ideas.</h2>
      <p class="section-lede">Reliability over novelty. The tools you trust are the ones that get out of your way.</p>
    </header>
    <div class="principles">
      <div class="principle">
        <span class="principle-num">01</span>
        <h3>Local-first</h3>
        <p>Your data stays on your machine. No cloud accounts, no subscriptions, no telemetry.</p>
      </div>
      <div class="principle">
        <span class="principle-num">02</span>
        <h3>Single binary</h3>
        <p>Written in Go or Rust and compiled to one file. Download, run, done. No runtime to install, no package manager to wrangle.</p>
      </div>
      <div class="principle">
        <span class="principle-num">03</span>
        <h3>Graceful degradation</h3>
        <p>Every tool works alone. Integration is a bonus, not a requirement.</p>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="section-inner">
    <header class="section-header">
      <span class="section-eyebrow">What's next</span>
      <h2>Rebuilt from what users told us.</h2>
      <p class="section-lede">The first round of Asgard tools went out to test groups, and their feedback changed what the tools need to be. Those tools have been retired from this site while they're rewritten. First out is a companion project, Pyroxene, and version 1.0 is ready to download. A second one, Pyroxene Frames, is in development.</p>
    </header>
    <div class="tools tools-spaced">
      <article class="tool">
        <div class="tool-head">
          <h3><a href="{{ '/docs/pyroxene/' | relative_url }}">Pyroxene</a></h3>
          <span class="status status-active">Active</span>
        </div>
        <p>A notes app that keeps your notes next to your work: in the same folder as your data and scripts, tracked with Git, and ready to become a finished document typeset by Typst.</p>
        <div class="tool-tech">Windows and Linux &middot; Rust &middot; Native window, no browser engine &middot; Git &middot; Typst</div>
        <div class="tool-links">
          <a href="{{ '/docs/pyroxene/' | relative_url }}">Overview</a>
          <a href="https://github.com/asgardehs/pyroxene/releases" rel="noopener">Download</a>
          <a href="https://github.com/asgardehs/pyroxene" rel="noopener">Source</a>
        </div>
      </article>
      <article class="tool">
        <div class="tool-head">
          <h3><a href="{{ '/docs/pyroxene-frames/' | relative_url }}">Pyroxene Frames</a></h3>
          <span class="status status-dev">In development</span>
        </div>
        <p>A documentation tool for manuals written in DITA, DocBook, MkDocs, or plain Markdown. It opens the project you already have and changes only the text you edit. There's nothing to import, and nothing to export if you stop using it.</p>
        <div class="tool-tech">Rust &middot; Command line and a first window &middot; DITA &middot; DocBook &middot; MkDocs &middot; Markdown</div>
        <div class="tool-links">
          <a href="{{ '/docs/pyroxene-frames/' | relative_url }}">Overview</a>
          <a href="https://github.com/asgardehs/pyroxene-frames" rel="noopener">Source</a>
        </div>
      </article>
    </div>
    <div class="hero-ctas">
      <a class="btn btn-secondary" href="https://github.com/asgardehs" rel="noopener">Follow along on GitHub</a>
      <a class="btn btn-secondary" href="{{ '/changelog/' | relative_url }}">Read the changelog</a>
    </div>
  </div>
</section>

<section class="section section-alt">
  <div class="section-inner">
    <header class="section-header">
      <span class="section-eyebrow">Available now</span>
      <h2>The EHS Ontology.</h2>
      <p class="section-lede">A formal OWL/Turtle model of multi-agency EHS compliance routing. Given a workplace situation, it shows which regulatory frameworks apply across OSHA, EPA, DOT, NRC, MSHA, NFPA, and ANSI, and why.</p>
    </header>
    <div class="hero-ctas">
      <a class="btn btn-primary" href="{{ '/ehs-ontology/' | relative_url }}">Explore the ontology</a>
    </div>
  </div>
</section>

<section class="section">
  <div class="section-inner">
    <div class="cta-block">
      <h2>Built by an EHS professional.</h2>
      <p>Asgard is built by a plant-floor engineer with 20+ years in manufacturing, from maintenance and coatings to environmental and reliability engineering, who learned to code to fix his own tools.</p>
      <div class="hero-ctas">
        <a class="btn btn-primary" href="{{ '/developer/' | relative_url }}">Read more</a>
        <a class="btn btn-secondary" href="{{ '/about/' | relative_url }}">About the project</a>
      </div>
    </div>
  </div>
</section>

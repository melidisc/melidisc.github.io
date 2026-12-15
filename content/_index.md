---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing

# Design V1 (Dec 2026): design B layout + design C visuals.
# Blocks: b-hero (layouts/partials/blox/b-hero.html) and b-html (layouts/partials/blox/b-html.html).
# Every line of text below already existed on the site (home, About, Work, Services).

sections:
  - block: b-hero
    content:
      name: 'Christos Melidis, PhD'
      role: 'AI & Machine Learning Consultant'
      title: 'I help companies ship AI products faster'
      text: 'From LLM-powered chatbots to voice biometrics, I turn complex AI research into production systems that work at scale.'
      primary:
        text: 'Book a Discovery Call →'
        url: 'mailto:christos@neuralithmics.com'
      secondary:
        text: 'See my work'
        url: '/work/'
      note: '30-minute discovery call, free. Thessaloniki, Greece (remote globally).'
      badge:
        title: '2 US patents'
        text: 'in Conversational AI and automated training systems'

  - block: b-html
    content:
      text: |-
        <div class="trust" aria-label="Trusted by teams at">
          <div class="wrap">
            <p>Trusted by teams at</p>
            <ul>
              <li>Ada</li><li>Omilia</li><li>LinkedBusiness</li><li>Curation Zone</li><li>University of Plymouth</li><li>University of Naples</li><li>Aristotle University</li>
            </ul>
          </div>
        </div>
        <div class="figs" aria-label="Headline figures">
          <div class="wrap">
            <div class="fig"><b>2</b><strong>US patents</strong><span>in conversational AI</span></div>
            <div class="fig"><b>7+</b><strong>Publications</strong><span>in venues including IEEE, Springer and Applied Sciences</span></div>
            <div class="fig"><b>10+</b><strong>Years in AI/ML</strong><span>building AI systems deployed at scale</span></div>
          </div>
        </div>
    design:
      raw: true

  - block: b-html
    id: results
    content:
      title: 'Results I deliver'
      subtitle: 'AI solutions shipped to production.'
      link:
        text: 'See my work →'
        url: '/work/'
      text: |-
        <div class="outs">
          <div class="out"><span class="tagline">At Ada Support</span><p>I spearheaded R&amp;D projects that led to their Generative AI chatbot platform, now serving millions of customer interactions. My work resulted in 2 US patents for conversational AI.</p></div>
          <div class="out"><span class="tagline">At Omilia</span><p>I designed voice biometrics and speech recognition systems for enterprise contact centers.</p></div>
          <div class="out"><span class="tagline">In academia</span><p>My PhD research on neural network architectures for robotics produced 7+ publications in venues including IEEE, Springer and Applied Sciences.</p><p class="more"><a href="/publication/">View publications →</a></p></div>
        </div>
        <div class="metrics" aria-label="Measured results at Ada Support">
          <div class="metric"><b>80% → 90%+</b><span>top-5 retrieval accuracy after a context management pipeline redesign (Ada)</span></div>
          <div class="metric"><b>+3%</b><span>"Resolved Inquiries" from the same redesign (Ada)</span></div>
          <div class="metric"><b>&lt;1%</b><span>adherence error in the Playbooks Framework (Ada)</span></div>
        </div>
    design:
      band: solid

  - block: b-html
    id: services
    content:
      title: 'What I do'
      subtitle: 'From Agentic AI systems through production deployment.'
      link:
        text: 'View all services →'
        url: '/services/'
      text: |-
        <div class="cards">
          <div class="card">
            <div class="ico" aria-hidden="true"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#16181d" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12a8 8 0 0 1-11.6 7.1L4 20l1-4.6A8 8 0 1 1 21 12z"/><path d="M8.5 12h.01M12 12h.01M15.5 12h.01"/></svg></div>
            <h3>Conversational AI &amp; LLMs</h3>
            <p>Build production-ready chatbots, RAG systems, and LLM-powered applications. From fine-tuning to deployment, I've shipped solutions serving millions of users.</p>
          </div>
          <div class="card">
            <div class="ico" aria-hidden="true"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#16181d" stroke-width="2" stroke-linecap="round"><path d="M3 12h2M7 8v8M11 5v14M15 9v6M19 7v10"/></svg></div>
            <h3>Voice &amp; NLP Systems</h3>
            <p>End-to-end voice and text AI: speech recognition, voice biometrics, sentiment analysis, and custom NLP pipelines for your domain.</p>
          </div>
          <div class="card">
            <div class="ico" aria-hidden="true"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#16181d" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 3h6M10 3v6L4.5 18.5A1.7 1.7 0 0 0 6 21h12a1.7 1.7 0 0 0 1.5-2.5L14 9V3"/><path d="M7.5 15h9"/></svg></div>
            <h3>Research to Production</h3>
            <p>Turn academic papers and prototypes into scalable systems. I bridge the gap between cutting-edge research and real-world implementation.</p>
          </div>
        </div>

  - block: b-html
    id: process
    content:
      title: 'How we work together'
      text: |-
        <ol class="steps">
          <li><span class="num">1</span><h3>Discovery call <span class="tag">Free</span></h3><p>30-minute call to understand your challenges.</p></li>
          <li><span class="num">2</span><h3>Proposal</h3><p>Detailed scope, approach, and timeline within a week.</p></li>
          <li><span class="num">3</span><h3>Engagement</h3><p>Flexible models: hourly, project-based, or retainer.</p></li>
          <li><span class="num">4</span><h3>Delivery</h3><p>Implementation with ongoing support options.</p></li>
        </ol>
    design:
      band: solid

  - block: b-html
    content:
      text: |-
        <div class="contact-card">
          <div>
            <h2>Ready to accelerate your AI project?</h2>
            <p>Let's discuss how I can help you ship faster.</p>
          </div>
          <div>
            <a class="btn" href="mailto:christos@neuralithmics.com">Book a Discovery Call →</a>
            <ul>
              <li><a href="mailto:christos@neuralithmics.com">christos@neuralithmics.com</a></li>
              <li><a href="https://linkedin.com/in/christos-melidis" rel="noopener">LinkedIn</a></li>
              <li><span>Thessaloniki, Greece (remote globally)</span></li>
            </ul>
          </div>
        </div>
    design:
      band: final
---

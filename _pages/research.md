---
permalink: /research/
title: "Research"
excerpt: "Research projects and methods in mathematical biology, epidemiology and nonlinear dynamics"
author_profile: false
classes: wide
---

<style>
.research-page{--ink:#143442;--teal:#0a7776;--muted:#4c6270;color:var(--ink);line-height:1.65;width:min(1120px,calc(100vw - 48px));position:relative;left:50%;transform:translateX(-50%)}
.research-page *{box-sizing:border-box}.research-page .hero{background:linear-gradient(115deg,#102c3b,#155b64);border-radius:16px;color:#fff;padding:clamp(28px,3.5vw,46px);margin-bottom:38px}.research-page .eyebrow{color:#9ee6e1;text-transform:uppercase;letter-spacing:.15em;font-size:.76rem;font-weight:800}.research-page h1{color:#fff;font-size:clamp(2rem,3.5vw,3rem);line-height:1.13;margin:14px 0}.research-page .hero p{color:#e5f3f3;font-size:1.06rem;max-width:850px}.research-page section{margin:0 0 46px;scroll-margin-top:90px}.research-page h2{font-size:clamp(1.55rem,2.7vw,2.1rem);color:var(--ink);margin:0 0 16px}.research-page h3{color:var(--ink);margin:0 0 10px;font-size:1.16rem}.research-page .label{font-size:.77rem;font-weight:800;color:var(--teal);text-transform:uppercase;letter-spacing:.1em;margin-bottom:10px}.research-page .project{border-left:4px solid var(--teal);background:#f5faf9;border-radius:8px;padding:20px 24px;margin:18px 0}.research-page .project p:last-child{margin-bottom:0}.research-page .tag{display:inline-block;font-size:.76rem;font-weight:700;color:#0a6867;background:#e0f3ef;border-radius:99px;padding:3px 10px;margin-bottom:12px}.research-page .jump{display:flex;flex-wrap:wrap;gap:10px;margin:22px 0 0}.research-page .jump a{border:1px solid #a4d2d3;border-radius:7px;padding:7px 12px;color:#fff;text-decoration:none;font-weight:700;font-size:.9rem}.research-page .question{font-weight:700;color:#155b64}.research-page a{overflow-wrap:anywhere}@media(max-width:720px){.research-page{width:calc(100vw - 28px)}.research-page .hero{padding:28px 22px}.research-page .project{padding:18px}}
</style>

<div class="research-page">

<div class="hero">
  <div class="eyebrow">Research themes and projects</div>
  <h1>Research</h1>
  <p>My work combines mechanistic models, nonlinear dynamical systems, numerical simulation and statistical inference to study biological processes and disease dynamics. This page describes the questions, methods and development status of individual research programmes.</p>
  <nav class="jump" aria-label="Research topics">
    <a href="#diabetes">Diabetes and vascular health</a>
    <a href="#infectious">Infectious diseases</a>
    <a href="#dynamics">Nonlinear dynamics</a>
  </nav>
</div>

<section id="diabetes">
  <div class="label">Mathematical physiology</div>
  <h2>Diabetes progression and vascular health</h2>
  <div class="project">
    <span class="tag">Model development · Exploratory simulations</span>
    <h3>Integrating metabolic regulation, treatment and vascular outcomes</h3>
    <p>This programme develops a mechanistic ordinary differential equation model linking glucose–insulin regulation, pancreatic beta-cell dynamics, type 2 diabetes progression, metformin-mediated AMPK activation, vascular health and stroke risk.</p>
    <p class="question">Key question: How might interactions among metabolic regulation, treatment pathways and vascular processes shape long-term disease trajectories?</p>
    <p>The approach focuses on explicit physiological assumptions, coupled functional relationships, parameter sensitivity and numerical exploration. Current simulations are exploratory and use assumed or synthetic inputs; they should not be interpreted as clinical validation or treatment predictions.</p>
  </div>
</section>

<section id="infectious">
  <div class="label">Mathematical epidemiology</div>
  <h2>Infectious disease transmission and control</h2>

  <div class="project">
    <span class="tag">Published research · Ongoing modelling</span>
    <h3>Highly pathogenic avian influenza across hosts and landscapes</h3>
    <p>This research examines transmission pathways involving wild birds, livestock, poultry and environmental contamination. The methods include compartmental modelling, stochastic spatial metapopulation dynamics and statistical analysis of surveillance and ecological patterns.</p>
    <p class="question">Key question: How do host interactions, environmental persistence and spatial heterogeneity affect outbreak control and decisions about poultry restocking?</p>
    <p>The Jolly Island modelling work investigates interventions such as culling and confinement and explores the conditions relevant to safe restocking. Related studies address transmission between dairy cattle and wild birds and ecological risk patterns in Canadian and Asian avian-influenza surveillance data.</p>
    <p>Related work: <a href="https://arxiv.org/abs/2608.12956">Jolly Island preprint</a> · <a href="https://doi.org/10.1142/S1793524526501044">Cattle–wild bird transmission model</a> · <a href="https://www.sciencedirect.com/science/article/pii/S0147957126000615">Canadian wildlife analysis</a> · <a href="https://www.sciencedirect.com/science/article/pii/S0147957125000955">Asian subregions analysis</a>.</p>
  </div>

  <div class="project">
    <span class="tag">Published research</span>
    <h3>Lassa virus and veterinary epidemiology</h3>
    <p>My infectious disease research also includes modelling Lassa virus dynamics in its rodent reservoir and investigating the influence of human activities. Earlier veterinary epidemiology work includes infectious bursal disease transmission modelling and quantitative analysis to support animal-health questions.</p>
    <p class="question">Key question: Which biological and environmental mechanisms are most consequential for transmission and practical control strategies?</p>
    <p>Related work: <a href="https://doi.org/10.1098/rsif.2024.0106">Lassa virus modelling study</a>.</p>
  </div>

  <div class="project">
    <span class="tag">Exploratory methodological research</span>
    <h3>Multi-host leptospirosis and physics-informed neural networks</h3>
    <p>I am exploring a model connecting human, livestock, wildlife and environmental reservoir compartments. The methodological investigation considers physics-informed neural networks (PINNs) for solving model equations and estimating unknown parameters from observations.</p>
    <p class="question">Key question: Under what conditions can parameters be reliably identified and recovered in a coupled multi-host system?</p>
    <p>Planned checks include comparison against mechanistic numerical solutions, synthetic-data parameter recovery and sensitivity to observation availability. These are research aims, not completed validation results.</p>
  </div>
</section>

<section id="dynamics">
  <div class="label">Nonlinear mathematics</div>
  <h2>Nonlinear dynamics and excitable systems</h2>
  <div class="project">
    <span class="tag">Established research theme</span>
    <h3>Bifurcations, chaos and collective behaviour</h3>
    <p>My work in dynamical systems addresses changes in qualitative behaviour as model parameters vary, including bifurcations, robust chaos, synchronisation and pattern formation. Applications include neuronal and electrically coupled cellular models, with particular attention to slow–fast dynamics and emergent spatial structure.</p>
    <p class="question">Key question: How do coupling, timescale separation and nonlinear feedback generate transitions between regular, complex and collective dynamics?</p>
    <p>My doctoral work investigated bifurcations and pattern formation in models of electrically coupled smooth muscle cells. Subsequent work has included piecewise-smooth systems, neuronal dynamics and networks of coupled nonlinear maps.</p>
  </div>
</section>

<p><a href="{{ '/publications/' | relative_url }}">Browse all publications and preprints →</a> &nbsp;·&nbsp; <a href="{{ '/talks/' | relative_url }}">Research talks →</a></p>

</div>

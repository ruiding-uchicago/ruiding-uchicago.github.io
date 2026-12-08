---
layout: default
title: "Research"
permalink: /research-interests/
mathjax: true
---

<article class="page-container fade-in">
<div class="section-header">
    <span class="eyebrow">Research Program</span>
    <h1 class="section-title">Four Pillars</h1>
</div>

<p>Complex functional materials and devices sit in a regime mainstream ML-for-science rarely touches: the systems are complicated, every data point is expensive, and there is no database or benchmark to start from. That regime is what my research targets, with an AI co-scientist stack running from hypothesis generation through device digital twins to physical validation.</p>

<p>The organizing idea: autonomy in this regime is a decision problem first. The bottleneck is knowing which experiment is worth running, and whether the model that proposed it can be trusted. My bias, learned from running the loop by hand, is to automate the step that returns the most information per run rather than the step that returns the most runs per day.</p>

<div class="section-header mt-8">
    <span class="eyebrow">Pillar 01</span>
    <h2 class="section-title">Data-Scarce, Unbenchmarked Materials &amp; Device Discovery</h2>
</div>

<p>Public databases and benchmarks cover a thin slice of materials science: mostly single crystals, small molecules, idealized surfaces. The systems I work on (FET sensors, membranes, electrocatalytic assemblies) are multi-component and strongly coupled across scales, and one data point can cost days of synthesis and testing. The big data is not coming. So I design AI systems that work the way experimentalists do: pull priors from the literature, build physics-constrained surrogates, and spend the experimental budget where it counts.</p>

<div class="section-header mt-8">
    <span class="eyebrow">Pillar 02</span>
    <h2 class="section-title">Text-Twin-Translation (T<sup>3</sup>) for Device Digital Twins</h2>
</div>

<p><strong>Text:</strong> an agentic pipeline, prompt-optimized with TextGrad, extracts structured knowledge graphs from raw publication corpora (21.8% BLEU improvement in knowledge extraction). <strong>Twin:</strong> a graph neural network that knows the device topology, trained as a digital twin of the coupled material&ndash;device system; on FET sensors it predicts sensitivity with 92.3% accuracy. <strong>Translation:</strong> the twin then screens 123.2 million PubChem compounds for out-of-distribution tasks such as PFAS-sensing probe design. Published in the KDD 2026 proceedings (AI4Science Track, <a href="https://dl.acm.org/doi/10.1145/3770855.3819013">doi:10.1145/3770855.3819013</a>); Spotlight Oral at ICLR 2026 AI4Mat.</p>

{% include t3-strip.html %}

<p class="text-muted text-sm">The Twin is a message-passing GNN over the device topology graph: $$h_v^{(k+1)}=\phi\Big(h_v^{(k)},\ \bigoplus_{u\in\mathcal{N}(v)}\psi\big(h_v^{(k)},h_u^{(k)},e_{uv}\big)\Big)$$ where edges $e_{uv}$ encode physical couplings between material, channel, and electrode nodes.</p>

<div class="section-header mt-8">
    <span class="eyebrow">Pillar 03</span>
    <h2 class="section-title">Agentic Hypothesis Generation with DToR</h2>
</div>

<p><strong>Deep Tree of Research (DToR)</strong> is a hypothesis-generation engine, not a chat agent: a local-first RAG system with a tree-structured orchestrator that adaptively expands and prunes research branches for coverage, depth, and coherence. Benchmarked on 27 nanomaterials/device topics against 44 agent configurations, its reports achieved a ~79% mean pairwise win rate against commercial deep-research systems, while running entirely on in-house, consumer-level hardware with open-source LLMs.</p>

<div class="section-header mt-8">
    <span class="eyebrow">Pillar 04</span>
    <h2 class="section-title">Rapid Physical Validation with RAPIDS &amp; Experiments</h2>
</div>

<p><strong>RAPIDS</strong> is the atomistic validation engine of the stack. It benchmarks machine-learning interatomic potentials against DFT on 5,567 probe&ndash;target dimer interactions across 18 benchmarks; the result is that geometry, not the energy surface, drives the neutral MLIP&ndash;DFT gap. It is also packaged as a tool autonomous LLM agents can call for fast physical sanity checks.</p>

<p>The last gate is the one I run myself: nanomaterial synthesis, device fabrication, and electrochemical testing at the bench. I have taken a full campaign through this loop by hand: literature mining to active learning to synthesis to a membrane-electrode assembly that outran a commercial catalyst (<a href="https://www.science.org/doi/10.1126/sciadv.adr9038">Science Advances, 2025</a>).</p>

{% include fid-slider.html %}

<div class="section-header mt-8">
    <span class="eyebrow">Infrastructure</span>
    <h2 class="section-title">Platforms Other People Can Use</h2>
</div>

<p>A discovery loop is only as durable as the plumbing under it. I am the lead designer and developer of the data platform for <strong>NSF MADE-PUBLIC</strong> (FMRG #2037026): a browser-accessible layer over Globus-based data lifecycle management, searchable metadata, interactive knowledge graphs, Bayesian experiment design, and simulation workflows. Collaborators across institutions can use it without owning the stack. The same instinct shapes the rest of the work: RAPIDS ships as a verification service agents can call, and DToR and T<sup>3</sup> ship as open repositories rather than screenshots in a paper.</p>

<p>The newest layer is the <strong>Autonomous Research Compiler (ARC)</strong> (<a href="https://arxiv.org/abs/2612.08604" target="_blank" rel="noopener">arXiv</a>), built on that foundation: a long-horizon in-silico closed loop that compiles literature-derived device states, routes candidate hypotheses through specialist modules and executable physics checks, and revises the research plan when verification comes back adverse or inconclusive. ARC is also where the loop reaches real instruments. I am the technical lead for the AI/ML thrust of <strong>PoLARIS</strong>, the $20M University of Chicago and Argonne node of the NSF Programmable Cloud Laboratories network, where a first control panel now sends workflow instructions to PolyBot, Argonne's self-driving laboratory, and monitors it in real time against a prototype digital twin of the cell. ARC is now running an autonomous campaign on a polymer system with the PolyBot team.</p>

<p>PolyBot is a national-user-facility instrument, which makes it a poor place to let an agent fail. So I built a bench I can break: a <strong>low-cost self-driving laboratory</strong> assembled from under $250 of parts (a hobby-grade 6-DoF arm, pumps, a balance, a stirrer, four webcams). A vision-language-model agent runs the liquid-handling cycle on it, closing the loop on camera: it reads the scene, picks a vial, weighs, doses, returns and stirs, re-aligning from what the cameras show rather than assumed coordinates. A dual-arm <strong>humanoid robot</strong> carries samples between the fume hood and the storage rack, closing preparation and storage into one cycle. A time-synchronized <strong>Isaac Sim digital twin</strong> replays real runs frame for frame on the same clock, so a policy can be trained in simulation, moved to the bench, and measured for what sim-to-real cost. The platform is the lowest-cost tier of <strong>SDL-bench</strong>, an embodied benchmark for AI agents executing published lab protocols. The argument for building it at this price is the one behind the rest of the stack: the bottleneck in lab autonomy is agent decision-making, not capital equipment, and it should be possible to study it on a desk. <a href="https://www.youtube.com/watch?v=_YqRP3S-AfU" target="_blank" rel="noopener">Demo video</a>.</p>

<div class="section-header mt-8">
    <span class="eyebrow">Where It Lands</span>
    <h2 class="section-title">Application Domains</h2>
</div>

<div class="grid grid-cols-3 mt-4">
    <div class="feature-card">
        <h3 class="feature-title">Electrocatalysis</h3>
        <p class="feature-description">Accelerated discovery of OER/HER catalysts for clean hydrogen production.</p>
    </div>
    <div class="feature-card">
        <h3 class="feature-title">Chemical Sensing</h3>
        <p class="feature-description">Neuromorphic approaches for FET sensor design and environmental monitoring.</p>
    </div>
    <div class="feature-card">
        <h3 class="feature-title">Water &amp; Environment</h3>
        <p class="feature-description">PFAS detection probes and AI-guided design of PFAS-selective membrane interfaces.</p>
    </div>
</div>
</article>

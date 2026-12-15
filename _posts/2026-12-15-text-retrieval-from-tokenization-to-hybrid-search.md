---
layout: post
title: "Text Retrieval: From Tokenization to Hybrid, Reasoning-Aware Search"
date: 2026-12-15
description: "A complete field guide to 50 years of text retrieval — from Boolean IR and BM25 to dense bi-encoders, ColBERT, SPLADE, hybrid pipelines, LLM rerankers, and RAG. With formulas and a head-to-head comparison of every approach."
tags: [retrieval, nlp, search, rag, embeddings, bm25, splade, colbert]
categories: [genai]
featured: false
---

<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet"/>
<style>
  :root {
    --tr-bg: #0d1117; --tr-card: #161b22; --tr-card2: #1c2333; --tr-border: #30363d;
    --tr-text: #e6edf3; --tr-text2: #8b949e; --tr-muted: #6e7681;
    --tr-blue: #58a6ff; --tr-purple: #a371f7; --tr-green: #3fb950;
    --tr-orange: #f0883e; --tr-cyan: #79c0ff; --tr-amber: #ffa657; --tr-red: #f85149;
  }
  .tr-wrap { font-family: 'Space Grotesk', 'Inter', sans-serif; color: var(--tr-text); line-height: 1.7; max-width: 1100px; margin: 0 auto; }
  .tr-wrap p { color: var(--tr-text); margin: 0 0 1rem; line-height: 1.75; }

  /* Layout */
  .tr-layout { display: grid; grid-template-columns: 210px 1fr; gap: 2.5rem; transition: grid-template-columns 0.3s ease; }
  .tr-layout.tr-sidebar-hidden { grid-template-columns: 0px 1fr; gap: 0; }
  .tr-sidebar { position: sticky; top: 5rem; align-self: start; height: calc(100vh - 6rem); overflow: hidden; transition: opacity 0.25s ease, width 0.3s ease; width: 210px; }
  .tr-layout.tr-sidebar-hidden .tr-sidebar { opacity: 0; pointer-events: none; width: 0; }
  .tr-sidebar-inner { width: 210px; overflow-y: auto; height: 100%; }
  .tr-sidebar-label { font-size: 0.6rem; font-weight: 700; letter-spacing: 0.12em; text-transform: uppercase; color: var(--tr-muted); margin-bottom: 0.75rem; }
  .tr-sidebar a { display: block; padding: 0.35rem 0.75rem; border-left: 2px solid transparent; color: var(--tr-text2); text-decoration: none; font-size: 0.78rem; font-weight: 500; transition: all 0.2s; border-radius: 0 4px 4px 0; }
  .tr-sidebar a:hover { color: var(--tr-blue); border-left-color: var(--tr-blue); background: rgba(88,166,255,0.05); text-decoration: none; }
  .tr-sidebar a.active { color: var(--tr-blue); border-left-color: var(--tr-blue); font-weight: 600; background: rgba(88,166,255,0.08); }

  /* Sidebar toggle button (inside sidebar, top) */
  .tr-sidebar-toggle { display: flex; align-items: center; justify-content: space-between; margin-bottom: 1rem; }
  .tr-toggle-btn { background: var(--tr-card); border: 1px solid var(--tr-border); border-radius: 6px; color: var(--tr-text2); cursor: pointer; font-size: 0.75rem; padding: 0.3rem 0.6rem; display: flex; align-items: center; gap: 0.4rem; transition: all 0.2s; white-space: nowrap; }
  .tr-toggle-btn:hover { border-color: var(--tr-blue); color: var(--tr-blue); }

  /* Floating reopen button (shown when sidebar is hidden) */
  .tr-fab { position: fixed; top: 6rem; left: 1rem; z-index: 100; background: var(--tr-card); border: 1px solid var(--tr-border); border-radius: 8px; color: var(--tr-text2); cursor: pointer; padding: 0.45rem 0.7rem; font-size: 0.75rem; display: none; align-items: center; gap: 0.4rem; box-shadow: 0 2px 8px rgba(0,0,0,0.4); transition: all 0.2s; }
  .tr-fab:hover { border-color: var(--tr-blue); color: var(--tr-blue); }
  .tr-fab.visible { display: flex; }

  @media (max-width: 1000px) { .tr-layout { grid-template-columns: 1fr; } .tr-sidebar { display: none; } .tr-fab { display: none !important; } }

  /* Hero */
  .tr-hero { margin-bottom: 3.5rem; padding-bottom: 2rem; border-bottom: 1px solid var(--tr-border); }
  .tr-hero-tags { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 1.25rem; }
  .tr-tag { display: inline-block; padding: 0.2rem 0.65rem; border-radius: 9999px; font-size: 0.7rem; font-weight: 600; letter-spacing: 0.05em; text-transform: uppercase; }
  .tr-tag-blue  { background: rgba(88,166,255,0.15);  color: var(--tr-blue);   border: 1px solid rgba(88,166,255,0.3); }
  .tr-tag-purple{ background: rgba(163,113,247,0.15); color: var(--tr-purple); border: 1px solid rgba(163,113,247,0.3); }
  .tr-tag-green { background: rgba(63,185,80,0.15);   color: var(--tr-green);  border: 1px solid rgba(63,185,80,0.3); }
  .tr-tag-orange{ background: rgba(240,136,62,0.15);  color: var(--tr-orange); border: 1px solid rgba(240,136,62,0.3); }
  .tr-tag-cyan  { background: rgba(121,192,255,0.15); color: var(--tr-cyan);   border: 1px solid rgba(121,192,255,0.3); }
  .tr-hero h1 { font-size: clamp(1.9rem, 3.5vw, 2.6rem); font-weight: 700; line-height: 1.2; color: var(--tr-text); margin: 0 0 1rem; letter-spacing: -0.02em; }
  .tr-hero-subtitle { font-size: 1.1rem; color: var(--tr-text); line-height: 1.6; margin: 0 0 1.5rem; max-width: 800px; opacity: 0.9; }
  .tr-hero-meta { font-size: 0.78rem; color: var(--tr-muted); }

  /* Sections */
  .tr-section { margin-bottom: 3.5rem; scroll-margin-top: 5rem; }
  .tr-section h2 { font-size: 1.5rem; font-weight: 700; color: var(--tr-text); margin: 0 0 1.25rem; letter-spacing: -0.015em; display: flex; align-items: center; gap: 0.6rem; }
  .tr-section h2::before { content: ""; display: inline-block; width: 3px; height: 1.3em; background: linear-gradient(180deg, var(--tr-blue), var(--tr-purple)); border-radius: 2px; }
  .tr-section h3 { font-size: 1.1rem; font-weight: 600; color: var(--tr-text); margin: 2rem 0 0.75rem; }

  /* Callouts */
  .tr-callout { border-left: 3px solid; padding: 1rem 1.25rem; border-radius: 0 0.5rem 0.5rem 0; margin: 1.5rem 0; }
  .tr-callout-info    { border-color: var(--tr-blue);   background: rgba(88,166,255,0.07); }
  .tr-callout-success { border-color: var(--tr-green);  background: rgba(63,185,80,0.07); }
  .tr-callout-warning { border-color: var(--tr-amber);  background: rgba(255,166,87,0.07); }
  .tr-callout-spec    { border-color: var(--tr-purple); background: rgba(163,113,247,0.07); }
  .tr-callout-head { font-weight: 600; font-size: 0.9rem; margin-bottom: 0.35rem; }
  .tr-callout-info    .tr-callout-head { color: var(--tr-blue); }
  .tr-callout-success .tr-callout-head { color: var(--tr-green); }
  .tr-callout-warning .tr-callout-head { color: var(--tr-amber); }
  .tr-callout-spec    .tr-callout-head { color: var(--tr-purple); }
  .tr-callout p { margin: 0; font-size: 0.88rem; color: var(--tr-text); opacity: 0.9; }

  /* Cards */
  .tr-card-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1.25rem; margin: 1.5rem 0; }
  .tr-inf { background: var(--tr-card); border: 1px solid var(--tr-border); border-radius: 0.875rem; padding: 1.25rem 1.5rem; border-top: 3px solid; }
  .tr-inf-label { font-size: 0.65rem; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase; margin-bottom: 0.5rem; }
  .tr-inf-title { font-size: 0.95rem; font-weight: 600; color: var(--tr-text); margin-bottom: 0.5rem; }
  .tr-inf-body  { font-size: 0.83rem; color: var(--tr-text); line-height: 1.6; opacity: 0.85; }

  /* Two-col pros/cons */
  .tr-proscons { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin: 1.25rem 0; }
  .tr-pros, .tr-cons { background: var(--tr-card); border: 1px solid var(--tr-border); border-radius: 0.75rem; padding: 1rem 1.25rem; }
  .tr-pros { border-top: 3px solid var(--tr-green); }
  .tr-cons { border-top: 3px solid var(--tr-red); }
  .tr-proscons-head { font-size: 0.7rem; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; margin-bottom: 0.6rem; }
  .tr-pros .tr-proscons-head { color: var(--tr-green); }
  .tr-cons .tr-proscons-head { color: var(--tr-red); }
  .tr-proscons ul { margin: 0; padding-left: 1.1rem; font-size: 0.82rem; color: var(--tr-text); opacity: 0.9; }
  .tr-proscons ul li { margin-bottom: 0.3rem; }
  @media (max-width: 640px) { .tr-proscons { grid-template-columns: 1fr; } }

  /* Quote */
  .tr-quote { background: linear-gradient(135deg, var(--tr-card), var(--tr-card2)); border: 1px solid var(--tr-border); border-radius: 0.875rem; padding: 1.75rem; margin: 2rem 0; }
  .tr-quote blockquote { font-size: 1.05em; font-style: italic; color: var(--tr-text); margin: 0 0 0.5rem; line-height: 1.5; border: none; padding: 0; background: none; }
  .tr-quote .attr { color: var(--tr-muted); font-size: 0.78rem; font-style: normal; }

  /* Equation block */
  .tr-eq { background: var(--tr-card); border: 1px solid var(--tr-border); border-radius: 0.75rem; padding: 1rem 1.25rem; margin: 1.25rem 0; overflow-x: auto; }
  .tr-eq-label { font-size: 0.65rem; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: var(--tr-muted); margin-bottom: 0.4rem; }

  /* Table */
  .tr-table-wrap { overflow-x: auto; border-radius: 0.875rem; border: 1px solid var(--tr-border); margin: 1.5rem 0; }
  .tr-table { width: 100%; border-collapse: collapse; font-size: 0.78rem; }
  .tr-table thead tr { background: var(--tr-card2); }
  .tr-table th { padding: 0.75rem; text-align: left; font-weight: 600; font-size: 0.68rem; color: var(--tr-text2); letter-spacing: 0.05em; text-transform: uppercase; border-bottom: 1px solid var(--tr-border); }
  .tr-table td { padding: 0.6rem 0.75rem; border-bottom: 1px solid var(--tr-border); color: var(--tr-text); opacity: 0.9; vertical-align: top; }
  .tr-table tbody tr:last-child td { border-bottom: none; }
  .tr-table tbody tr:hover td { background: rgba(255,255,255,0.02); }

  /* Code blocks */
  .tr-code { background: #0d1117; border: 1px solid var(--tr-border); border-radius: 0.75rem; margin: 1.5rem 0; overflow: hidden; }
  .tr-code-header { display: flex; align-items: center; justify-content: space-between; padding: 0.5rem 1rem; background: var(--tr-card2); border-bottom: 1px solid var(--tr-border); }
  .tr-code-lang { font-size: 0.65rem; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: var(--tr-green); }
  .tr-code-title { font-size: 0.72rem; color: var(--tr-muted); }
  .tr-code pre { margin: 0; padding: 1.25rem; overflow-x: auto; }
  .tr-code code { font-family: 'JetBrains Mono', 'Fira Code', 'Cascadia Code', monospace; font-size: 0.8rem; line-height: 1.65; color: #e6edf3; white-space: pre; }

  /* Timeline */
  .tr-timeline { margin: 2rem 0; }
  .tr-tl-era { margin-bottom: 2rem; }
  .tr-tl-era-title { font-size: 0.65rem; font-weight: 700; letter-spacing: 0.12em; text-transform: uppercase; padding: 0.3rem 0.75rem; border-radius: 9999px; display: inline-block; margin-bottom: 1rem; }
  .tr-tl-era-blue   .tr-tl-era-title { background: rgba(88,166,255,0.15);  color: var(--tr-blue);   border: 1px solid rgba(88,166,255,0.3); }
  .tr-tl-era-green  .tr-tl-era-title { background: rgba(63,185,80,0.15);   color: var(--tr-green);  border: 1px solid rgba(63,185,80,0.3); }
  .tr-tl-era-purple .tr-tl-era-title { background: rgba(163,113,247,0.15); color: var(--tr-purple); border: 1px solid rgba(163,113,247,0.3); }
  .tr-tl-era-orange .tr-tl-era-title { background: rgba(240,136,62,0.15);  color: var(--tr-orange); border: 1px solid rgba(240,136,62,0.3); }
  .tr-tl-items { border-left: 2px solid var(--tr-border); margin-left: 0.5rem; padding-left: 1.5rem; }
  .tr-tl-item { position: relative; padding-bottom: 1.1rem; }
  .tr-tl-item:last-child { padding-bottom: 0; }
  .tr-tl-dot { position: absolute; left: -1.9rem; top: 0.35rem; width: 10px; height: 10px; border-radius: 50%; border: 2px solid var(--tr-bg); }
  .tr-tl-era-blue   .tr-tl-dot { background: var(--tr-blue); }
  .tr-tl-era-green  .tr-tl-dot { background: var(--tr-green); }
  .tr-tl-era-purple .tr-tl-dot { background: var(--tr-purple); }
  .tr-tl-era-orange .tr-tl-dot { background: var(--tr-orange); }
  .tr-tl-year { font-size: 0.7rem; font-weight: 700; letter-spacing: 0.05em; color: var(--tr-muted); margin-bottom: 0.1rem; }
  .tr-tl-text { font-size: 0.84rem; color: var(--tr-text); opacity: 0.9; }
  .tr-tl-text strong { color: var(--tr-text); opacity: 1; }

  /* Pipeline diagram */
  .tr-pipeline { background: var(--tr-card); border: 1px solid var(--tr-border); border-radius: 0.875rem; padding: 1.5rem; margin: 2rem 0; }
  .tr-pipeline-title { font-size: 0.7rem; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase; color: var(--tr-muted); margin-bottom: 1.25rem; text-align: center; }
  .tr-pipe-stages { display: flex; flex-direction: column; gap: 0; align-items: center; }
  .tr-pipe-stage { width: 100%; max-width: 560px; border: 1px solid var(--tr-border); border-radius: 0.6rem; padding: 0.75rem 1.25rem; margin: 0.25rem 0; }
  .tr-pipe-num  { font-size: 0.6rem; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; margin-bottom: 0.2rem; }
  .tr-pipe-name { font-size: 0.88rem; font-weight: 700; margin-bottom: 0.15rem; }
  .tr-pipe-desc { font-size: 0.72rem; color: var(--tr-text2); }
  .tr-pipe-tools{ font-size: 0.68rem; color: var(--tr-muted); font-style: italic; margin-top: 0.2rem; }
  .tr-pipe-arrow { text-align: center; color: var(--tr-muted); font-size: 1rem; margin: 0; }

  /* Technique explorer */
  .tr-explorer { margin: 2rem 0; }
  .tr-exp-tabs { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 1rem; }
  .tr-exp-tab { cursor: pointer; padding: 0.4rem 0.9rem; border-radius: 9999px; font-size: 0.78rem; font-weight: 600; border: 1px solid var(--tr-border); background: var(--tr-card); color: var(--tr-text2); transition: all 0.2s; }
  .tr-exp-tab:hover { border-color: var(--tr-blue); color: var(--tr-blue); }
  .tr-exp-tab.active { background: rgba(88,166,255,0.12); border-color: var(--tr-blue); color: var(--tr-blue); }
  .tr-exp-detail { background: var(--tr-card); border: 1px solid var(--tr-border); border-radius: 0.875rem; padding: 1.5rem; }
  .tr-exp-detail .tr-variant { font-size: 0.65rem; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: var(--tr-muted); margin-bottom: 0.4rem; }
  .tr-exp-detail h4 { font-size: 1.05rem; font-weight: 700; color: var(--tr-text); margin: 0 0 0.6rem; }
  .tr-exp-detail p { font-size: 0.86rem; color: var(--tr-text); opacity: 0.9; margin: 0 0 0.9rem; }
  .tr-exp-bars { margin: 0.75rem 0; display: flex; flex-direction: column; gap: 0.6rem; }
  .tr-exp-bar-wrap { }
  .tr-exp-bar-label { display: flex; justify-content: space-between; font-size: 0.72rem; color: var(--tr-text2); margin-bottom: 0.25rem; }
  .tr-exp-bar-track { height: 10px; background: var(--tr-bg); border: 1px solid var(--tr-border); border-radius: 5px; overflow: hidden; }
  .tr-exp-bar-fill { height: 100%; border-radius: 5px; transition: width 0.5s ease; }
  .tr-exp-meta { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-top: 0.75rem; }
  .tr-exp-meta span { font-size: 0.68rem; padding: 0.15rem 0.55rem; border-radius: 9999px; background: var(--tr-card2); border: 1px solid var(--tr-border); color: var(--tr-text2); }

  /* Badge */
  .tr-badge { display: inline-block; font-size: 0.65rem; font-weight: 600; padding: 0.15rem 0.5rem; border-radius: 4px; vertical-align: middle; margin-left: 0.4rem; }
  .tr-badge-blue { background: rgba(88,166,255,0.15); color: var(--tr-blue); }
  .tr-badge-green { background: rgba(63,185,80,0.15); color: var(--tr-green); }
  .tr-badge-amber { background: rgba(255,166,87,0.15); color: var(--tr-amber); }

  @media (max-width: 768px) { .tr-card-grid { grid-template-columns: 1fr; } }
</style>

<div class="tr-wrap">

<!-- Hero -->
<div class="tr-hero">
  <div class="tr-hero-tags">
    <span class="tr-tag tr-tag-blue">Retrieval</span>
    <span class="tr-tag tr-tag-purple">NLP</span>
    <span class="tr-tag tr-tag-green">BM25</span>
    <span class="tr-tag tr-tag-orange">RAG</span>
    <span class="tr-tag tr-tag-cyan">Embeddings</span>
  </div>
  <h1>Text Retrieval: From Tokenization to Hybrid, Reasoning-Aware Search</h1>
  <p class="tr-hero-subtitle">Text retrieval started with counting words. It now runs on multi-stage pipelines that combine exact matching, learned sparse vectors, dense embeddings, token-level late interaction, and LLM-based rerankers. Each step in this fifty-year history fixed a specific weakness of the one before it. This post follows that chain from the inverted index to the current state of the art — with formulas, code, and a head-to-head comparison of every approach.</p>
  <div class="tr-hero-meta">Reading time ~25 minutes &nbsp;·&nbsp; Covers lexical IR, dense retrieval, ColBERT, SPLADE, hybrid search, RAG, evaluation</div>
</div>

<!-- Layout -->
<div class="tr-layout">
<aside class="tr-sidebar">
<div class="tr-sidebar-inner">
  <div class="tr-sidebar-toggle">
    <span class="tr-sidebar-label" style="margin:0;">On this page</span>
    <button class="tr-toggle-btn" id="tr-close-btn" title="Close panel">✕ Close</button>
  </div>
  <a href="#problem">The Core Problem</a>
  <a href="#timeline">50-Year Timeline</a>
  <a href="#preproc">Tokenization</a>
  <a href="#boolean">Boolean &amp; Index</a>
  <a href="#bow">Bag of Words</a>
  <a href="#tfidf">TF-IDF</a>
  <a href="#bm25">BM25</a>
  <a href="#expansion">Query Expansion</a>
  <a href="#ltr">Learning to Rank</a>
  <a href="#embeddings">Word Embeddings</a>
  <a href="#neural">Cross-Encoders</a>
  <a href="#dense">Dense Bi-Encoders</a>
  <a href="#late">ColBERT</a>
  <a href="#sparse">SPLADE</a>
  <a href="#hybrid">Hybrid + RRF</a>
  <a href="#rerank">Reranking</a>
  <a href="#rag">LLMs &amp; RAG</a>
  <a href="#eval">Evaluation</a>
  <a href="#state">State of the Art</a>
  <a href="#lessons">Lessons</a>
</div><!-- /.tr-sidebar-inner -->
</aside>
<button class="tr-fab" id="tr-open-btn" title="Open panel">☰ Contents</button>
<div class="tr-content">

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 1: The Core Problem -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="problem">
  <h2>The Core Problem</h2>
  <p>You have a collection of documents and a query. You need to return the documents most likely to satisfy the user's information need, ranked, and fast enough to work over millions or billions of documents. Almost every technique in this post answers exactly two questions:</p>

  <div class="tr-card-grid">
    <div class="tr-inf" style="border-top-color: var(--tr-blue);">
      <div class="tr-inf-label" style="color: var(--tr-blue);">Question 1</div>
      <div class="tr-inf-title">Representation</div>
      <div class="tr-inf-body">How do I turn text — a sequence of symbols — into something a machine can compare? A sparse term vector? A dense float array? A set of token embeddings?</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-purple);">
      <div class="tr-inf-label" style="color: var(--tr-purple);">Question 2</div>
      <div class="tr-inf-title">Scoring</div>
      <div class="tr-inf-body">How do I turn that comparison into a relevance score? Term overlap? Dot product? Cross-attention? The answer determines quality, speed, and interpretability.</div>
    </div>
  </div>

  <p>The fundamental tension is the <strong>vocabulary mismatch problem</strong>: the query says "heart attack" and the relevant document says "myocardial infarction". Lexical systems, which match on exact terms, cannot bridge that gap. Semantic systems can, but they come with their own failure modes — they miss precise identifiers, product codes, and rare named entities. Fifty years of retrieval research is a long argument about where to sit on that tradeoff.</p>

  <div class="tr-callout tr-callout-spec">
    <div class="tr-callout-head">Why This Matters More Than Ever</div>
    <p>Retrieval-augmented generation made the retrieval layer a first-class citizen of LLM applications. A bad retrieval step degrades the generator no matter how capable the model. Understanding what each retrieval method does well — and where it silently fails — is now a core skill for anyone building production AI systems.</p>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 2: Timeline -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="timeline">
  <h2>50 Years at a Glance</h2>
  <p>Each era attacked a specific failure of the one before it. The lexical era gave us fast exact-match indexes. The probabilistic era gave them statistical grounding. The neural era bridged vocabulary gaps. The hybrid era combined the best of all three.</p>

  <div class="tr-timeline">

    <div class="tr-tl-era tr-tl-era-blue">
      <div class="tr-tl-era-title">Era 1 — Lexical Foundations (1960s–1990s)</div>
      <div class="tr-tl-items">
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">1960s</div>
          <div class="tr-tl-text"><strong>Vector Space Model.</strong> Salton's SMART system introduces bag-of-words, the inverted index, and cosine similarity. The blueprint that everything else extends.</div>
        </div>
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">1972</div>
          <div class="tr-tl-text"><strong>TF-IDF.</strong> Karen Spärck Jones publishes inverse document frequency, giving rare terms the weight they deserve. Still used in every search engine today.</div>
        </div>
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">1976</div>
          <div class="tr-tl-text"><strong>RSJ Probabilistic Model.</strong> Robertson &amp; Spärck Jones lay the theoretical foundation for probabilistic IR, connecting IDF to relevance probability.</div>
        </div>
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">1990</div>
          <div class="tr-tl-text"><strong>LSA.</strong> Deerwester et al. apply SVD to term-document matrices — the first dense, low-dimensional representation of text meaning.</div>
        </div>
      </div>
    </div>

    <div class="tr-tl-era tr-tl-era-green">
      <div class="tr-tl-era-title">Era 2 — Probabilistic &amp; Statistical IR (1994–2012)</div>
      <div class="tr-tl-items">
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">1994</div>
          <div class="tr-tl-text"><strong>BM25 at TREC-3.</strong> Robertson &amp; Walker introduce the Okapi BM25 formula — term frequency saturation + length normalisation. The gold standard for 30 years.</div>
        </div>
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">1998–2004</div>
          <div class="tr-tl-text"><strong>Web IR &amp; LTR.</strong> PageRank, click signals, and machine-learned ranking combine BM25 with heterogeneous features. The retrieve-then-rerank architecture is born.</div>
        </div>
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">2003</div>
          <div class="tr-tl-text"><strong>pLSA &amp; LDA.</strong> Blei et al. introduce Latent Dirichlet Allocation, the dominant topic model for the decade. Used for query expansion and document clustering.</div>
        </div>
      </div>
    </div>

    <div class="tr-tl-era tr-tl-era-purple">
      <div class="tr-tl-era-title">Era 3 — Neural Revolution (2013–2021)</div>
      <div class="tr-tl-items">
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">2013</div>
          <div class="tr-tl-text"><strong>word2vec.</strong> Mikolov et al. show that words used in similar contexts cluster in embedding space. "Car" and "automobile" are finally close.</div>
        </div>
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">2018</div>
          <div class="tr-tl-text"><strong>BERT.</strong> Contextual representations transform reranking. monoBERT on MS MARCO shows the highest accuracy of any ranking model — but too slow for first-stage retrieval.</div>
        </div>
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">2020</div>
          <div class="tr-tl-text"><strong>DPR + ColBERT.</strong> Dense Passage Retrieval (Karpukhin et al.) and ColBERT (Khattab &amp; Zaharia) separately solve the speed/accuracy tension for first-stage retrieval.</div>
        </div>
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">2021</div>
          <div class="tr-tl-text"><strong>SPLADE + BEIR.</strong> Formal et al. introduce learned sparse retrieval. The BEIR benchmark exposes how badly neural models generalise out-of-domain.</div>
        </div>
      </div>
    </div>

    <div class="tr-tl-era tr-tl-era-orange">
      <div class="tr-tl-era-title">Era 4 — Hybrid Intelligence (2022–Present)</div>
      <div class="tr-tl-items">
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">2022</div>
          <div class="tr-tl-text"><strong>Hybrid search proliferates.</strong> RRF fusion of BM25 and dense retrieval becomes the production default. BEIR results show neither method wins everywhere.</div>
        </div>
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">2023–2024</div>
          <div class="tr-tl-text"><strong>LLM rerankers + RAG.</strong> GPT-4 and open models power listwise rerankers (RankGPT). RAG makes retrieval a first-class LLM component. E5-Mistral and BGE push instruction-tuned embeddings.</div>
        </div>
        <div class="tr-tl-item">
          <div class="tr-tl-dot"></div>
          <div class="tr-tl-year">2025–2026</div>
          <div class="tr-tl-text"><strong>Agentic &amp; reasoning-aware retrieval.</strong> Systems decompose queries, iterate search steps, and reason over retrieved evidence. TREC 2025 RAG track formalises nugget-based evaluation for multi-step pipelines.</div>
        </div>
      </div>
    </div>

  </div><!-- /.tr-timeline -->
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 3: Tokenization -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="preproc">
  <h2>Text Preprocessing &amp; Tokenization</h2>
  <p>Before any scoring, text must be broken into units a machine can count. Classic IR pipelines applied a cascade of normalisation steps:</p>
  <ul style="font-size:0.9rem; color: var(--tr-text); padding-left:1.4rem; margin-bottom:1rem;">
    <li><strong>Tokenisation:</strong> split on whitespace and punctuation.</li>
    <li><strong>Lowercasing:</strong> "Apple" and "apple" become the same term.</li>
    <li><strong>Stopword removal:</strong> drop high-frequency function words ("the", "of", "and") that carry little discriminative signal.</li>
    <li><strong>Stemming (Porter Stemmer):</strong> map "running", "runs", "ran" to "run" via crude suffix-stripping rules.</li>
    <li><strong>Lemmatisation:</strong> dictionary-based mapping to the canonical form; "better" → "good". More accurate than stemming but slower.</li>
    <li><strong>N-grams:</strong> capture short phrases such as "new york" as a single unit.</li>
  </ul>

  <div class="tr-callout tr-callout-warning">
    <div class="tr-callout-head">Stopword Removal Is Not Free</div>
    <p>Removing stopwords destroys meaning in queries like "to be or not to be". Stemming can conflate unrelated words — "universe" and "university" both stem to "univers". Language-specific tuning is non-negotiable.</p>
  </div>

  <h3>Subword Tokenisation</h3>
  <p>Modern neural models avoid word-level vocabularies entirely. <strong>WordPiece</strong> (BERT), <strong>Byte-Pair Encoding</strong> (GPT family), and <strong>SentencePiece</strong> (T5, multilingual models) split rare words into known sub-units:</p>
  <div class="tr-eq">
    <div class="tr-eq-label">BPE example</div>
    <code style="color: var(--tr-text); font-family: monospace; font-size: 0.85rem;">"tokenization" → ["token", "ization"]&nbsp;&nbsp;&nbsp;&nbsp;"unrelated" → ["un", "related"]</code>
  </div>
  <p>This eliminates out-of-vocabulary problems and keeps vocabularies to 30k–250k tokens. It also changes the term space for sparse retrieval: SPLADE-style models use BERT's WordPiece vocabulary as the axis of their sparse vectors, allowing them to represent expansion terms that never appeared in the original text.</p>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Simple, fast, language-agnostic</li>
        <li>Reduces vocabulary and improves recall</li>
        <li>Subword handles OOV, compounds, typos</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>Stemming conflates unrelated words</li>
        <li>Stopword removal can destroy meaning</li>
        <li>Word-level vocab breaks on unsegmented languages</li>
      </ul>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 4: Boolean & Inverted Index -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="boolean">
  <h2>Boolean Retrieval &amp; The Inverted Index</h2>
  <p>The earliest retrieval systems used <strong>Boolean queries</strong>: structured expressions like <code>(heart AND attack) NOT surgery</code>. The backbone was the <strong>inverted index</strong> — a map from each term to a sorted list of documents containing it (a <em>postings list</em>). Answering a conjunction query is an intersection of two postings lists: a \(O(n)\) merge operation.</p>

  <div class="tr-card-grid">
    <div class="tr-inf" style="border-top-color: var(--tr-blue);">
      <div class="tr-inf-label" style="color: var(--tr-blue);">Data Structure</div>
      <div class="tr-inf-title">The Inverted Index</div>
      <div class="tr-inf-body">"jaguar" → [doc 2, doc 7, doc 41, doc 199, …]<br/>"car" → [doc 1, doc 3, doc 7, doc 12, …]<br/>Intersect for AND, union for OR, subtract for NOT. Lucene, Elasticsearch, OpenSearch, and Solr all build on this structure to this day.</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-green);">
      <div class="tr-inf-label" style="color: var(--tr-green);">What It Stores</div>
      <div class="tr-inf-title">Postings With Payloads</div>
      <div class="tr-inf-body">Modern inverted indexes store more than doc IDs. Each posting can carry term frequency, position offsets (for phrase queries), field information, and term vectors. The index is compressed on disk using variable-byte or Elias-Fano coding.</div>
    </div>
  </div>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Precise, predictable, fully explainable</li>
        <li>Extremely fast — still the backbone of Lucene</li>
        <li>Scales to billions of documents with compression</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>No ranking — a document either matches or it doesn't</li>
        <li>Users must write structured queries</li>
        <li>Too many ANDs: empty. Too many ORs: everything.</li>
      </ul>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 5: Bag of Words -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="bow">
  <h2>Bag of Words &amp; the Vector Space Model</h2>
  <p>The <strong>bag-of-words</strong> model ignores word order and represents a document as a vector with one dimension per vocabulary term. Salton's vector space model (SMART system, 1960s–70s) made relevance a geometric concept: the angle between the query vector and the document vector. Smaller angle means higher relevance.</p>

  <div class="tr-eq">
    <div class="tr-eq-label">Cosine Similarity</div>
    \[ \text{sim}(q,d) = \frac{q \cdot d}{\|q\|\,\|d\|} = \frac{\displaystyle\sum_i q_i\, d_i}{\displaystyle\sqrt{\sum_i q_i^2}\;\sqrt{\sum_i d_i^2}} \]
  </div>

  <p>Cosine normalises for document length — a long document with many occurrences of a term doesn't automatically beat a short document that uses it precisely. The sparse vector structure maps naturally onto the inverted index: only non-zero dimensions need to be stored.</p>

  <div class="tr-callout tr-callout-info">
    <div class="tr-callout-head">The Vocabulary Mismatch Problem</div>
    <p>Bag-of-words treats words as independent, unrelated symbols. "Car" and "automobile" are orthogonal dimensions — their cosine similarity is zero regardless of meaning. This failure drives every semantic retrieval technique that follows. The entire story of neural IR is a 50-year attempt to solve this one problem.</p>
  </div>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Simple and gives graded relevance scores</li>
        <li>Works with inverted indexes — fast</li>
        <li>Surprisingly hard to beat on keyword-heavy tasks</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>Ignores word order ("dog bites man" = "man bites dog")</li>
        <li>All terms equally important before weighting</li>
        <li>Vocabulary mismatch: synonyms are unrelated</li>
      </ul>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 6: TF-IDF -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="tfidf">
  <h2>TF-IDF: Weighting Terms</h2>

  <h3>Term Frequency</h3>
  <p>The simplest weighting is <strong>term frequency</strong> — how many times a term appears in the document. If "jaguar" appears 10 times, the document is probably more about jaguars than one that mentions it once. Raw counts are crude, so several variants were proposed:</p>

  <div class="tr-table-wrap">
    <table class="tr-table">
      <thead><tr><th>TF Variant</th><th>Formula</th><th>When to use</th></tr></thead>
      <tbody>
        <tr><td>Raw count</td><td>\(tf\)</td><td>Short, uniform-length docs</td></tr>
        <tr><td>Log-scaled</td><td>\(1 + \log tf\)</td><td>General purpose; dampens outliers</td></tr>
        <tr><td>Boolean</td><td>0 or 1</td><td>When presence matters more than frequency</td></tr>
        <tr><td>Length-normalised</td><td>\(tf / |d|\)</td><td>Comparing documents of different lengths</td></tr>
      </tbody>
    </table>
  </div>

  <h3>Inverse Document Frequency</h3>
  <p>Karen Spärck Jones's 1972 paper introduced <strong>inverse document frequency</strong>. The intuition: a term that appears in every document is a poor discriminator; one that appears in only three documents is highly specific. Down-weight the common, up-weight the rare:</p>

  <div class="tr-eq">
    <div class="tr-eq-label">TF-IDF (Spärck Jones 1972)</div>
    \[ \text{tf\text{-}idf}(t,d) = tf(t,d) \;\cdot\; \log\frac{N}{df(t)} \]
    <p style="font-size:0.8rem; color: var(--tr-text2); margin: 0.5rem 0 0;">\(N\) = corpus size &nbsp;·&nbsp; \(df(t)\) = number of documents containing term \(t\)</p>
  </div>

  <p>TF captures how important a term is <em>within</em> a document; IDF captures how rare and distinctive it is <em>across</em> the collection. Together they handle stopwords automatically — "the" has \(df \approx N\), so \(\log(N/N) = 0\). Stephen Robertson later showed IDF is a natural approximation to the RSJ probabilistic model, giving it theoretical grounding beyond its original heuristic motivation.</p>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Cheap, unsupervised, needs no training data</li>
        <li>Large quality jump over raw TF</li>
        <li>Handles stopwords automatically via IDF</li>
        <li>Still a standard feature and baseline</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>TF grows without bound — long documents favoured</li>
        <li>No term frequency saturation</li>
        <li>Length normalisation is ad hoc (cosine)</li>
        <li>Vocabulary mismatch persists</li>
      </ul>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 7: BM25 -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="bm25">
  <h2>BM25 &amp; Probabilistic Models</h2>

  <p>In parallel with TF-IDF, a probabilistic school asked: <em>what is the probability that a document is relevant given this query?</em> Robertson &amp; Spärck Jones proposed the RSJ model in 1976. BM25 grew out of the Okapi system at City University London and was introduced at TREC-3 in 1994 by Robertson &amp; Walker. The name stands for <em>Best Match 25</em>.</p>

  <div class="tr-eq">
    <div class="tr-eq-label">BM25 (Robertson &amp; Walker, TREC-3 1994)</div>
    \[
      \text{BM25}(q,d) = \sum_{t\in q} \text{IDF}(t) \cdot \frac{tf(t,d)\cdot(k_1+1)}{tf(t,d) + k_1\!\left(1-b+b\cdot\dfrac{|d|}{\text{avgdl}}\right)}
    \]
    <p style="font-size:0.8rem; color: var(--tr-text2); margin:0.5rem 0 0;">\(k_1 \in [1.2, 2.0]\) controls TF saturation &nbsp;·&nbsp; \(b \approx 0.75\) controls length normalisation &nbsp;·&nbsp; \(\text{avgdl}\) = average document length in the corpus</p>
  </div>

  <div class="tr-callout tr-callout-info">
    <div class="tr-callout-head">Robertson-Spärck Jones IDF</div>
    <p>BM25 uses a more robust IDF than the classic log(N/df): \(\;\text{IDF}(t) = \log\dfrac{N - df(t) + 0.5}{df(t) + 0.5}\;\) which smooths for terms appearing in every document and avoids division by zero.</p>
  </div>

  <h3>The Two Key Innovations</h3>
  <div class="tr-card-grid">
    <div class="tr-inf" style="border-top-color: var(--tr-blue);">
      <div class="tr-inf-label" style="color: var(--tr-blue);">Innovation 1</div>
      <div class="tr-inf-title">TF Saturation (\(k_1\))</div>
      <div class="tr-inf-body">The TF term in BM25 grows toward an asymptote of \(k_1 + 1\). The 10th occurrence of a term adds far less than the first. This fixes TF-IDF's runaway growth — a document that mentions "jaguar" 100 times doesn't beat one that mentions it 5 times with real context.</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-purple);">
      <div class="tr-inf-label" style="color: var(--tr-purple);">Innovation 2</div>
      <div class="tr-inf-title">Length Normalisation (\(b\))</div>
      <div class="tr-inf-body">Long documents are penalised in a principled, tunable way. \(b=1\) gives full normalisation; \(b=0\) disables it. The default of 0.75 is a soft penalty that works well across domains. BM25F extends the formula to multi-field documents (title, body, anchor text) with per-field weights.</div>
    </div>
  </div>

  <div class="tr-callout tr-callout-success">
    <div class="tr-callout-head">BM25 Is Harder to Beat Than You Think</div>
    <p>A 2026 benchmark on text-and-table financial documents found BM25 outperformed state-of-the-art dense retrieval, challenging the assumption that semantic search always wins. BM25 dominates for entity-heavy, numeric, and specialised-domain queries. It has been the default in Lucene-based engines for thirty years, and it remains the first component in every serious hybrid pipeline.</p>
  </div>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Strong, robust, almost no training data needed</li>
        <li>Fast on inverted indexes and highly interpretable</li>
        <li>Excellent at exact matches: names, IDs, error codes</li>
        <li>Tunable via \(k_1\) and \(b\) for your domain</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>Still lexical — vocabulary mismatch persists</li>
        <li>Ignores word order, context, polysemy</li>
        <li>"Bank" (river) and "bank" (finance) score identically</li>
        <li>Needs per-language tokenisation and stemming</li>
      </ul>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 8: Query Expansion & Early Semantics -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="expansion">
  <h2>Query Expansion &amp; Early Semantics</h2>
  <p>For years, the fix for vocabulary mismatch was to modify the query or document representation before scoring, without changing the retrieval engine.</p>

  <h3>Pseudo-Relevance Feedback (Rocchio, RM3)</h3>
  <p>Assume the top-\(k\) results are relevant. Extract their most frequent non-query terms and add them back to the query with reduced weight. The <strong>Rocchio algorithm</strong> defines the expanded query vector as a weighted sum of the original query, positive document centroids, and negative document centroids. <strong>RM3</strong> does the same in a language-model framework. The main risk is <em>query drift</em> — if the top results are wrong, the expansion amplifies the mistake.</p>

  <h3>Thesauri and WordNet</h3>
  <p>Add synonyms from a hand-crafted lexicon. "Heart attack" expands to include "myocardial infarction", "cardiac arrest". Useful but brittle — coverage is limited and domain-specific synonyms require custom lexicons.</p>

  <h3>Latent Semantic Analysis (LSA, 1990)</h3>
  <p>Deerwester et al. applied Singular Value Decomposition to the term-document matrix, compressing it to a low-dimensional latent space. Documents and queries projected into this space are compared by cosine similarity. LSA was the first dense, continuous representation of text — a precursor to neural embeddings thirty years later. In practice, it was too coarse and rarely beat BM25 on precise retrieval tasks.</p>

  <h3>Language Model Retrieval — Query Likelihood with Dirichlet Smoothing</h3>
  <p>A probabilistic alternative to BM25: treat each document as a language model and return documents with the highest probability of generating the query. The <strong>query likelihood</strong> score is:</p>

  <div class="tr-eq">
    <div class="tr-eq-label">Query Likelihood with Dirichlet Smoothing (Zhai &amp; Lafferty 2001)</div>
    \[ P(q \mid d) = \prod_{t \in q} \frac{tf(t,d) + \mu \cdot P(t \mid C)}{|d| + \mu} \]
    <p style="font-size:0.8rem; color: var(--tr-text2); margin:0.5rem 0 0;">\(\mu\) = Dirichlet prior (typically 1000–2500) &nbsp;·&nbsp; \(P(t \mid C)\) = collection-level probability of term \(t\)</p>
  </div>

  <p>The \(\mu\) parameter controls smoothing with the collection language model — unseen terms in a document borrow probability mass from the corpus. This gives language-model retrieval a natural connection to BM25: at large \(|d|\) the two formulas converge. The main practical advantage of LM retrieval is that smoothing is theoretically grounded, while BM25's \(b\) is a heuristic parameter.</p>

  <h3>doc2query-Style Expansion</h3>
  <p>Generate possible queries from each document using a sequence-to-sequence model, then index the generated queries alongside the document. This bridges vocabulary gaps statistically — the model predicts the vocabulary a user would use to find this content. It is a cheap way to inject soft semantics into a BM25 index without touching the retrieval engine.</p>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Improves recall without retraining anything</li>
        <li>Works on existing lexical indexes</li>
        <li>doc2query is cheap to apply at index time</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>Query drift when top-k documents are wrong</li>
        <li>LSA and LDA often underperformed BM25 on precise retrieval</li>
        <li>Topic models too coarse for entity-heavy queries</li>
      </ul>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 9: Learning to Rank -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="ltr">
  <h2>Learning to Rank</h2>
  <p>Through the 2000s, web search engines combined many signals — BM25, PageRank, click-through rate, freshness, anchor text — in machine-learned ranking functions. This is <strong>learning to rank (LTR)</strong>. Models like <strong>RankNet</strong>, <strong>LambdaRank</strong>, and <strong>LambdaMART</strong> (gradient-boosted trees) optimised ranking metrics such as NDCG directly from click labels.</p>

  <div class="tr-callout tr-callout-info">
    <div class="tr-callout-head">The Retrieve-Then-Rerank Architecture</div>
    <p>LTR introduced the two-stage design that still dominates production systems. A <strong>cheap first stage</strong> (BM25 or similar) retrieves hundreds or thousands of candidates in milliseconds. A <strong>costlier second stage</strong> re-scores and reorders the top of the list using richer features. The first stage controls recall; the second controls precision. Both stages have improved enormously since 2000, but the architecture has not changed.</p>
  </div>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Combines heterogeneous signals naturally</li>
        <li>Optimises ranking metrics (NDCG, MRR) directly</li>
        <li>LambdaMART still competitive in many settings</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>Needs labelled data and feature engineering</li>
        <li>Can't surface documents the first stage missed</li>
        <li>Features are hand-crafted and domain-specific</li>
      </ul>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 10: Word Embeddings -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="embeddings">
  <h2>Static Word Embeddings</h2>
  <p>In the early 2010s, <strong>word2vec</strong> (Mikolov et al., 2013) and <strong>GloVe</strong> (Pennington et al., 2014) learned dense vectors in which words used in similar contexts land near each other in embedding space. "Car" and "automobile" were finally close. "King" minus "man" plus "woman" equalled "queen".</p>
  <p>Applied to retrieval, the approaches included: averaging word vectors to get a document representation; using word embeddings for query expansion; and the <strong>Word Mover's Distance</strong>, which measures semantic similarity as the minimum cost of transporting the query's word mass to the document's word mass in embedding space.</p>

  <div class="tr-callout tr-callout-warning">
    <div class="tr-callout-head">Why Static Embeddings Underperformed</div>
    <p>Static embeddings give every word exactly one vector, regardless of context. "Bank" always has the same representation whether the sentence is about rivers or finance. Averaging word vectors to represent a paragraph loses almost all structural information. Despite the theoretical appeal, static embedding approaches rarely beat BM25 on standard benchmarks — the vocabulary mismatch problem was solved, but new problems were introduced.</p>
  </div>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Captures synonymy and semantic relations</li>
        <li>Learned from unlabelled text — no annotation needed</li>
        <li>Fast to encode and cheap to store</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>One vector per word regardless of context</li>
        <li>Averaging loses information</li>
        <li>Rarely beat BM25 on standard benchmarks</li>
      </ul>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 11: Neural Cross-Encoders -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="neural">
  <h2>Neural Ranking &amp; Cross-Encoders</h2>
  <p>The Transformer (2017) and <strong>BERT</strong> (Devlin et al., 2018) produced <em>contextual</em> representations — the same word gets different vectors in different sentences. Applied to ranking, this gave <strong>cross-encoders</strong>: the query and document are concatenated and fed jointly through the transformer, which outputs a relevance score over the entire concatenated sequence.</p>

  <div class="tr-eq">
    <div class="tr-eq-label">Cross-Encoder scoring</div>
    <code style="color: var(--tr-text); font-family: monospace; font-size: 0.85rem;">score = BERT([CLS] query [SEP] document [SEP]) → linear head → relevance logit</code>
  </div>

  <p>The full cross-attention between every query token and every document token is what makes cross-encoders so powerful — <strong>monoBERT</strong> on MS MARCO set a new benchmark when it appeared in 2019. But that same full attention is the fatal limitation:</p>

  <div class="tr-callout tr-callout-warning">
    <div class="tr-callout-head">The Speed Wall</div>
    <p>Nothing can be precomputed. Every query-document pair needs a full forward pass through the transformer. At typical cross-encoder sizes (110M–340M parameters), scoring even 1,000 candidates takes ~1–5 seconds. Running over a whole corpus of millions of documents is out of the question. Cross-encoders work only as a reranker on top of a fast first stage.</p>
  </div>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Full token-to-token attention → highest accuracy</li>
        <li>Handles complex query semantics, negation, polysemy</li>
        <li>Best reranker available for final scoring</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>Nothing can be precomputed — slow at query time</li>
        <li>Can't be used for first-stage retrieval</li>
        <li>Latency grows linearly with candidate count</li>
      </ul>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 12: Dense Bi-Encoders -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="dense">
  <h2>Dense Retrieval &amp; Bi-Encoders</h2>
  <p>The cross-encoder revealed that semantic matching was possible. The question became: can we get that semantic quality with <em>precomputed</em> document representations? <strong>Dense Passage Retrieval (DPR, Karpukhin et al., 2020)</strong> answered yes, using two separate encoders — one for queries, one for passages — that each produce a single dense vector. Relevance is dot product or cosine similarity.</p>

  <div class="tr-eq">
    <div class="tr-eq-label">Bi-Encoder Scoring (DPR, 2020)</div>
    \[ \text{score}(q, d) = E_Q(q)^\top E_D(d) \]
    <p style="font-size:0.8rem; color: var(--tr-text2); margin:0.5rem 0 0;">Both encoders are BERT-style transformers. Document vectors \(E_D(d)\) are computed offline and stored in a vector index.</p>
  </div>

  <h3>Training: Contrastive Learning</h3>
  <p>The model is trained to pull a query toward its positive passage and push it away from negatives. Early work used in-batch negatives; later models added <strong>hard negatives</strong> mined from BM25 (top BM25 results that are not relevant are the hardest negatives). Models like <strong>E5</strong>, <strong>BGE</strong>, and <strong>GTE</strong> scaled this up with large-scale contrastive pretraining and instruction-tuned embedding generation.</p>

  <h3>Approximate Nearest Neighbour Search</h3>
  <p>Exhaustive vector comparison over millions of documents is too slow, so systems use ANN indexes that trade a small amount of recall for large speedups:</p>

  <div class="tr-table-wrap">
    <table class="tr-table">
      <thead><tr><th>ANN Method</th><th>Structure</th><th>Memory</th><th>Query Speed</th><th>Notes</th></tr></thead>
      <tbody>
        <tr><td><strong>HNSW</strong></td><td>Navigable graph</td><td>High (~100 bytes/vec)</td><td>Very fast</td><td>Default in Faiss, Weaviate, Qdrant</td></tr>
        <tr><td><strong>IVF</strong></td><td>Cluster-based</td><td>Medium</td><td>Fast (probe \(k\) clusters)</td><td>Good with PQ compression</td></tr>
        <tr><td><strong>PQ / ScaNN</strong></td><td>Product quantisation</td><td>Low (compressed codes)</td><td>Fast with SIMD</td><td>Trades recall for memory</td></tr>
        <tr><td><strong>DiskANN</strong></td><td>Graph on disk</td><td>Minimal RAM</td><td>Moderate</td><td>Billion-scale with SSD</td></tr>
      </tbody>
    </table>
  </div>

  <div class="tr-callout tr-callout-warning">
    <div class="tr-callout-head">The Single-Vector Bottleneck</div>
    <p>Compressing an entire passage into one vector loses information. Specific details — rare entities, numbers, negations, dates — are easily averaged out. A query for "2024 Q3 revenue excluding discontinued operations" may retrieve documents about revenue in general rather than the precise figure. This is the problem ColBERT addresses.</p>
  </div>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Handles paraphrases, synonyms, natural-language questions</li>
        <li>Multilingual with multilingual encoders</li>
        <li>Fast at query time with ANN indexes</li>
        <li>Works for text, images, code in a shared space</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>Single-vector bottleneck loses detail</li>
        <li>Weak on exact-match queries (IDs, codes, names)</li>
        <li>Domain shift — BEIR showed large degradation OOD</li>
        <li>Needs GPUs, training data, and large vector indexes</li>
      </ul>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 13: ColBERT / Late Interaction -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="late">
  <h2>Late Interaction: ColBERT</h2>
  <p><strong>ColBERT</strong> (Khattab &amp; Zaharia, 2020) keeps <em>one embedding per token</em> rather than one per document, but still encodes the query and document independently so documents can be precomputed. The relevance score comes from a <strong>MaxSim</strong> operation: each query token finds its single best-matching document token, and those maxima are summed. Cross-token interaction is <em>deferred</em> to query time — hence "late interaction".</p>

  <div class="tr-eq">
    <div class="tr-eq-label">ColBERT MaxSim Scoring (Khattab &amp; Zaharia, 2020)</div>
    \[ S(q, d) = \sum_{i=1}^{|q|} \max_{j=1}^{|d|} \mathbf{e}_i^q \cdot \mathbf{e}_j^d \]
    <p style="font-size:0.8rem; color: var(--tr-text2); margin:0.5rem 0 0;">Each token embedding \(\mathbf{e}\) is an \(L_2\)-normalised vector of typically 128 dimensions. Documents can be indexed offline.</p>
  </div>

  <p><strong>ColBERTv2</strong> added residual compression and denoised supervision for more compact indexes. <strong>Jina-ColBERT-v2</strong> extended late interaction to long contexts and multilingual settings. <strong>PLAID</strong> tackles the efficiency bottleneck by pruning candidate tokens aggressively before the full MaxSim pass. <strong>SPLATE</strong> goes further, mapping ColBERTv2 token embeddings into a sparse vocabulary space to enable standard inverted-index retrieval as the first stage.</p>

  <div class="tr-callout tr-callout-info">
    <div class="tr-callout-head">Why MaxSim Generalises Better</div>
    <p>Single-vector retrieval forces the entire document meaning into one point. MaxSim allows each query token to find its own best evidence in the document independently. A query for "Q3 revenue excluding discontinued operations" can match different tokens against "Q3", "revenue", and "discontinued" separately, rather than averaging all three into a single direction.</p>
  </div>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Much finer-grained matching than single-vector</li>
        <li>Generalises better out-of-domain (strong BEIR scores)</li>
        <li>Token-level scores are partly interpretable</li>
        <li>Documents still precomputed — no cross-encoder latency</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>Much larger index (one vector per token vs. one per doc)</li>
        <li>Higher compute for token gathering and scoring</li>
        <li>At scale, best used as a top-k reranker, not first-stage</li>
      </ul>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════ -->
<!-- Section 14: SPLADE -->
<!-- ═══════════════════════════════════════════════════════════ -->
<div class="tr-section" id="sparse">
  <h2>Learned Sparse Retrieval: SPLADE</h2>
  <p>Dense retrieval abandoned the inverted index. <strong>SPLADE</strong> (Formal et al., 2021) asks: can we get neural semantics <em>while keeping</em> the index? Taking inspiration from BM25, it moves away from DPR-style dense embeddings and aims to bridge the interpretability of sparse vectors with neural training.</p>

  <h3>How It Works</h3>
  <p>SPLADE runs a standard BERT encoder over the input text, then reuses BERT's masked-language-model head to get logits over the entire vocabulary for each input token. A log-saturation function and sum-pooling collapse these per-token logits into a single sparse vector over the vocabulary:</p>

  <div class="tr-eq">
    <div class="tr-eq-label">SPLADE Sparse Vector (Formal et al., 2021)</div>
    \[ w_j = \sum_{i=1}^{L} \log\!\left(1 + \text{ReLU}(h_{ij})\right) \]
    <p style="font-size:0.8rem; color: var(--tr-text2); margin:0.5rem 0 0;">\(w_j\) = weight for vocabulary term \(j\) &nbsp;·&nbsp; \(h_{ij}\) = MLM logit for term \(j\) at position \(i\) &nbsp;·&nbsp; \(L\) = sequence length. Sparsity is encouraged by FLOPS regularisation during training.</p>
  </div>

  <p>The result is a sparse vector where <em>both query and document</em> words are weighted <strong>and expansion terms are added</strong>. A document about "automobiles" will also activate "car", "vehicle", "transport" — without anyone writing a synonym list. This is what vocabulary mismatch looks like when it's solved at index-build time.</p>

  <div class="tr-callout tr-callout-success">
    <div class="tr-callout-head">The Best of Both Worlds</div>
    <p>SPLADE runs on a standard inverted index — it needs no ANN search infrastructure. Latency is comparable to BM25 at similar sparsity levels. The index is interpretable: you can inspect exactly which terms fired and with what weight. And unlike BM25, it handles vocabulary mismatch via learned expansion. Related work includes <strong>SparseEmbed</strong>, which pairs sparse lexical representations with dense contextual embeddings per term.</p>
  </div>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Runs on standard inverted indexes — fast and scalable</li>
        <li>Interpretable: you can read the activated terms</li>
        <li>Handles vocabulary mismatch via expansion</li>
        <li>Keeps exact-term strength like BM25</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>Regularisation and term weighting need careful tuning</li>
        <li>Expansion enlarges the index vs. BM25</li>
        <li>Vocabulary-limited — less flexible for cross-lingual work</li>
        <li>Needs GPU training; slower to update than BM25</li>
      </ul>
    </div>
  </div>
</div>

<!-- Section 15: Hybrid Search & RRF -->
<div class="tr-section" id="hybrid">
  <h2>Hybrid Search &amp; Rank Fusion</h2>
  <p>Lexical and dense methods fail in different ways. BM25 misses synonyms; dense retrieval misses exact identifiers. The practical answer is to run both and fuse the results.</p>

  <div class="tr-eq">
    <div class="tr-eq-label">Reciprocal Rank Fusion (Cormack et al., 2009)</div>
    \[ \text{RRF}(d) = \sum_{r \in R} \frac{1}{k + \text{rank}_r(d)}, \quad k = 60 \]
    <p style="font-size:0.8rem; color: var(--tr-text2); margin:0.5rem 0 0;">\(R\) = set of rankers &nbsp;·&nbsp; \(k=60\) dampens top-rank outliers &nbsp;·&nbsp; no score calibration required</p>
  </div>

  <p>Setting \(k=60\) gives rank 1 a score of \(1/61 \approx 0.016\) and rank 100 a score of \(1/160 \approx 0.006\). The gap is deliberately small — this prevents any single very-confident ranker from dominating when the other disagrees. The alternative is weighted score fusion, which needs careful normalisation. RRF is the safer default and easily extends to three or more systems (BM25 + dense + SPLADE).</p>

  <div class="tr-proscons">
    <div class="tr-pros">
      <div class="tr-proscons-head">Strengths</div>
      <ul>
        <li>Robust across all query types</li>
        <li>Usually beats either method alone</li>
        <li>No score calibration needed</li>
      </ul>
    </div>
    <div class="tr-cons">
      <div class="tr-proscons-head">Limitations</div>
      <ul>
        <li>Two or more indexes to maintain</li>
        <li>Extra latency from running multiple retrievers</li>
        <li>Fusion weights need tuning for weighted variants</li>
      </ul>
    </div>
  </div>
</div>

<!-- Section 16: Reranking -->
<div class="tr-section" id="rerank">
  <h2>Reranking: Precision at the Top</h2>
  <p>The reranking stage now sits on top of nearly every serious system. In a 2026 benchmark on financial documents, hybrid retrieval plus neural reranking reached <strong>Recall@5 of 0.816</strong> and <strong>MRR@3 of 0.605</strong>, beating all single-stage methods by a large margin.</p>

  <div class="tr-table-wrap">
    <table class="tr-table">
      <thead><tr><th>Reranker Type</th><th>Mechanism</th><th>Latency</th><th>Quality</th><th>Examples</th></tr></thead>
      <tbody>
        <tr><td><strong>Cross-Encoder</strong></td><td>Query + doc through transformer jointly</td><td>High</td><td>Excellent</td><td>monoBERT, monoT5, MiniLM</td></tr>
        <tr><td><strong>Late-Interaction</strong></td><td>MaxSim over token embeddings</td><td>Medium</td><td>Very good</td><td>ColBERTv2, Jina-Reranker</td></tr>
        <tr><td><strong>LLM Pointwise</strong></td><td>LLM assigns relevance score per doc</td><td>Very high</td><td>Very good</td><td>GPT-4 as relevance judge</td></tr>
        <tr><td><strong>LLM Listwise</strong></td><td>LLM reorders a full candidate list</td><td>High</td><td>Excellent</td><td>RankGPT, RankVicuna</td></tr>
      </tbody>
    </table>
  </div>

  <div class="tr-callout tr-callout-spec">
    <div class="tr-callout-head">Highest ROI Move in a Pipeline</div>
    <p>Adding a cross-encoder reranker on top of BM25 is typically the single best improvement you can make. A well-tuned MiniLM-L6 is small enough to run on CPU, adds 20–100ms of latency per query, and can lift NDCG@10 by 10–30 points. Add it before you add a second retriever.</p>
  </div>
</div>

<!-- Section 17: LLMs & RAG -->
<div class="tr-section" id="rag">
  <h2>Retrieval for LLMs &amp; RAG</h2>
  <p>RAG made retrieval a first-class LLM component. Passages must now be self-contained enough to be useful as LLM context — not just relevant in isolation.</p>

  <h3>Chunking Strategies</h3>
  <div class="tr-card-grid">
    <div class="tr-inf" style="border-top-color: var(--tr-blue);">
      <div class="tr-inf-label" style="color: var(--tr-blue);">Fixed-Size Chunks</div>
      <div class="tr-inf-title">Simple baseline</div>
      <div class="tr-inf-body">Split on token count with overlap. Fast and predictable, but can break mid-sentence. Good starting point for most tasks.</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-purple);">
      <div class="tr-inf-label" style="color: var(--tr-purple);">Sentence-Window</div>
      <div class="tr-inf-title">Match small, return large</div>
      <div class="tr-inf-body">Index individual sentences for precise matching, then return the surrounding 2-5 sentences as context. Precise retrieval + coherent context.</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-green);">
      <div class="tr-inf-label" style="color: var(--tr-green);">Contextual Retrieval</div>
      <div class="tr-inf-title">LLM-enriched chunks</div>
      <div class="tr-inf-body">Use an LLM to prepend a brief context summary to each chunk before embedding. The 2026 financial benchmark found this gave the most consistent gains of any RAG technique tested.</div>
    </div>
  </div>

  <h3>Query Transformation</h3>
  <ul style="font-size:0.9rem; color: var(--tr-text); padding-left:1.4rem; margin-bottom:1rem;">
    <li><strong>Query rewriting:</strong> paraphrase to be more search-friendly before retrieval.</li>
    <li><strong>Multi-query:</strong> generate 3-5 paraphrases, retrieve for each, deduplicate and rerank.</li>
    <li><strong>HyDE:</strong> generate a hypothetical answer, embed it, retrieve against that. Good for abstract queries; limited benefit for precise numerical queries.</li>
    <li><strong>Query decomposition:</strong> break complex questions into sub-questions. Essential for multi-hop reasoning.</li>
  </ul>

  <h3>Agentic Multi-Step Retrieval</h3>
  <p>The most capable 2025-2026 systems make retrieval an agentic loop: decide when to search, decompose questions, run multiple retrieval rounds, and synthesise evidence iteratively. A TREC 2025 RAG track system combined BM25 and dense retrieval via RRF, used <strong>nugget-based query decomposition</strong> to maximise evidence coverage, applied ColBERT reranking, and fed retrieved evidence to a generator with inline citations.</p>

  <div class="tr-callout tr-callout-success">
    <div class="tr-callout-head">What Actually Helps in RAG (2026 Benchmark)</div>
    <p><strong>Contextual retrieval</strong> gave consistent gains across all methods. <strong>Hybrid retrieval + reranking</strong> was the strongest first stage. <strong>Query expansion methods</strong> (HyDE, multi-query) provided limited benefit for precise numerical queries — the extra LLM calls were not worth it for exact-match-heavy tasks. Evaluate on your own data first.</p>
  </div>
</div>

<!-- Section 18: Evaluation -->
<div class="tr-section" id="eval">
  <h2>Evaluation: Metrics &amp; Benchmarks</h2>

  <h3>Core Retrieval Metrics</h3>
  <div class="tr-table-wrap">
    <table class="tr-table">
      <thead><tr><th>Metric</th><th>What It Measures</th><th>When to Use</th></tr></thead>
      <tbody>
        <tr><td><strong>Precision@k</strong></td><td>Fraction of top-k results that are relevant: \(|\text{rel} \cap \text{top-}k|/k\)</td><td>When only the top-k shown to users matters</td></tr>
        <tr><td><strong>Recall@k</strong></td><td>Fraction of all relevant docs found in top-k: \(|\text{rel} \cap \text{top-}k|/|\text{rel}|\)</td><td>RAG pipelines — missing a doc = bad generation</td></tr>
        <tr><td><strong>MRR</strong></td><td>Mean Reciprocal Rank — position of first correct answer</td><td>QA where only the first hit matters</td></tr>
        <tr><td><strong>MAP</strong></td><td>Mean Average Precision — precision averaged across all recall levels</td><td>Multi-document retrieval; all relevant docs matter</td></tr>
        <tr><td><strong>nDCG@k</strong></td><td>Normalised Discounted Cumulative Gain — graded relevance with position discount</td><td>Graded labels (0, 1, 2, 3); position matters</td></tr>
      </tbody>
    </table>
  </div>

  <div class="tr-callout tr-callout-info">
    <div class="tr-callout-head">Recall@k Is the RAG Metric</div>
    <p>In RAG, a missed relevant document means the LLM never sees the evidence it needs. Recall@k (k=5, 10, 20) is the most load-bearing first-stage metric. Precision matters too — irrelevant documents waste context window and confuse the model — but recall is harder to fix downstream.</p>
  </div>

  <h3>Key Benchmarks</h3>
  <div class="tr-card-grid">
    <div class="tr-inf" style="border-top-color: var(--tr-blue);">
      <div class="tr-inf-label" style="color: var(--tr-blue);">MS MARCO</div>
      <div class="tr-inf-title">Standard Training Set</div>
      <div class="tr-inf-body">~500k real Bing queries with passage relevance labels. Training data for most neural retrieval models since 2018. Use MRR@10 for ranking, Recall@1000 for first-stage evaluation.</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-purple);">
      <div class="tr-inf-label" style="color: var(--tr-purple);">BEIR</div>
      <div class="tr-inf-title">Zero-Shot Generalisation</div>
      <div class="tr-inf-body">18 heterogeneous datasets: biomedical, financial, code, news. Models trained on MS MARCO evaluated without fine-tuning. Exposed how badly dense models degrade out-of-domain. BM25 beats many neural models on specialised domains.</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-green);">
      <div class="tr-inf-label" style="color: var(--tr-green);">MTEB / MMTEB</div>
      <div class="tr-inf-title">Embedding Leaderboard</div>
      <div class="tr-inf-body">56 datasets across retrieval, clustering, classification, reranking. MMTEB extends to multilingual settings. Standard leaderboard for embedding model selection.</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-orange);">
      <div class="tr-inf-label" style="color: var(--tr-orange);">TREC RAG Track</div>
      <div class="tr-inf-title">End-to-End RAG Eval</div>
      <div class="tr-inf-body">Since 2024: nugget-based metrics assess whether generated answers cover all relevant facts, not just whether retrieved passages are relevant. Closer to real-world usefulness.</div>
    </div>
  </div>

  <div class="tr-callout tr-callout-warning">
    <div class="tr-callout-head">Evaluate on Your Own Data</div>
    <p>BEIR and MTEB give a general picture, but domain-specific results differ sharply. The 2026 financial benchmark showed BM25 beating state-of-the-art dense retrieval on that domain. Build a labelled sample of 100-500 real queries, measure Recall@k and nDCG@10, and use that as your primary decision signal.</p>
  </div>
</div>

<!-- Section 19: State of the Art + Explorer -->
<div class="tr-section" id="state">
  <h2>The Current State of the Art</h2>
  <p>No single model wins everywhere. Leading production pipelines share a recognisable five-stage shape:</p>

  <div class="tr-pipeline">
    <div class="tr-pipeline-title">Modern Production Retrieval Pipeline (2025–2026)</div>
    <div class="tr-pipe-stages">
      <div class="tr-pipe-stage" style="border-color: var(--tr-blue);">
        <div class="tr-pipe-num" style="color: var(--tr-blue);">Stage 1</div>
        <div class="tr-pipe-name" style="color: var(--tr-blue);">Query Understanding</div>
        <div class="tr-pipe-desc">Rewrite, decompose, or expand the raw query before retrieval.</div>
        <div class="tr-pipe-tools">HyDE · Multi-query · LLM rewrite · Nugget decomposition</div>
      </div>
      <div class="tr-pipe-arrow">↓</div>
      <div class="tr-pipe-stage" style="border-color: var(--tr-green);">
        <div class="tr-pipe-num" style="color: var(--tr-green);">Stage 2</div>
        <div class="tr-pipe-name" style="color: var(--tr-green);">Multi-Signal First Stage</div>
        <div class="tr-pipe-desc">BM25 and/or SPLADE + dense bi-encoder, fused with RRF. Retrieves top-100 to top-1000 candidates in milliseconds.</div>
        <div class="tr-pipe-tools">BM25 · SPLADE · BGE / E5 · HNSW · RRF (k=60)</div>
      </div>
      <div class="tr-pipe-arrow">↓</div>
      <div class="tr-pipe-stage" style="border-color: var(--tr-purple);">
        <div class="tr-pipe-num" style="color: var(--tr-purple);">Stage 3</div>
        <div class="tr-pipe-name" style="color: var(--tr-purple);">Neural Reranking</div>
        <div class="tr-pipe-desc">Late-interaction or cross-encoder reranker on the top-50 to top-100 candidates.</div>
        <div class="tr-pipe-tools">MiniLM · monoT5 · ColBERTv2 · Jina-Reranker</div>
      </div>
      <div class="tr-pipe-arrow">↓</div>
      <div class="tr-pipe-stage" style="border-color: var(--tr-amber);">
        <div class="tr-pipe-num" style="color: var(--tr-amber);">Stage 4 (Optional)</div>
        <div class="tr-pipe-name" style="color: var(--tr-amber);">LLM Reranking</div>
        <div class="tr-pipe-desc">Listwise or pointwise LLM reranker for high-stakes or complex queries.</div>
        <div class="tr-pipe-tools">RankGPT · GPT-4 listwise · Claude relevance judge</div>
      </div>
      <div class="tr-pipe-arrow">↓</div>
      <div class="tr-pipe-stage" style="border-color: var(--tr-orange);">
        <div class="tr-pipe-num" style="color: var(--tr-orange);">Stage 5</div>
        <div class="tr-pipe-name" style="color: var(--tr-orange);">Context Construction &amp; Generation</div>
        <div class="tr-pipe-desc">Sentence-window or contextual expansion, then generation with inline citations.</div>
        <div class="tr-pipe-tools">Sentence-window · Contextual chunks · Citation grounding</div>
      </div>
    </div>
  </div>

  <h3>Head-to-Head Comparison</h3>
  <div class="tr-table-wrap">
    <table class="tr-table">
      <thead><tr><th>Approach</th><th>Matching</th><th>Index</th><th>Semantic</th><th>Exact Match</th><th>Speed</th><th>Complexity</th></tr></thead>
      <tbody>
        <tr><td><strong>BM25</strong></td><td>Exact terms + IDF</td><td>Inverted</td><td>Low</td><td>Excellent</td><td>Excellent</td><td>Low</td></tr>
        <tr><td><strong>SPLADE</strong></td><td>Weighted + expanded</td><td>Inverted (expanded)</td><td>Good</td><td>Good</td><td>Good</td><td>Medium</td></tr>
        <tr><td><strong>Dense bi-encoder</strong></td><td>Single vector cosine</td><td>ANN vector</td><td>Excellent</td><td>Poor</td><td>Good</td><td>Medium</td></tr>
        <tr><td><strong>ColBERT</strong></td><td>Token MaxSim</td><td>Multi-vector</td><td>Excellent</td><td>Good</td><td>Moderate</td><td>High</td></tr>
        <tr><td><strong>Cross-encoder</strong></td><td>Full joint attention</td><td>None (rerank)</td><td>Excellent</td><td>Good</td><td>Slow</td><td>Medium</td></tr>
        <tr><td><strong>LLM reranker</strong></td><td>Generative reasoning</td><td>None (rerank)</td><td>Excellent</td><td>Excellent</td><td>Very slow</td><td>High</td></tr>
        <tr><td><strong>Hybrid + rerank</strong></td><td>Combined</td><td>Inverted + ANN</td><td>Excellent</td><td>Excellent</td><td>Good</td><td>High</td></tr>
      </tbody>
    </table>
  </div>

  <h3>Technique Explorer</h3>
  <p>Click an approach to see its metric profile and best-fit use cases:</p>
  <div class="tr-explorer">
    <div class="tr-exp-tabs" id="tr-exp-tabs">
      <div class="tr-exp-tab active" onclick="trShowVar(0)">BM25</div>
      <div class="tr-exp-tab" onclick="trShowVar(1)">SPLADE</div>
      <div class="tr-exp-tab" onclick="trShowVar(2)">Dense</div>
      <div class="tr-exp-tab" onclick="trShowVar(3)">ColBERT</div>
      <div class="tr-exp-tab" onclick="trShowVar(4)">Cross-Encoder</div>
      <div class="tr-exp-tab" onclick="trShowVar(5)">Hybrid</div>
    </div>
    <div class="tr-exp-detail" id="tr-exp-detail"></div>
  </div>
</div>

<!-- Section 21: Lessons -->
<div class="tr-section" id="lessons">
  <h2>Lessons from 50 Years</h2>

  <div class="tr-quote">
    <blockquote>"The trend is consistent: cheap retrieval for recall, expensive reranking for precision. Each generation added a new stage rather than replacing the previous one."</blockquote>
    <div class="attr">— The through-line of text retrieval research, 1970–2026</div>
  </div>

  <div class="tr-card-grid">
    <div class="tr-inf" style="border-top-color: var(--tr-blue);">
      <div class="tr-inf-label" style="color: var(--tr-blue);">Lesson 1</div>
      <div class="tr-inf-title">BM25 Never Died</div>
      <div class="tr-inf-body">Hard to beat on entity-heavy, numeric, and specialised-domain queries. 30 years on, still the first component in every hybrid pipeline — and the cheapest part.</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-purple);">
      <div class="tr-inf-label" style="color: var(--tr-purple);">Lesson 2</div>
      <div class="tr-inf-title">Each Generation Fixed One Thing</div>
      <div class="tr-inf-body">TF-IDF fixed stopwords. BM25 fixed TF saturation and length bias. Dense fixed vocabulary mismatch. ColBERT fixed the single-vector bottleneck. SPLADE kept the index while adding semantics. No single fix solved everything.</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-green);">
      <div class="tr-inf-label" style="color: var(--tr-green);">Lesson 3</div>
      <div class="tr-inf-title">Cheap Recall, Expensive Precision</div>
      <div class="tr-inf-body">Spend milliseconds on a fast first stage for recall. Spend more on a slow reranker for precision on the shortlist. This decomposition has held across every generation since LTR.</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-orange);">
      <div class="tr-inf-label" style="color: var(--tr-orange);">Lesson 4</div>
      <div class="tr-inf-title">Evaluate on Your Domain</div>
      <div class="tr-inf-body">Build a labelled sample of 100-500 real queries. Measure Recall@k and nDCG@10. Generic leaderboard rankings are a starting point, not a decision — the financial-domain results prove it.</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-cyan);">
      <div class="tr-inf-label" style="color: var(--tr-cyan);">Lesson 5</div>
      <div class="tr-inf-title">Lexical and Semantic Are Complementary</div>
      <div class="tr-inf-body">Dense retrieval did not replace BM25 — it joined it. Hybrid search routinely beats either method alone because they fail on different queries. The question is not "BM25 or dense?" but "how should I weight them?"</div>
    </div>
    <div class="tr-inf" style="border-top-color: var(--tr-amber);">
      <div class="tr-inf-label" style="color: var(--tr-amber);">Lesson 6</div>
      <div class="tr-inf-title">RAG Changed the Requirements</div>
      <div class="tr-inf-body">Classical IR optimises ranking quality. RAG optimises context quality. Chunking strategy and document coherence matter as much as retrieval accuracy — a perfectly ranked but incoherent passage is useless to a language model.</div>
    </div>
  </div>

  <div class="tr-callout tr-callout-spec">
    <div class="tr-callout-head">The Convergence Happening Now</div>
    <p>Sparse and late-interaction methods are converging: SPLATE maps ColBERT token embeddings into a sparse vocabulary space, combining fine-grained matching with inverted-index efficiency. Instruction-tuned embedding models are converging toward general-purpose dense representations. And LLM rerankers are turning retrieval into a reasoning problem — where the question is not just "is this document relevant?" but "does this document contain the specific evidence needed to answer this question?"</p>
  </div>
</div>

</div><!-- /.tr-content -->
</div><!-- /.tr-layout -->
</div><!-- /.tr-wrap -->

<script>
(function(){
  var trVars = [
    { key:'BM25', title:'BM25 — The Lexical Gold Standard',
      desc:'Term frequency saturation plus length normalisation over an inverted index. No training data, no GPUs, no vector index. The default in Lucene, Elasticsearch, and OpenSearch for 30 years. Dominant for entity-heavy, numeric, and specialised-domain queries.',
      index:'Inverted index',
      bars:[
        {label:'Semantic ability',    val:12,  color:'var(--tr-purple)'},
        {label:'Exact-match strength',val:100, color:'var(--tr-blue)'},
        {label:'Query-time speed',    val:100, color:'var(--tr-green)'},
        {label:'OOD generalisation',  val:65,  color:'var(--tr-orange)'}
      ],
      meta:['No training needed','Fully interpretable','Lucene / ES / OpenSearch']
    },
    { key:'SPLADE', title:'SPLADE — Learned Sparse Retrieval',
      desc:"BERT's MLM head produces logits over the full vocabulary; log-saturation and aggregation yield a sparse vector with expansion terms. Runs on a standard inverted index but understands semantics. 'Car' activates 'vehicle' without a synonym list.",
      index:'Inverted index (expanded vocab)',
      bars:[
        {label:'Semantic ability',    val:72, color:'var(--tr-purple)'},
        {label:'Exact-match strength',val:85, color:'var(--tr-blue)'},
        {label:'Query-time speed',    val:80, color:'var(--tr-green)'},
        {label:'OOD generalisation',  val:72, color:'var(--tr-orange)'}
      ],
      meta:['GPU needed for training','Interpretable weights','Formal et al. 2021']
    },
    { key:'Dense', title:'Dense Bi-Encoder — Semantic First Stage',
      desc:'Two independent encoders compress query and passage into single dense vectors. Similarity is dot product. Documents precomputed and stored in an ANN index. Excels at paraphrase, natural-language questions, and cross-lingual queries. Struggles with exact identifiers.',
      index:'ANN vector index (HNSW / IVF)',
      bars:[
        {label:'Semantic ability',    val:90, color:'var(--tr-purple)'},
        {label:'Exact-match strength',val:35, color:'var(--tr-blue)'},
        {label:'Query-time speed',    val:72, color:'var(--tr-green)'},
        {label:'OOD generalisation',  val:55, color:'var(--tr-orange)'}
      ],
      meta:['Contrastive training','HNSW / IVF index','DPR, E5, BGE, GTE']
    },
    { key:'ColBERT', title:'ColBERT — Late Interaction',
      desc:'One 128-dim embedding per token. Query and document encoded independently (docs precomputed). MaxSim: each query token finds its best matching document token; scores summed. Finer-grained than single-vector; better out-of-domain generalisation. Large index footprint.',
      index:'Multi-vector token index',
      bars:[
        {label:'Semantic ability',    val:93, color:'var(--tr-purple)'},
        {label:'Exact-match strength',val:70, color:'var(--tr-blue)'},
        {label:'Query-time speed',    val:42, color:'var(--tr-green)'},
        {label:'OOD generalisation',  val:82, color:'var(--tr-orange)'}
      ],
      meta:['128-dim per token','PLAID efficiency layer','Khattab & Zaharia 2020']
    },
    { key:'Cross-Encoder', title:'Cross-Encoder — Full Joint Attention',
      desc:'Query and document concatenated through a transformer; every query token attends to every document token. Highest accuracy of any ranking model. Cannot be used for first-stage retrieval — no precomputation. Used as a reranker on top-50 to top-100 candidates.',
      index:'None — reranker only',
      bars:[
        {label:'Semantic ability',    val:98, color:'var(--tr-purple)'},
        {label:'Exact-match strength',val:80, color:'var(--tr-blue)'},
        {label:'Query-time speed',    val:12, color:'var(--tr-green)'},
        {label:'OOD generalisation',  val:88, color:'var(--tr-orange)'}
      ],
      meta:['No precomputation','Reranker only','MiniLM, monoT5, monoBERT']
    },
    { key:'Hybrid', title:'Hybrid + Rerank — The Production Default',
      desc:'BM25 (and/or SPLADE) plus dense bi-encoder, fused with RRF (k=60). A cross-encoder or ColBERT reranker scores the top-100. Robust across all query types and consistently outperforms any single method. The standard recommendation for production systems in 2025-2026.',
      index:'Inverted + ANN + (none for reranker)',
      bars:[
        {label:'Semantic ability',    val:95, color:'var(--tr-purple)'},
        {label:'Exact-match strength',val:95, color:'var(--tr-blue)'},
        {label:'Query-time speed',    val:58, color:'var(--tr-green)'},
        {label:'OOD generalisation',  val:90, color:'var(--tr-orange)'}
      ],
      meta:['BM25 + Dense + RRF','Cross-encoder reranker','2026 Recall@5 = 0.816']
    }
  ];

  window.trShowVar = function(i){
    var tabs = document.querySelectorAll('.tr-exp-tab');
    tabs.forEach(function(t){ t.classList.remove('active'); });
    tabs[i].classList.add('active');
    var v = trVars[i];
    var barsHtml = v.bars.map(function(b){
      return '<div class="tr-exp-bar-wrap">' +
        '<div class="tr-exp-bar-label"><span>'+b.label+'</span><span>'+b.val+'%</span></div>' +
        '<div class="tr-exp-bar-track"><div class="tr-exp-bar-fill" style="width:'+b.val+'%;background:'+b.color+';"></div></div>' +
        '</div>';
    }).join('');
    var metaHtml = v.meta.map(function(m){ return '<span>'+m+'</span>'; }).join('');
    document.getElementById('tr-exp-detail').innerHTML =
      '<div class="tr-variant">'+v.key+' &nbsp;&middot;&nbsp; Index: '+v.index+'</div>'+
      '<h4>'+v.title+'</h4>'+
      '<p>'+v.desc+'</p>'+
      '<div class="tr-exp-bars">'+barsHtml+'</div>'+
      '<div class="tr-exp-meta">'+metaHtml+'</div>';
  };
  window.trShowVar(0);
})();

// Sidebar toggle
(function(){
  var layout   = document.querySelector('.tr-layout');
  var closeBtn = document.getElementById('tr-close-btn');
  var openBtn  = document.getElementById('tr-open-btn');
  var HIDDEN   = 'tr-sidebar-hidden';

  function setSidebar(hide){
    if(hide){
      layout.classList.add(HIDDEN);
      if(openBtn) openBtn.classList.add('visible');
    } else {
      layout.classList.remove(HIDDEN);
      if(openBtn) openBtn.classList.remove('visible');
    }
    try { localStorage.setItem('tr-sidebar', hide ? '0' : '1'); } catch(e){}
  }

  // Restore from localStorage
  try {
    if(localStorage.getItem('tr-sidebar') === '0'){ setSidebar(true); }
  } catch(e){}

  if(closeBtn){ closeBtn.addEventListener('click', function(){ setSidebar(true); }); }
  if(openBtn){  openBtn.addEventListener('click',  function(){ setSidebar(false); }); }
})();

document.addEventListener('DOMContentLoaded', function(){
  var links = document.querySelectorAll('.tr-sidebar a');
  var sections = [];
  links.forEach(function(l){ var t = document.querySelector(l.getAttribute('href')); if(t) sections.push({el:t, link:l}); });
  if(!sections.length) return;
  function onScroll(){
    var scrollY = window.scrollY + 120;
    var active = sections[0];
    sections.forEach(function(s){ if(s.el.offsetTop <= scrollY) active = s; });
    links.forEach(function(l){ l.classList.remove('active'); });
    active.link.classList.add('active');
  }
  window.addEventListener('scroll', onScroll);
  onScroll();
});
</script>

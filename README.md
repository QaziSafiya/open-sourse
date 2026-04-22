# open-sourse
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Open Source: A Complete Beginner's Guide</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,700;1,9..144,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0e17;
    --surface: #111827;
    --surface2: #1a2235;
    --accent: #00e5b0;
    --accent2: #ff6b6b;
    --accent3: #ffd166;
    --text: #e8edf5;
    --muted: #7a8aa0;
    --border: #1e2d45;
    --code-bg: #0d1520;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    font-size: 16px;
    line-height: 1.7;
    overflow-x: hidden;
  }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 4rem 2rem;
    position: relative;
    background:
      radial-gradient(ellipse 80% 50% at 50% -10%, rgba(0,229,176,0.15) 0%, transparent 60%),
      radial-gradient(ellipse 60% 40% at 80% 80%, rgba(255,107,107,0.08) 0%, transparent 50%),
      var(--bg);
    overflow: hidden;
  }

  .hero::before {
    content: '';
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(0,229,176,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,229,176,0.04) 1px, transparent 1px);
    background-size: 60px 60px;
    pointer-events: none;
  }

  .tag {
    display: inline-block;
    background: rgba(0,229,176,0.12);
    border: 1px solid rgba(0,229,176,0.3);
    color: var(--accent);
    font-family: 'Space Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.15em;
    padding: 0.4rem 1rem;
    border-radius: 100px;
    margin-bottom: 2rem;
    text-transform: uppercase;
  }

  .hero h1 {
    font-family: 'Fraunces', serif;
    font-size: clamp(2.8rem, 8vw, 5.5rem);
    font-weight: 700;
    line-height: 1.1;
    max-width: 800px;
    margin-bottom: 1.5rem;
  }

  .hero h1 span {
    color: var(--accent);
    font-style: italic;
  }

  .hero p {
    font-size: 1.15rem;
    color: var(--muted);
    max-width: 560px;
    margin-bottom: 2.5rem;
  }

  .hero-meta {
    display: flex;
    gap: 2rem;
    font-family: 'Space Mono', monospace;
    font-size: 0.72rem;
    color: var(--muted);
    letter-spacing: 0.05em;
  }

  .hero-meta span { display: flex; align-items: center; gap: 0.4rem; }

  .scroll-hint {
    position: absolute;
    bottom: 2.5rem;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    color: var(--muted);
    font-size: 0.7rem;
    font-family: 'Space Mono', monospace;
    letter-spacing: 0.1em;
    animation: bounce 2s ease-in-out infinite;
  }

  @keyframes bounce {
    0%, 100% { transform: translateX(-50%) translateY(0); }
    50% { transform: translateX(-50%) translateY(8px); }
  }

  .scroll-hint .arrow { font-size: 1.2rem; color: var(--accent); }

  /* ARTICLE WRAPPER */
  .article {
    max-width: 860px;
    margin: 0 auto;
    padding: 5rem 2rem;
  }

  /* SECTION */
  .section {
    margin-bottom: 5rem;
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.6s ease, transform 0.6s ease;
  }

  .section.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .section-label {
    font-family: 'Space Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    color: var(--accent);
    text-transform: uppercase;
    margin-bottom: 0.8rem;
    display: flex;
    align-items: center;
    gap: 0.7rem;
  }

  .section-label::after {
    content: '';
    flex: 1;
    height: 1px;
    background: linear-gradient(to right, var(--border), transparent);
    max-width: 80px;
  }

  h2 {
    font-family: 'Fraunces', serif;
    font-size: clamp(1.8rem, 4vw, 2.6rem);
    font-weight: 700;
    line-height: 1.2;
    margin-bottom: 1.5rem;
    color: var(--text);
  }

  h3 {
    font-family: 'Fraunces', serif;
    font-size: 1.3rem;
    font-weight: 700;
    color: var(--text);
    margin: 2rem 0 0.8rem;
  }

  p { color: #c5cfe0; margin-bottom: 1.2rem; }

  strong { color: var(--text); font-weight: 500; }

  /* DIAGRAM BOXES */
  .diagram {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 2rem;
    margin: 2rem 0;
    position: relative;
    overflow: hidden;
  }

  .diagram::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: linear-gradient(to right, var(--accent), var(--accent2), var(--accent3));
  }

  .diagram-title {
    font-family: 'Space Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.15em;
    color: var(--accent);
    text-transform: uppercase;
    margin-bottom: 1.8rem;
  }

  /* FLOW DIAGRAMS */
  .flow {
    display: flex;
    flex-direction: column;
    gap: 0;
    align-items: flex-start;
  }

  .flow-row {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    width: 100%;
    flex-wrap: wrap;
  }

  .flow-node {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 0.7rem 1.1rem;
    font-size: 0.85rem;
    font-family: 'Space Mono', monospace;
    color: var(--text);
    position: relative;
    flex-shrink: 0;
    transition: border-color 0.2s;
  }

  .flow-node.green { border-color: rgba(0,229,176,0.5); color: var(--accent); background: rgba(0,229,176,0.06); }
  .flow-node.red   { border-color: rgba(255,107,107,0.5); color: var(--accent2); background: rgba(255,107,107,0.06); }
  .flow-node.yellow{ border-color: rgba(255,209,102,0.5); color: var(--accent3); background: rgba(255,209,102,0.06); }
  .flow-node.blue  { border-color: rgba(100,160,255,0.5); color: #64a0ff; background: rgba(100,160,255,0.06); }

  .flow-arrow {
    color: var(--muted);
    font-size: 1.1rem;
    flex-shrink: 0;
  }

  .flow-down {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0;
    margin: 0.4rem 0;
  }

  .flow-down-arrow {
    color: var(--accent);
    font-size: 1.3rem;
    line-height: 1;
    padding: 0.15rem 0;
  }

  /* CYCLE DIAGRAM */
  .cycle {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1rem;
    position: relative;
  }

  .cycle-node {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 1.2rem;
    text-align: center;
    position: relative;
  }

  .cycle-node .num {
    font-family: 'Space Mono', monospace;
    font-size: 1.6rem;
    font-weight: 700;
    line-height: 1;
    margin-bottom: 0.5rem;
  }

  .cycle-node .label {
    font-size: 0.78rem;
    font-family: 'Space Mono', monospace;
    color: var(--muted);
  }

  .cycle-node:nth-child(1) .num { color: var(--accent); }
  .cycle-node:nth-child(2) .num { color: var(--accent3); }
  .cycle-node:nth-child(3) .num { color: var(--accent2); }
  .cycle-node:nth-child(4) .num { color: #64a0ff; }
  .cycle-node:nth-child(5) .num { color: #b47fff; }
  .cycle-node:nth-child(6) .num { color: var(--accent); }

  .cycle-caption {
    text-align: center;
    margin-top: 1rem;
    font-size: 0.78rem;
    color: var(--muted);
    font-family: 'Space Mono', monospace;
  }

  /* STEPS */
  .steps { display: flex; flex-direction: column; gap: 1rem; }

  .step {
    display: flex;
    gap: 1.2rem;
    align-items: flex-start;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 1.2rem 1.4rem;
    transition: border-color 0.2s, transform 0.2s;
    cursor: default;
  }

  .step:hover {
    border-color: rgba(0,229,176,0.3);
    transform: translateX(4px);
  }

  .step-num {
    font-family: 'Space Mono', monospace;
    font-size: 0.7rem;
    font-weight: 700;
    color: var(--accent);
    background: rgba(0,229,176,0.1);
    border: 1px solid rgba(0,229,176,0.25);
    border-radius: 6px;
    width: 2rem;
    height: 2rem;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    margin-top: 0.1rem;
  }

  .step-content h4 {
    font-family: 'DM Sans', sans-serif;
    font-weight: 500;
    font-size: 0.95rem;
    color: var(--text);
    margin-bottom: 0.25rem;
  }

  .step-content p {
    font-size: 0.85rem;
    color: var(--muted);
    margin: 0;
  }

  /* CODE BLOCK */
  .code-block {
    background: var(--code-bg);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 1.2rem 1.5rem;
    margin: 1rem 0;
    font-family: 'Space Mono', monospace;
    font-size: 0.82rem;
    line-height: 1.8;
    overflow-x: auto;
    position: relative;
  }

  .code-block .code-label {
    position: absolute;
    top: 0.5rem;
    right: 0.8rem;
    font-size: 0.6rem;
    color: var(--muted);
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }

  .code-block .cmd { color: var(--accent); }
  .code-block .comment { color: var(--muted); }
  .code-block .git { color: var(--accent3); }
  .code-block .flag { color: var(--accent2); }

  /* BENEFITS GRID */
  .benefits-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1rem;
    margin: 1.5rem 0;
  }

  .benefit-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 1.4rem;
    transition: border-color 0.2s, transform 0.2s;
  }

  .benefit-card:hover {
    border-color: rgba(0,229,176,0.25);
    transform: translateY(-3px);
  }

  .benefit-card .icon {
    font-size: 1.6rem;
    margin-bottom: 0.7rem;
  }

  .benefit-card h4 {
    font-family: 'DM Sans', sans-serif;
    font-weight: 500;
    font-size: 0.9rem;
    color: var(--text);
    margin-bottom: 0.35rem;
  }

  .benefit-card p {
    font-size: 0.8rem;
    color: var(--muted);
    margin: 0;
    line-height: 1.5;
  }

  /* PROGRAMS */
  .programs-list {
    display: flex;
    flex-direction: column;
    gap: 0.7rem;
    margin: 1.5rem 0;
  }

  .program-item {
    display: flex;
    align-items: center;
    gap: 1rem;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 1rem 1.2rem;
    transition: border-color 0.2s;
  }

  .program-item:hover { border-color: rgba(255,209,102,0.3); }

  .program-item .dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    flex-shrink: 0;
  }

  .program-item:nth-child(1) .dot { background: var(--accent); }
  .program-item:nth-child(2) .dot { background: var(--accent3); }
  .program-item:nth-child(3) .dot { background: var(--accent2); }
  .program-item:nth-child(4) .dot { background: #64a0ff; }
  .program-item:nth-child(5) .dot { background: #b47fff; }

  .program-item .name {
    font-family: 'Space Mono', monospace;
    font-size: 0.82rem;
    color: var(--text);
    min-width: 220px;
  }

  .program-item .desc {
    font-size: 0.82rem;
    color: var(--muted);
  }

  /* CALLOUT */
  .callout {
    background: rgba(0,229,176,0.06);
    border: 1px solid rgba(0,229,176,0.2);
    border-left: 3px solid var(--accent);
    border-radius: 0 10px 10px 0;
    padding: 1.2rem 1.5rem;
    margin: 1.5rem 0;
    font-size: 0.9rem;
    color: #a8f0de;
  }

  .callout strong { color: var(--accent); }

  /* GIT FLOW DIAGRAM */
  .git-flow {
    display: flex;
    flex-direction: column;
    gap: 0.8rem;
  }

  .git-row {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    flex-wrap: wrap;
  }

  .git-box {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.55rem 0.9rem;
    font-family: 'Space Mono', monospace;
    font-size: 0.75rem;
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .git-box .dot2 {
    width: 7px; height: 7px;
    border-radius: 50%;
  }

  .git-box.local .dot2 { background: var(--accent3); }
  .git-box.remote .dot2 { background: var(--accent2); }
  .git-box.main .dot2 { background: var(--accent); }
  .git-box.branch .dot2 { background: #64a0ff; }

  .git-cmd {
    font-family: 'Space Mono', monospace;
    font-size: 0.72rem;
    color: var(--accent);
    background: rgba(0,229,176,0.08);
    border: 1px solid rgba(0,229,176,0.18);
    border-radius: 5px;
    padding: 0.35rem 0.65rem;
  }

  .git-arrow { color: var(--muted); font-size: 0.9rem; }

  /* FINAL QUOTE */
  .final-quote {
    text-align: center;
    padding: 4rem 2rem;
    background:
      radial-gradient(ellipse 70% 50% at 50% 100%, rgba(0,229,176,0.1) 0%, transparent 60%),
      var(--surface);
    border-top: 1px solid var(--border);
    margin-top: 4rem;
  }

  .final-quote blockquote {
    font-family: 'Fraunces', serif;
    font-style: italic;
    font-size: clamp(1.4rem, 3vw, 2rem);
    color: var(--text);
    max-width: 620px;
    margin: 0 auto 1.5rem;
    line-height: 1.4;
  }

  .final-quote .author {
    font-family: 'Space Mono', monospace;
    font-size: 0.72rem;
    color: var(--accent);
    letter-spacing: 0.1em;
  }

  /* DIVIDER */
  .divider {
    height: 1px;
    background: linear-gradient(to right, transparent, var(--border), transparent);
    margin: 3rem 0;
  }

  /* RESPONSIVE */
  @media (max-width: 600px) {
    .cycle { grid-template-columns: repeat(2, 1fr); }
    .benefits-grid { grid-template-columns: 1fr; }
    .program-item .name { min-width: unset; }
    .flow-row { flex-direction: column; align-items: flex-start; }
    .flow-arrow { transform: rotate(90deg); }
  }
</style>
</head>
<body>

<!-- HERO -->
<section class="hero">
  <div class="tag">✦ Beginner's Guide · Open Source</div>
  <h1>The World Runs on <span>Open Source.</span> Here's How to Be Part of It.</h1>
  <p>A complete, visual guide for tech students — from "what is it?" to your very first Pull Request.</p>
  <div class="hero-meta">
    <span>🕐 15 min read</span>
    <span>⚡ Beginner Friendly</span>
    <span>🛠 Practical & Visual</span>
  </div>
  <div class="scroll-hint">
    <span>SCROLL</span>
    <span class="arrow">↓</span>
  </div>
</section>

<!-- ARTICLE -->
<main class="article">

  <!-- WHAT IS OPEN SOURCE -->
  <section class="section">
    <div class="section-label">01 · Foundation</div>
    <h2>What is Open Source?</h2>
    <p>Open source software is code that is publicly available — anyone can <strong>view, use, modify, and distribute</strong> it. Unlike proprietary software locked inside a company, open source belongs to the world.</p>
    <p><strong>Simple way to think about it:</strong> Imagine a recipe that anyone can read, improve, and share. That's open source — but for code.</p>

    <div class="diagram">
      <div class="diagram-title">⟶ Proprietary vs Open Source</div>
      <div style="display:grid; grid-template-columns:1fr 1fr; gap:1rem;">
        <div style="background:rgba(255,107,107,0.06); border:1px solid rgba(255,107,107,0.2); border-radius:10px; padding:1.2rem;">
          <div style="font-family:'Space Mono',monospace; font-size:0.72rem; color:var(--accent2); margin-bottom:0.7rem; letter-spacing:0.1em;">🔒 PROPRIETARY</div>
          <div style="font-size:0.82rem; color:var(--muted); line-height:1.8;">
            ✗ Code is hidden<br>
            ✗ Only company controls it<br>
            ✗ Limited customization<br>
            ✗ Pay to use (mostly)<br>
            <span style="color:#c5cfe0;">Examples: Windows, Adobe Photoshop</span>
          </div>
        </div>
        <div style="background:rgba(0,229,176,0.06); border:1px solid rgba(0,229,176,0.2); border-radius:10px; padding:1.2rem;">
          <div style="font-family:'Space Mono',monospace; font-size:0.72rem; color:var(--accent); margin-bottom:0.7rem; letter-spacing:0.1em;">🌍 OPEN SOURCE</div>
          <div style="font-size:0.82rem; color:var(--muted); line-height:1.8;">
            ✓ Code is public<br>
            ✓ Community drives it<br>
            ✓ Fully customizable<br>
            ✓ Free to use<br>
            <span style="color:#c5cfe0;">Examples: Linux, VS Code, React</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- HOW IT WORKS -->
  <section class="section">
    <div class="section-label">02 · The Ecosystem</div>
    <h2>How Does Open Source Actually Work?</h2>
    <p>The open source model is a continuous cycle of contribution, review, and improvement — powered by developers around the world.</p>

    <div class="diagram">
      <div class="diagram-title">⟳ The Open Source Collaboration Cycle</div>
      <div class="cycle">
        <div class="cycle-node">
          <div class="num">01</div>
          <div class="label">Maintainer publishes code on GitHub</div>
        </div>
        <div class="cycle-node">
          <div class="num">02</div>
          <div class="label">Community finds bugs / suggests features</div>
        </div>
        <div class="cycle-node">
          <div class="num">03</div>
          <div class="label">Developer forks & works on a fix</div>
        </div>
        <div class="cycle-node">
          <div class="num">04</div>
          <div class="label">Raises a Pull Request (PR)</div>
        </div>
        <div class="cycle-node">
          <div class="num">05</div>
          <div class="label">Maintainer reviews & merges</div>
        </div>
        <div class="cycle-node">
          <div class="num">06</div>
          <div class="label">Software improves — cycle repeats</div>
        </div>
      </div>
      <div class="cycle-caption">This loop runs thousands of times daily across millions of projects.</div>
    </div>

    <div class="callout">
      <strong>Key Term:</strong> This process is called <strong>collaborative development</strong> — the same model used by Linux (running 96% of servers), Android, and even VS Code.
    </div>
  </section>

  <div class="divider"></div>

  <!-- GIT & GITHUB -->
  <section class="section">
    <div class="section-label">03 · The Tooling</div>
    <h2>Git & GitHub — The Backbone</h2>
    <p>Before contributing, you need to understand two tools that power <em>all</em> of open source.</p>

    <div class="diagram">
      <div class="diagram-title">⟶ Git vs GitHub — What's the Difference?</div>
      <div style="display:grid; grid-template-columns:1fr 1fr; gap:1rem; margin-bottom:1.5rem;">
        <div style="background:rgba(255,209,102,0.06); border:1px solid rgba(255,209,102,0.2); border-radius:10px; padding:1.2rem;">
          <div style="font-family:'Space Mono',monospace; font-size:0.72rem; color:var(--accent3); margin-bottom:0.7rem;">🔧 GIT</div>
          <div style="font-size:0.83rem; color:var(--muted); line-height:1.8;">
            A <strong style="color:#c5cfe0;">tool</strong> installed on your computer.<br>
            Tracks every change you make to code.<br>
            Like "save history" for your entire project.
          </div>
        </div>
        <div style="background:rgba(100,160,255,0.06); border:1px solid rgba(100,160,255,0.2); border-radius:10px; padding:1.2rem;">
          <div style="font-family:'Space Mono',monospace; font-size:0.72rem; color:#64a0ff; margin-bottom:0.7rem;">☁ GITHUB</div>
          <div style="font-size:0.83rem; color:var(--muted); line-height:1.8;">
            A <strong style="color:#c5cfe0;">platform</strong> on the internet.<br>
            Hosts your Git repositories online.<br>
            Like Google Drive — but for code.
          </div>
        </div>
      </div>
    </div>

    <h3>How Git Works — The Complete Flow</h3>
    <p>Here's what happens from "writing code on your laptop" to "it's live in the project":</p>

    <div class="diagram">
      <div class="diagram-title">⟶ Git Workflow: Local → Remote</div>
      <div class="git-flow">
        <div class="git-row">
          <div class="git-box local"><span class="dot2"></span> Your Computer (Working Directory)</div>
          <div class="git-arrow">──</div>
          <div class="git-cmd">git add .</div>
          <div class="git-arrow">──▶</div>
          <div class="git-box local"><span class="dot2"></span> Staging Area</div>
        </div>
        <div style="padding-left:1rem; color:var(--muted); font-size:0.75rem; font-family:'Space Mono',monospace;">↳ You select which changes to save</div>

        <div class="git-row" style="margin-top:0.8rem;">
          <div class="git-box local"><span class="dot2"></span> Staging Area</div>
          <div class="git-arrow">──</div>
          <div class="git-cmd">git commit -m "fix"</div>
          <div class="git-arrow">──▶</div>
          <div class="git-box main"><span class="dot2"></span> Local Repository</div>
        </div>
        <div style="padding-left:1rem; color:var(--muted); font-size:0.75rem; font-family:'Space Mono',monospace;">↳ Creates a snapshot with a message</div>

        <div class="git-row" style="margin-top:0.8rem;">
          <div class="git-box main"><span class="dot2"></span> Local Repository</div>
          <div class="git-arrow">──</div>
          <div class="git-cmd">git push</div>
          <div class="git-arrow">──▶</div>
          <div class="git-box remote"><span class="dot2"></span> GitHub (Remote)</div>
        </div>
        <div style="padding-left:1rem; color:var(--muted); font-size:0.75rem; font-family:'Space Mono',monospace;">↳ Your changes are now online</div>

        <div class="git-row" style="margin-top:0.8rem;">
          <div class="git-box remote"><span class="dot2"></span> GitHub (Remote)</div>
          <div class="git-arrow">──</div>
          <div class="git-cmd">git pull</div>
          <div class="git-arrow">──▶</div>
          <div class="git-box main"><span class="dot2"></span> Local Repository</div>
        </div>
        <div style="padding-left:1rem; color:var(--muted); font-size:0.75rem; font-family:'Space Mono',monospace;">↳ Get latest changes from others</div>
      </div>
    </div>

    <h3>Branching — How Teams Work Together Without Conflict</h3>
    <div class="diagram">
      <div class="diagram-title">⟶ Branch Model</div>
      <div style="font-family:'Space Mono',monospace; font-size:0.78rem; line-height:2.2; color:var(--muted);">
        <span style="color:var(--accent);">main</span>&nbsp;&nbsp;&nbsp;&nbsp;●───────────────────────────────●  <span style="color:var(--muted); font-size:0.7rem;">(stable, production)</span><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;╲&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;╱<br>
        <span style="color:#64a0ff;">feature</span>&nbsp;&nbsp;&nbsp;●────●────●────●────●  <span style="color:var(--muted); font-size:0.7rem;">(your work)</span>
      </div>
      <div style="margin-top:1rem; font-size:0.82rem; color:var(--muted);">
        You create a <span style="color:#64a0ff; font-family:'Space Mono',monospace;">feature branch</span> → work there safely → merge back to <span style="color:var(--accent); font-family:'Space Mono',monospace;">main</span> when ready. The main branch is never broken.
      </div>
    </div>

    <h3>Essential Commands (Beginner Level)</h3>
    <div class="code-block">
      <span class="code-label">bash</span>
      <div><span class="comment"># 1. Copy a repo to your computer</span></div>
      <div><span class="git">git</span> <span class="cmd">clone</span> https://github.com/user/repo.git</div>
      <br>
      <div><span class="comment"># 2. Create and switch to a new branch</span></div>
      <div><span class="git">git</span> <span class="cmd">checkout</span> <span class="flag">-b</span> my-fix</div>
      <br>
      <div><span class="comment"># 3. Stage your changes</span></div>
      <div><span class="git">git</span> <span class="cmd">add</span> .</div>
      <br>
      <div><span class="comment"># 4. Save a snapshot with a message</span></div>
      <div><span class="git">git</span> <span class="cmd">commit</span> <span class="flag">-m</span> "fix: corrected typo in README"</div>
      <br>
      <div><span class="comment"># 5. Upload to GitHub</span></div>
      <div><span class="git">git</span> <span class="cmd">push</span> origin my-fix</div>
      <br>
      <div><span class="comment"># 6. Get latest updates from the project</span></div>
      <div><span class="git">git</span> <span class="cmd">pull</span> origin main</div>
    </div>
  </section>

  <div class="divider"></div>

  <!-- HOW TO CONTRIBUTE -->
  <section class="section">
    <div class="section-label">04 · Getting Started</div>
    <h2>How to Make Your First Contribution</h2>
    <p>Follow this flow from finding a project to getting your code merged.</p>

    <div class="diagram">
      <div class="diagram-title">⟶ Contribution Flow: Step by Step</div>
      <div class="flow">
        <div class="flow-row">
          <div class="flow-node green">🔍 Find a Project</div>
          <div class="flow-arrow">→</div>
          <div class="flow-node blue">🍴 Fork It</div>
          <div class="flow-arrow">→</div>
          <div class="flow-node yellow">⬇ Clone Locally</div>
        </div>
        <div style="padding:0.5rem 0 0.5rem 2rem; color:var(--muted); font-size:0.72rem; font-family:'Space Mono',monospace;">
          ↓
        </div>
        <div class="flow-row">
          <div class="flow-node yellow">🌿 Create Branch</div>
          <div class="flow-arrow">→</div>
          <div class="flow-node blue">✏ Make Changes</div>
          <div class="flow-arrow">→</div>
          <div class="flow-node green">💾 Commit & Push</div>
        </div>
        <div style="padding:0.5rem 0 0.5rem 2rem; color:var(--muted); font-size:0.72rem; font-family:'Space Mono',monospace;">
          ↓
        </div>
        <div class="flow-row">
          <div class="flow-node green">📬 Open Pull Request</div>
          <div class="flow-arrow">→</div>
          <div class="flow-node yellow">👀 Review & Discussion</div>
          <div class="flow-arrow">→</div>
          <div class="flow-node red">🎉 Merged!</div>
        </div>
      </div>
    </div>

    <div class="steps" style="margin-top:2rem;">
      <div class="step">
        <div class="step-num">01</div>
        <div class="step-content">
          <h4>Learn the Basics First</h4>
          <p>HTML/CSS/JS for frontend. Python or C++ for backend/DSA. Git and GitHub are non-negotiable for both.</p>
        </div>
      </div>
      <div class="step">
        <div class="step-num">02</div>
        <div class="step-content">
          <h4>Set Up Your GitHub Profile</h4>
          <p>Add a README, bio, and profile picture. This is your developer identity — make it count.</p>
        </div>
      </div>
      <div class="step">
        <div class="step-num">03</div>
        <div class="step-content">
          <h4>Find Beginner-Friendly Issues</h4>
          <p>Search for labels like <code style="font-family:'Space Mono',monospace; background:var(--surface2); padding:0.1rem 0.4rem; border-radius:4px; font-size:0.78rem; color:var(--accent);">good first issue</code>, <code style="font-family:'Space Mono',monospace; background:var(--surface2); padding:0.1rem 0.4rem; border-radius:4px; font-size:0.78rem; color:var(--accent);">beginner friendly</code>, or <code style="font-family:'Space Mono',monospace; background:var(--surface2); padding:0.1rem 0.4rem; border-radius:4px; font-size:0.78rem; color:var(--accent);">first timers only</code> on GitHub.</p>
        </div>
      </div>
      <div class="step">
        <div class="step-num">04</div>
        <div class="step-content">
          <h4>Fork → Clone → Branch → Code</h4>
          <p>Never push directly to the main branch. Always work on your own branch and open a PR.</p>
        </div>
      </div>
      <div class="step">
        <div class="step-num">05</div>
        <div class="step-content">
          <h4>Open a Pull Request</h4>
          <p>Write a clear description of what you changed and why. Be open to feedback — that's how you grow.</p>
        </div>
      </div>
    </div>
  </section>

  <div class="divider"></div>

  <!-- BENEFITS -->
  <section class="section">
    <div class="section-label">05 · Why It Matters</div>
    <h2>Why Every Tech Student Should Contribute</h2>
    <div class="benefits-grid">
      <div class="benefit-card">
        <div class="icon">⚡</div>
        <h4>Skill Growth</h4>
        <p>Work on real codebases, not toy projects. Your skills compound faster.</p>
      </div>
      <div class="benefit-card">
        <div class="icon">💼</div>
        <h4>Resume Power</h4>
        <p>A merged PR to a known project is worth more than 10 certificates.</p>
      </div>
      <div class="benefit-card">
        <div class="icon">🌐</div>
        <h4>Global Network</h4>
        <p>Connect with developers from Google, Meta, Microsoft, and beyond.</p>
      </div>
      <div class="benefit-card">
        <div class="icon">🔍</div>
        <h4>Code Review</h4>
        <p>Get your code reviewed by senior engineers — free mentorship.</p>
      </div>
      <div class="benefit-card">
        <div class="icon">🎓</div>
        <h4>Internship Paths</h4>
        <p>GSoC, Outreachy, and MLH Fellowship open doors to stipends and jobs.</p>
      </div>
      <div class="benefit-card">
        <div class="icon">🚀</div>
        <h4>Confidence</h4>
        <p>Seeing your code in a real product used by thousands — priceless.</p>
      </div>
    </div>
  </section>

  <!-- PROGRAMS -->
  <section class="section">
    <div class="section-label">06 · Opportunities</div>
    <h2>Open Source Programs for Students</h2>
    <p>These programs are structured to help beginners enter the open source world — some even offer <strong>paid stipends</strong>.</p>
    <div class="programs-list">
      <div class="program-item">
        <div class="dot"></div>
        <div class="name">GSoC — Google Summer of Code</div>
        <div class="desc">Google-sponsored, 3-month paid internship contributing to open source orgs.</div>
      </div>
      <div class="program-item">
        <div class="dot"></div>
        <div class="name">GirlScript Summer of Code</div>
        <div class="desc">Indian open source program, beginner friendly, great for first contributions.</div>
      </div>
      <div class="program-item">
        <div class="dot"></div>
        <div class="name">Hacktoberfest</div>
        <div class="desc">Annual October event by DigitalOcean — contribute 4 PRs, get swag.</div>
      </div>
      <div class="program-item">
        <div class="dot"></div>
        <div class="name">Outreachy</div>
        <div class="desc">Paid internships for underrepresented groups in tech.</div>
      </div>
      <div class="program-item">
        <div class="dot"></div>
        <div class="name">MLH Fellowship</div>
        <div class="desc">Major League Hacking's 12-week open source fellowship with top mentors.</div>
      </div>
    </div>
  </section>

  <!-- RESOURCES -->
  <section class="section">
    <div class="section-label">07 · Resources</div>
    <h2>Where to Learn & Find Projects</h2>
    <div style="display:grid; grid-template-columns:1fr 1fr; gap:1rem; margin:1.5rem 0;">
      <div class="diagram" style="margin:0;">
        <div class="diagram-title">📚 Learning Git</div>
        <div style="font-size:0.83rem; color:var(--muted); line-height:2;">
          → GitHub Docs (docs.github.com)<br>
          → FreeCodeCamp Git Tutorials<br>
          → YouTube: "Git for Beginners"<br>
          → Atlassian Git Tutorials
        </div>
      </div>
      <div class="diagram" style="margin:0;">
        <div class="diagram-title">🔍 Finding Projects</div>
        <div style="font-size:0.83rem; color:var(--muted); line-height:2;">
          → github.com/explore<br>
          → firstcontributions.github.io<br>
          → up-for-grabs.net<br>
          → goodfirstissue.dev
        </div>
      </div>
    </div>
  </section>

  <!-- FINAL ADVICE -->
  <section class="section">
    <div class="section-label">08 · Mindset</div>
    <h2>Final Advice Before You Start</h2>
    <div class="steps">
      <div class="step">
        <div class="step-num" style="background:rgba(255,107,107,0.1); border-color:rgba(255,107,107,0.25); color:var(--accent2);">✦</div>
        <div class="step-content">
          <h4>Start Small — Don't Fear Big Projects</h4>
          <p>Fix a typo. Improve docs. Add a comment. Your first PR doesn't need to change the world.</p>
        </div>
      </div>
      <div class="step">
        <div class="step-num" style="background:rgba(255,209,102,0.1); border-color:rgba(255,209,102,0.25); color:var(--accent3);">✦</div>
        <div class="step-content">
          <h4>Imperfect First, Perfect Later</h4>
          <p>Your first PR will not be perfect. Submit it anyway. Feedback makes it better — that's the point.</p>
        </div>
      </div>
      <div class="step">
        <div class="step-num" style="background:rgba(0,229,176,0.1); border-color:rgba(0,229,176,0.25); color:var(--accent);">✦</div>
        <div class="step-content">
          <h4>Quality Over Quantity</h4>
          <p>One well-thought-out PR beats ten rushed ones. Maintainers remember contributors who are careful.</p>
        </div>
      </div>
      <div class="step">
        <div class="step-num" style="background:rgba(100,160,255,0.1); border-color:rgba(100,160,255,0.25); color:#64a0ff;">✦</div>
        <div class="step-content">
          <h4>Ask for Help Openly</h4>
          <p>Open source communities are welcoming. Comment on issues, ask questions. No one started knowing everything.</p>
        </div>
      </div>
    </div>
  </section>

</main>

<!-- FINAL QUOTE -->
<footer class="final-quote">
  <blockquote>"Open source is not just coding — it's learning, collaboration, and growth. And the best time to begin is right now."</blockquote>
  <div class="author">✦ This is Your Moment to Contribute</div>
</footer>

<script>
  // Intersection Observer for scroll animations
  const sections = document.querySelectorAll('.section');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        // Stagger child steps
        const steps = entry.target.querySelectorAll('.step, .benefit-card, .program-item');
        steps.forEach((el, i) => {
          el.style.transitionDelay = `${i * 0.07}s`;
        });
      }
    });
  }, { threshold: 0.1 });

  sections.forEach(s => observer.observe(s));
</script>
</body>
</html>

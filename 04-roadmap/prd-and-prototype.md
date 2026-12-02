# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** _(not filled in)_
- **My finalized Must-Haves (after overriding the AI):** _(not filled in)_
- **What I demoted from Must → Should/Won't, and why:** _(not filled in)_
- **One thing my PRD makes explicit that a vague brief would have missed:** _(not filled in)_
- **Where the prototype revealed a gap in my PRD logic (what I updated):** _(not filled in)_
- **My shareable prototype URL:** _(not filled in)_


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>StreamLine Spotlight Roadmap</title>
<style>
:root{
  --bg:#0f172a;
  --surface:#111827;
  --card:#1f2937;
  --text:#f8fafc;
  --muted:#94a3b8;
  --border:#334155;

  --quick:#22c55e;
  --major:#3b82f6;
  --fill:#f59e0b;
  --sink:#ef4444;

  --now:#2563eb;
  --next:#7c3aed;
  --later:#475569;
  --cut:#991b1b;
}

*{
  box-sizing:border-box;
}

body{
  margin:0;
  font-family:Inter,Segoe UI,Arial,sans-serif;
  background:linear-gradient(180deg,#0f172a 0%,#020617 100%);
  color:var(--text);
}

header{
  padding:32px;
  border-bottom:1px solid var(--border);
  background:rgba(15,23,42,.95);
  position:sticky;
  top:0;
  z-index:10;
  backdrop-filter:blur(8px);
}

h1{
  margin:0;
  font-size:2rem;
}

.subtitle{
  margin-top:8px;
  color:var(--muted);
}

.meta{
  display:flex;
  gap:12px;
  flex-wrap:wrap;
  margin-top:16px;
}

.meta-pill{
  padding:8px 12px;
  background:#1e293b;
  border:1px solid var(--border);
  border-radius:999px;
  color:var(--muted);
  font-size:.9rem;
}

.container{
  padding:24px;
}

.controls{
  display:flex;
  flex-wrap:wrap;
  gap:10px;
  margin-bottom:24px;
}

button{
  border:none;
  cursor:pointer;
  padding:10px 16px;
  border-radius:10px;
  background:#1e293b;
  color:white;
  transition:.2s;
}

button:hover{
  transform:translateY(-1px);
}

.board{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:20px;
}

.lane{
  border:1px solid var(--border);
  border-radius:18px;
  padding:18px;
  min-height:500px;
  background:rgba(15,23,42,.6);
}

.lane-header{
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:16px;
}

.lane-title{
  font-size:1.1rem;
  font-weight:700;
}

.count{
  color:var(--muted);
  font-size:.9rem;
}

.now .lane-title{color:#93c5fd;}
.next .lane-title{color:#c4b5fd;}
.later .lane-title{color:#cbd5e1;}

.card{
  background:var(--card);
  border:1px solid var(--border);
  border-radius:14px;
  padding:14px;
  margin-bottom:12px;
  transition:.2s ease;
}

.card:hover{
  transform:translateY(-2px);
  border-color:#60a5fa;
}

.card-top{
  display:flex;
  justify-content:space-between;
  align-items:flex-start;
  gap:10px;
}

.feature{
  font-weight:700;
  line-height:1.3;
}

.code{
  color:#60a5fa;
  font-size:.85rem;
}

.rationale{
  margin-top:10px;
  font-size:.94rem;
  color:#cbd5e1;
  line-height:1.45;
}

.badge{
  padding:6px 10px;
  border-radius:999px;
  font-size:.75rem;
  white-space:nowrap;
  font-weight:700;
}

.quick{background:rgba(34,197,94,.2);color:#86efac;}
.major{background:rgba(59,130,246,.2);color:#93c5fd;}
.fill{background:rgba(245,158,11,.2);color:#fcd34d;}
.sink{background:rgba(239,68,68,.2);color:#fca5a5;}

.cut-list{
  margin-top:32px;
  border:1px solid rgba(239,68,68,.3);
  border-radius:18px;
  padding:20px;
  background:rgba(127,29,29,.15);
}

.cut-title{
  color:#fca5a5;
  font-size:1.2rem;
  font-weight:700;
  margin-bottom:16px;
}

.cut-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
  gap:12px;
}

.cut-card{
  background:#1f2937;
  border:1px solid rgba(239,68,68,.2);
  border-radius:12px;
  padding:14px;
}

.cut-card h4{
  margin:0 0 8px;
}

.cut-card p{
  margin:0;
  color:#cbd5e1;
  font-size:.92rem;
}

.legend{
  margin-top:20px;
  display:flex;
  gap:10px;
  flex-wrap:wrap;
}

.legend span{
  padding:8px 12px;
  border-radius:999px;
  font-size:.85rem;
}

@media (max-width:1000px){
  .board{
    grid-template-columns:1fr;
  }
}
</style>
</head>
<body>

<header>
  <h1>🎯 StreamLine Spotlight Roadmap</h1>
  <div class="subtitle">
    Persona: <strong>The Overwhelmed Discoverer</strong> • Goal: Increase Start Playing Rate
  </div>

  <div class="meta">
    <div class="meta-pill">👥 Team: 2 Engineers + 1 Designer</div>
    <div class="meta-pill">📅 NOW = 3-Week Sprint</div>
    <div class="meta-pill">📈 Metric: Start Playing Rate</div>
    <div class="meta-pill">⚡ Focus: Reduce Discovery Friction</div>
  </div>
</header>

<div class="container">

  <div class="controls">
    <button onclick="expandAll()">Expand All</button>
    <button onclick="collapseAll()">Collapse All</button>
  </div>

  <div class="board">

    <!-- NOW -->
    <section class="lane now">
      <div class="lane-header">
        <div class="lane-title">NOW</div>
        <div class="count">2 Features</div>
      </div>

      <details class="card" open>
        <summary class="card-top">
          <div>
            <div class="code">A2</div>
            <div class="feature">Why You'll Love This Label</div>
          </div>
          <span class="badge quick">Quick Win</span>
        </summary>
        <div class="rationale">
          Helps overwhelmed users make faster viewing decisions by explaining why a title matches their taste, directly reducing decision paralysis.
        </div>
      </details>

      <details class="card" open>
        <summary class="card-top">
          <div>
            <div class="code">A5</div>
            <div class="feature">Personalized Spotlight Queue</div>
          </div>
          <span class="badge major">Major Project</span>
        </summary>
        <div class="rationale">
          Creates a highly relevant "Your Spotlight" experience tailored to the user's preferences, strongly supporting the Start Playing metric.
        </div>
      </details>

    </section>

    <!-- NEXT -->
    <section class="lane next">
      <div class="lane-header">
        <div class="lane-title">NEXT</div>
        <div class="count">1 Feature</div>
      </div>

      <details class="card" open>
        <summary class="card-top">
          <div>
            <div class="code">A1</div>
            <div class="feature">Spotlight Curated Rail</div>
          </div>
          <span class="badge quick">Quick Win</span>
        </summary>
        <div class="rationale">
          Editorially curated content reduces browsing fatigue and offers a simple path toward discovery without relying entirely on recommendation algorithms.
        </div>
      </details>

    </section>

    <!-- LATER -->
    <section class="lane later">
      <div class="lane-header">
        <div class="lane-title">LATER</div>
        <div class="count">2 Features</div>
      </div>

      <details class="card" open>
        <summary class="card-top">
          <div>
            <div class="code">A3</div>
            <div class="feature">Hidden Gem Badge</div>
          </div>
          <span class="badge fill">Fill-In</span>
        </summary>
        <div class="rationale">
          Encourages exploration of overlooked content, but delivers a smaller impact on playback conversion than personalization improvements.
        </div>
      </details>

      <details class="card" open>
        <summary class="card-top">
          <div>
            <div class="code">A6</div>
            <div class="feature">Spotlight Digest Email</div>
          </div>
          <span class="badge sink">Time Sinker</span>
        </summary>
        <div class="rationale">
          May improve awareness and retention, but sits outside the critical viewing moment where discovery friction occurs.
        </div>
      </details>

    </section>

  </div>

  <div class="cut-list">
    <div class="cut-title">✂️ Cut List</div>

    <div class="cut-grid">

      <div class="cut-card">
        <h4>A4 · Mood-Based Entry Point</h4>
        <p>Adds decision steps instead of removing them during content discovery.</p>
      </div>

      <div class="cut-card">
        <h4>A7 · Curator Profiles</h4>
        <p>Interesting engagement feature but weak connection to Start Playing.</p>
      </div>

      <div class="cut-card">
        <h4>A8 · Watch Party (Spotlight)</h4>
        <p>Very high effort with minimal value against current discovery goals.</p>
      </div>

      <div class="cut-card">
        <h4>A9 · Advanced Filter Engine</h4>
        <p>Optimizes for power users while increasing complexity for the target persona.</p>
      </div>

      <div class="cut-card">
        <h4>A10 · Offline Download (Spotlight)</h4>
        <p>Improves consumption after selection but does not solve discovery friction.</p>
      </div>

    </div>
  </div>

  <div class="legend">
    <span class="badge quick">Quick Win</span>
    <span class="badge major">Major Project</span>
    <span class="badge fill">Fill-In</span>
    <span class="badge sink">Time Sinker</span>
  </div>

</div>

<script>
function expandAll(){
  document.querySelectorAll("details").forEach(el => el.open = true);
}

function collapseAll(){
  document.querySelectorAll("details").forEach(el => el.open = false);
}
</script>

</body>
</html>

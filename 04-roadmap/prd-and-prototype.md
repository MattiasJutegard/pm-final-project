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

<img width="1892" height="947" alt="image" src="https://github.com/user-attachments/assets/4b450d37-20cd-4e5b-bd8c-18fce491e581" />




<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>StreamLine Spotlight Roadmap</title>
<style>
:root{
  --bg:#f6f8fb;
  --card:#ffffff;
  --text:#1f2937;
  --muted:#6b7280;
  --border:#e5e7eb;

  --now:#10b981;
  --next:#3b82f6;
  --later:#8b5cf6;

  --q-high:#16a34a;
  --q-medium:#f59e0b;
  --q-low:#64748b;
}

*{box-sizing:border-box;}
body{
  margin:0;
  font-family:Inter,Segoe UI,Arial,sans-serif;
  background:var(--bg);
  color:var(--text);
}

header{
  padding:32px 40px;
  background:#0f172a;
  color:white;
}

header h1{
  margin:0;
  font-size:2rem;
}

header p{
  margin:8px 0 0;
  opacity:.85;
}

.controls{
  padding:16px 40px;
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  background:white;
  border-bottom:1px solid var(--border);
  position:sticky;
  top:0;
  z-index:10;
}

button{
  border:none;
  padding:10px 14px;
  border-radius:10px;
  cursor:pointer;
  font-weight:600;
  background:#e5e7eb;
  transition:.2s;
}

button:hover{
  transform:translateY(-1px);
}

button.active{
  background:#111827;
  color:white;
}

.board{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:24px;
  padding:32px 40px;
}

.lane{
  min-height:500px;
}

.lane-header{
  display:flex;
  align-items:center;
  justify-content:space-between;
  margin-bottom:16px;
}

.lane-title{
  font-size:1.1rem;
  font-weight:800;
}

.count{
  background:white;
  border:1px solid var(--border);
  border-radius:999px;
  padding:4px 10px;
  font-size:.85rem;
}

.cards{
  display:flex;
  flex-direction:column;
  gap:14px;
}

.card{
  background:var(--card);
  border:1px solid var(--border);
  border-radius:16px;
  padding:16px;
  box-shadow:0 4px 18px rgba(0,0,0,.04);
  transition:.22s;
}

.card:hover{
  transform:translateY(-2px);
  box-shadow:0 10px 24px rgba(0,0,0,.08);
}

.card h3{
  margin:0 0 10px;
  font-size:1rem;
}

.meta{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:10px;
  margin-bottom:10px;
}

.badge{
  font-size:.75rem;
  font-weight:700;
  color:white;
  padding:6px 10px;
  border-radius:999px;
}

.high{background:var(--q-high);}
.medium{background:var(--q-medium);}
.low{background:var(--q-low);}

.rationale{
  color:var(--muted);
  line-height:1.45;
  font-size:.92rem;
}

.now .lane-title{color:var(--now);}
.next .lane-title{color:var(--next);}
.later .lane-title{color:var(--later);}

.section{
  padding:0 40px 40px;
}

.cut-list{
  background:white;
  border:1px solid var(--border);
  border-radius:18px;
  padding:22px;
}

.cut-list h2{
  margin-top:0;
}

.cut-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:12px;
}

.cut-item{
  border:1px dashed #cbd5e1;
  border-radius:12px;
  padding:12px;
  background:#fafafa;
}

.cut-item strong{
  display:block;
  margin-bottom:4px;
}

footer{
  text-align:center;
  color:var(--muted);
  padding:20px 30px 40px;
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
  <h1>📍 StreamLine Spotlight Roadmap</h1>
  <p>Team: 2 Engineers + 1 Designer • Interactive Product Prioritization</p>
</header>

<div class="controls">
  <button class="active" onclick="filterCards('all', this)">All</button>
  <button onclick="filterCards('high', this)">High Impact</button>
  <button onclick="filterCards('medium', this)">Medium Impact</button>
  <button onclick="filterCards('low', this)">Low Impact</button>
</div>

<div class="board">

  <section class="lane now">
    <div class="lane-header">
      <div class="lane-title">NOW</div>
      <div class="count">3-Week Sprint</div>
    </div>

    <div class="cards">

      <div class="card high-card" data-priority="high">
        <div class="meta">
          <h3>A2 · Why You'll Love This Label</h3>
          <span class="badge high">HIGH VALUE / LOW EFFORT</span>
        </div>
        <div class="rationale">
          Increases click-through and discovery by immediately explaining why a title appears in Spotlight. High user clarity with minimal implementation effort.
        </div>
      </div>

      <div class="card high-card" data-priority="high">
        <div class="meta">
          <h3>A5 · Personalized Spotlight Queue</h3>
          <span class="badge high">HIGH VALUE / HIGH CONFIDENCE</span>
        </div>
        <div class="rationale">
          Delivers the strongest personalization payoff while leveraging existing recommendation infrastructure. Directly supports engagement and retention goals.
        </div>
      </div>

    </div>
  </section>

  <section class="lane next">
    <div class="lane-header">
      <div class="lane-title">NEXT</div>
      <div class="count">Following 1-2 Sprints</div>
    </div>

    <div class="cards">

      <div class="card medium-card" data-priority="medium">
        <div class="meta">
          <h3>A1 · Spotlight Curated Rail</h3>
          <span class="badge medium">MEDIUM VALUE</span>
        </div>
        <div class="rationale">
          Establishes a dedicated Spotlight destination and improves visibility of curated content. Valuable foundation but less impactful than personalization work.
        </div>
      </div>

    </div>
  </section>

  <section class="lane later">
    <div class="lane-header">
      <div class="lane-title">LATER</div>
      <div class="count">Backlog</div>
    </div>

    <div class="cards">

      <div class="card medium-card" data-priority="medium">
        <div class="meta">
          <h3>A3 · Hidden Gem Badge</h3>
          <span class="badge medium">MEDIUM VALUE / EXPERIMENT</span>
        </div>
        <div class="rationale">
          Encourages exploration of under-discovered content but likely delivers incremental gains relative to current priorities.
        </div>
      </div>

      <div class="card low-card" data-priority="low">
        <div class="meta">
          <h3>A6 · Spotlight Digest Email</h3>
          <span class="badge low">LOWER PRIORITY</span>
        </div>
        <div class="rationale">
          Extends reach outside the product experience but introduces operational and engagement risks that should be validated later.
        </div>
      </div>

    </div>
  </section>

</div>

<section class="section">
  <div class="cut-list">
    <h2>✂️ Cut List</h2>
    <p>Features deliberately removed to protect focus, delivery speed, and team capacity.</p>

    <div class="cut-grid">

      <div class="cut-item">
        <strong>A4</strong>
        Mood-Based Entry Point
      </div>

      <div class="cut-item">
        <strong>A7</strong>
        Curator Profiles
      </div>

      <div class="cut-item">
        <strong>A8</strong>
        Watch Party (Spotlight)
      </div>

      <div class="cut-item">
        <strong>A9</strong>
        Advanced Filter Engine
      </div>

      <div class="cut-item">
        <strong>A10</strong>
        Offline Download (Spotlight)
      </div>

    </div>
  </div>
</section>

<footer>
  StreamLine Spotlight Roadmap • Single-File Interactive HTML
</footer>

<script>
function filterCards(priority, btn){
  document.querySelectorAll('.controls button')
    .forEach(b => b.classList.remove('active'));

  btn.classList.add('active');

  document.querySelectorAll('.card').forEach(card => {
    if(priority === 'all'){
      card.style.display = 'block';
    } else {
      card.style.display =
        card.dataset.priority === priority ? 'block' : 'none';
    }
  });
}
</script>

</body>
</html>

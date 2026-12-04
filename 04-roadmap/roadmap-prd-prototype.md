# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

_Future direction, key milestones, and phased execution over time._
<img width="1907" height="950" alt="image" src="https://github.com/user-attachments/assets/d341d401-32f8-4788-b749-2e183cebe0d5" />


_____

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

<img width="1892" height="947" alt="image" src="https://github.com/user-attachments/assets/2f59185b-7182-4935-b141-7769dc2b4b2d" />


_[screenshot or link to your prototype]_




<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>StreamLine Spotlight - Personalized Spotlight Queue</title>

<style>
:root{
  --bg:#0f172a;
  --surface:#111827;
  --card:#1f2937;
  --border:#334155;
  --primary:#3b82f6;
  --primary-light:#93c5fd;
  --text:#f8fafc;
  --muted:#94a3b8;
  --success:#22c55e;
}

*{
  box-sizing:border-box;
}

body{
  margin:0;
  font-family:Inter,Segoe UI,sans-serif;
  background:var(--bg);
  color:var(--text);
}

.screen{
  display:none;
  min-height:100vh;
}

.screen.active{
  display:block;
}

header{
  background:#0b1220;
  border-bottom:1px solid var(--border);
  padding:20px;
}

.logo{
  font-size:1.5rem;
  font-weight:700;
}

.sub{
  color:var(--muted);
  margin-top:5px;
}

.container{
  max-width:1200px;
  margin:auto;
  padding:24px;
}

.metric-bar{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:12px;
  margin-bottom:24px;
}

.metric{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:12px;
  padding:14px;
}

.metric-label{
  color:var(--muted);
  font-size:.85rem;
}

.metric-value{
  font-size:1.25rem;
  font-weight:700;
  margin-top:4px;
}

.hero{
  padding:24px;
  margin-bottom:24px;
  border-radius:18px;
  background:linear-gradient(135deg,#1e3a8a,#172554);
}

.hero h1{
  margin-top:0;
}

.activity-panel{
  margin-bottom:24px;
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:18px;
  padding:20px;
}

.activity-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:16px;
}

.activity-card{
  background:var(--card);
  padding:16px;
  border-radius:12px;
}

.activity-card ul{
  padding-left:18px;
}

.activity-card li{
  margin-bottom:8px;
  color:#cbd5e1;
}

.queue-header{
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:16px;
}

.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:16px;
}

.card{
  background:var(--card);
  border:1px solid var(--border);
  border-radius:16px;
  overflow:hidden;
  transition:.2s;
}

.card:hover{
  transform:translateY(-3px);
}

.poster{
  height:140px;
  display:flex;
  justify-content:center;
  align-items:center;
  background:linear-gradient(135deg,#2563eb,#7c3aed);
  font-size:1.1rem;
  font-weight:700;
}

.content{
  padding:14px;
}

.tag{
  display:inline-block;
  background:#172554;
  color:#93c5fd;
  padding:4px 8px;
  border-radius:999px;
  font-size:.75rem;
  margin-bottom:10px;
}

.title{
  font-size:1.05rem;
  font-weight:700;
}

.reason{
  margin-top:10px;
  min-height:60px;
  color:#cbd5e1;
  font-size:.92rem;
}

.actions{
  display:flex;
  gap:10px;
  margin-top:14px;
}

button{
  border:none;
  border-radius:10px;
  padding:10px 14px;
  cursor:pointer;
  font-weight:600;
}

.play{
  background:var(--primary);
  color:white;
  flex:1;
}

.secondary{
  background:#334155;
  color:white;
}

.back{
  background:#334155;
  color:white;
  margin-bottom:20px;
}

.detail-layout{
  display:grid;
  grid-template-columns:1.2fr 1fr;
  gap:24px;
}

.detail-poster{
  height:360px;
  border-radius:20px;
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:2rem;
  font-weight:700;
  background:linear-gradient(135deg,#2563eb,#7c3aed);
}

.panel{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:18px;
  padding:24px;
}

.success{
  display:flex;
  justify-content:center;
  align-items:center;
  padding:40px;
  min-height:100vh;
}

.success-card{
  width:100%;
  max-width:700px;
  background:var(--surface);
  border-radius:20px;
  border:1px solid var(--border);
  padding:32px;
  text-align:center;
}

.icon{
  width:80px;
  height:80px;
  border-radius:50%;
  margin:auto;
  display:flex;
  justify-content:center;
  align-items:center;
  background:rgba(34,197,94,.2);
  color:var(--success);
  font-size:2rem;
}

.kpi{
  display:grid;
  gap:12px;
  grid-template-columns:repeat(4,1fr);
  margin-top:24px;
}

.kpi div{
  background:#0b1220;
  padding:12px;
  border-radius:12px;
}

.small{
  color:var(--muted);
  font-size:.8rem;
  margin-top:4px;
}

@media(max-width:900px){

  .detail-layout{
    grid-template-columns:1fr;
  }

  .kpi{
    grid-template-columns:repeat(2,1fr);
  }
}
</style>
</head>

<body>

<!-- HOME SCREEN -->

<div id="homeScreen" class="screen active">
<header>
  <div class="logo">🎯 StreamLine Spotlight</div>
  <div class="sub">Personalized Spotlight Queue</div>
</header>

<div class="container">

  <div class="metric-bar">

    <div class="metric">
      <div class="metric-label">Primary Metric</div>
      <div class="metric-value">Start Playing ↑</div>
    </div>

    <div class="metric">
      <div class="metric-label">Queue Size</div>
      <div class="metric-value"><span id="queueSize">5</span>/10</div>
    </div>

    <div class="metric">
      <div class="metric-label">Refresh Window</div>
      <div class="metric-value">24 Hours</div>
    </div>

    <div class="metric">
      <div class="metric-label">Cross-Device State</div>
      <div class="metric-value">Stable</div>
    </div>

  </div>

  <div class="hero">
    <h1>Your Spotlight</h1>
    <p>
      Personalized recommendations generated from your watch history,
      completed titles and My List activity.
    </p>
  </div>

  <div class="activity-panel">

    <h2>Your Activity Signals</h2>

    <div class="activity-grid">

      <div class="activity-card">
        <h3>👀 Watch History</h3>
        <ul id="watchHistory"></ul>
      </div>

      <div class="activity-card">
        <h3>✅ Completed Titles</h3>
        <ul id="completedTitles"></ul>
      </div>

      <div class="activity-card">
        <h3>⭐ My List</h3>
        <ul id="myList"></ul>
      </div>

    </div>

  </div>

  <div class="queue-header">
    <h2>Recommended For You</h2>
    <span id="queueLabel"></span>
  </div>

  <div id="queueGrid" class="grid"></div>

</div>
</div>

<!-- DETAIL SCREEN -->

<div id="detailScreen" class="screen">

<header>
  <div class="logo">Your Spotlight</div>
  <div class="sub">Recommendation Details</div>
</header>

<div class="container">

  <button class="back" onclick="showScreen('homeScreen')">
    ← Back
  </button>

  <div class="detail-layout">

    <div id="detailPoster" class="detail-poster"></div>

    <div class="panel">

      <span class="tag">Personalized Recommendation</span>

      <h1 id="detailTitle"></h1>

      <p id="detailGenre"></p>

      <h3>Why you're seeing this</h3>

      <p id="detailReason"></p>

      <h3>Data Source</h3>

      <p id="detailSource"></p>

      <div class="actions">

        <button class="play" onclick="startPlayback()">
          ▶ Play Now
        </button>

        <button class="secondary" onclick="dismissRecommendation()">
          Not Interested
        </button>

      </div>

    </div>

  </div>

</div>
</div>

<!-- SUCCESS SCREEN -->

<div id="successScreen" class="screen">

<div class="success">

  <div class="success-card">

    <div class="icon">▶</div>

    <h1>Playback Starting</h1>

    <p>
      You're watching
      <strong id="playingTitle"></strong>
      from Your Spotlight.
    </p>

    <div class="kpi">

      <div>
        <strong id="impressions">0</strong>
        <div class="small">Impressions</div>
      </div>

      <div>
        <strong id="clicks">0</strong>
        <div class="small">Clicks</div>
      </div>

      <div>
        <strong id="plays">0</strong>
        <div class="small">Play Starts</div>
      </div>

      <div>
        <strong>Attributed</strong>
        <div class="small">Spotlight Queue</div>
      </div>

    </div>

    <br>

    <button class="play" onclick="showScreen('homeScreen')">
      Return Home
    </button>

  </div>

</div>
</div>

<script>

// USER SIGNALS

const userProfile = {

  watchHistory: [
    "Dark Horizon",
    "City Chase",
    "Hidden Truth"
  ],

  completedTitles: [
    "Dark Horizon",
    "The Witness"
  ],

  myList: [
    "The Silent Harbor",
    "Northern Signal"
  ]
};

// RECOMMENDATIONS DERIVED FROM SIGNALS

let recommendations = [

{
  title:"Zero Latitude",
  genre:"Sci‑Fi",
  source:"watchHistory",
  matchedTitle:"Dark Horizon"
},

{
  title:"After Midnight",
  genre:"Mystery",
  source:"completedTitles",
  matchedTitle:"The Witness"
},

{
  title:"Northern Signal",
  genre:"Thriller",
  source:"myList",
  matchedTitle:"The Silent Harbor"
},

{
  title:"The Last Route",
  genre:"Adventure",
  source:"watchHistory",
  matchedTitle:"City Chase"
},

{
  title:"Silent Waters",
  genre:"Drama",
  source:"completedTitles",
  matchedTitle:"Dark Horizon"
}

];

let selectedIndex = null;

const analytics = {
  impressions: recommendations.length,
  clicks:0,
  plays:0
};

function buildReason(item){

  switch(item.source){

    case "watchHistory":
      return `Because you watched "${item.matchedTitle}"`;

    case "completedTitles":
      return `Because you completed "${item.matchedTitle}"`;

    case "myList":
      return `Because you added "${item.matchedTitle}" to My List`;

    default:
      return "Recommended for you";
  }
}

function renderUserSignals(){

  document.getElementById("watchHistory").innerHTML =
    userProfile.watchHistory
      .map(item => `<li>${item}</li>`)
      .join('');

  document.getElementById("completedTitles").innerHTML =
    userProfile.completedTitles
      .map(item => `<li>${item}</li>`)
      .join('');

  document.getElementById("myList").innerHTML =
    userProfile.myList
      .map(item => `<li>${item}</li>`)
      .join('');
}

function renderQueue(){

  const grid = document.getElementById("queueGrid");

  grid.innerHTML = "";

  recommendations.forEach((item,index)=>{

    const card = document.createElement("div");

    card.className = "card";

    card.innerHTML = `
      <div class="poster">${item.title}</div>

      <div class="content">

        <span class="tag">${item.genre}</span>

        <div class="title">${item.title}</div>

        <div class="reason">
          ${buildReason(item)}
        </div>

        <div class="actions">
          <button class="play" onclick="openDetail(${index})">
            View
          </button>
        </div>

      </div>
    `;

    grid.appendChild(card);
  });

  document.getElementById("queueSize").textContent =
    recommendations.length;

  document.getElementById("queueLabel").textContent =
    `${recommendations.length} Personalized Recommendations`;
}

function openDetail(index){

  selectedIndex = index;

  analytics.clicks++;

  const item = recommendations[index];

  document.getElementById("detailPoster").textContent =
    item.title;

  document.getElementById("detailTitle").textContent =
    item.title;

  document.getElementById("detailGenre").textContent =
    item.genre;

  document.getElementById("detailReason").textContent =
    buildReason(item);

  document.getElementById("detailSource").textContent =
    `Generated using ${item.source}.`;

  showScreen("detailScreen");
}

function dismissRecommendation(){

  if(selectedIndex === null) return;

  recommendations.splice(selectedIndex,1);

  if(recommendations.length === 0){

    recommendations.push({
      title:"Popular Right Now",
      genre:"Trending",
      source:"fallback",
      matchedTitle:""
    });
  }

  renderQueue();

  showScreen("homeScreen");
}

function startPlayback(){

  const item = recommendations[selectedIndex];

  analytics.plays++;

  document.getElementById("playingTitle").innerText =
    item.title;

  document.getElementById("impressions").innerText =
    analytics.impressions;

  document.getElementById("clicks").innerText =
    analytics.clicks;

  document.getElementById("plays").innerText =
    analytics.plays;

  showScreen("successScreen");
}

function showScreen(id){

  document
    .querySelectorAll(".screen")
    .forEach(screen => screen.classList.remove("active"));

  document
    .getElementById(id)
    .classList.add("active");
}

renderUserSignals();
renderQueue();

</script>

</body>
</html>

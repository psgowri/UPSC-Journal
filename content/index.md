---
title: "My UPSC Journey"
---

<style>
  .rustic-page {
    --parchment: #f7f1e3;
    --linen: #efe6d2;
    --kraft: #e2d3b5;
    --rule: #cbb794;
    --ink: #3b2f23;
    --muted: #6f5e4b;
    --accent: #8c5a3c;
    --forest: #2d6a4f;
    --forest-border: #214f3b;
    --terracotta: #c97b63;
    --terra-border: #ab624c;
    --photo-frame: #fbf7ee;
    --shadow: rgba(59, 47, 35, 0.08);
    --inset: rgba(255, 250, 240, 0.7);
    color: var(--ink);
    font-family: Georgia, "Times New Roman", serif;
  }

  @media (prefers-color-scheme: dark) {
    .rustic-page {
      --parchment: #241d17;
      --linen: #2e251d;
      --kraft: #3d3126;
      --rule: #5c4938;
      --ink: #efe5d5;
      --muted: #bfa98e;
      --accent: #c78b63;
      --forest: #3b7d5e;
      --forest-border: #2b5e46;
      --terracotta: #b86b54;
      --terra-border: #94513d;
      --photo-frame: #2b221a;
      --shadow: rgba(0, 0, 0, 0.35);
      --inset: rgba(255, 236, 205, 0.04);
    }
  }

  .rustic-card {
    background: var(--parchment);
    border: 1px solid var(--rule);
    border-radius: 12px;
    padding: 1rem 1.15rem;
    margin: 0.75rem 0;
    box-shadow: 0 6px 18px var(--shadow), inset 0 0 0 1px var(--inset);
  }
  .rustic-card summary {
    cursor: pointer;
    list-style: none;
    letter-spacing: 0.03em;
    color: var(--ink);
  }
  .rustic-stats {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 0.6rem;
    margin-top: 0.85rem;
  }
  .rustic-stat {
    background: var(--linen);
    border: 1px solid var(--kraft);
    border-radius: 8px;
    padding: 0.6rem 0.75rem;
  }
  .rustic-stat span {
    display: block;
    font-size: 0.72rem;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: var(--muted);
  }
  .rustic-stat strong {
    font-size: 1.05rem;
    color: var(--ink);
  }
  .rustic-cal-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 0.85rem;
    padding-bottom: 0.55rem;
    border-bottom: 1px dashed var(--rule);
  }
  .rustic-cal-btn {
    background: var(--linen);
    border: 1px solid var(--rule);
    color: var(--ink);
    width: 34px;
    height: 34px;
    border-radius: 8px;
    cursor: pointer;
    font-size: 1.15rem;
  }
  .rustic-cal-legend {
    display: flex;
    gap: 1.15rem;
    flex-wrap: wrap;
    margin-top: 0.9rem;
    padding-top: 0.65rem;
    border-top: 1px dashed var(--rule);
    font-size: 0.78rem;
    color: var(--muted);
  }
  .rustic-affirmation-box {
    border-left: 3px solid var(--accent);
    padding: 0.8rem 1.05rem;
    margin: 0.8rem 0 0.65rem;
    border-radius: 0 8px 8px 0;
    background: var(--linen);
    font-style: italic;
    line-height: 1.65;
    color: var(--ink);
  }
  .rustic-affirmation-btn {
    background: var(--linen);
    border: 1px solid var(--accent);
    color: var(--ink);
    padding: 6px 14px;
    border-radius: 999px;
    cursor: pointer;
    font-size: 0.82rem;
    font-family: inherit;
  }
  .rustic-gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 220px), 1fr));
    gap: 1rem;
    margin-top: 1.1rem;
  }
  .rustic-photo {
    background: var(--photo-frame);
    border: 1px solid var(--rule);
    border-radius: 6px;
    padding: 0.5rem 0.5rem 0.85rem;
    box-shadow: 0 5px 14px var(--shadow);
    transition: transform 0.2s ease;
  }
  .rustic-photo:hover {
    transform: translateY(-3px) rotate(-0.6deg);
  }
  .rustic-photo img {
    width: 100%;
    height: auto;
    display: block;
    border-radius: 4px;
    filter: sepia(0.18) contrast(0.98);
  }
</style>

<div class="rustic-page">

<details class="rustic-card" open>
  <summary><strong>📜 Field Progress</strong></summary>
  <div class="rustic-stats">
    <div class="rustic-stat"><span>Days since start</span><strong>2</strong></div>
    <div class="rustic-stat"><span>Handwritten notes</span><strong>19</strong></div>
    <div class="rustic-stat"><span>Microtopics</span><strong>19 / 41</strong></div>
    <div class="rustic-stat"><span>Completion</span><strong>46.3%</strong></div>
    <div class="rustic-stat"><span>Full days</span><strong>0</strong></div>
    <div class="rustic-stat"><span>Pending</span><strong>22</strong></div>
    <div class="rustic-stat"><span>Revisions</span><strong>0 / 0</strong></div>
  </div>
</details>

<details class="rustic-card" open>
  <summary><strong>🕯️ Study Ledger Calendar</strong></summary>

  <div id="study-calendar-wrapper" style="margin-top:0.85rem">
    <div class="rustic-cal-bar">
      <button id="cal-prev" class="rustic-cal-btn" aria-label="Previous month">‹</button>
      <strong id="cal-month-label" style="font-size:1.05rem;letter-spacing:0.04em"></strong>
      <button id="cal-next" class="rustic-cal-btn" aria-label="Next month">›</button>
    </div>

    <div id="cal-grid" style="display:grid;grid-template-columns:repeat(7,1fr);gap:6px;text-align:center"></div>

    <div class="rustic-cal-legend">
      <span><span class="cal-swatch-good" style="display:inline-block;width:12px;height:12px;border-radius:3px;vertical-align:middle;margin-right:5px"></span>Good (≥50%)</span>
      <span><span class="cal-swatch-low" style="display:inline-block;width:12px;height:12px;border-radius:3px;vertical-align:middle;margin-right:5px"></span>Low (&lt;50%)</span>
      <span><span class="cal-swatch-empty" style="display:inline-block;width:12px;height:12px;border-radius:3px;vertical-align:middle;margin-right:5px"></span>Uncovered</span>
    </div>
  </div>

  <script>
  (function(){
    const studyData = {
      "2026-12-23": { done: 19, total: 20, link: "2026-12-23" },
      "2026-12-24": { done: 0,  total: 21, link: "2026-12-24" }
    };

    const months = ["January","February","March","April","May","June",
                    "July","August","September","October","November","December"];
    const days   = ["Mon","Tue","Wed","Thu","Fri","Sat","Sun"];

    let current = new Date(2026, 11, 1);

    function getPalette(){
      const root = document.querySelector(".rustic-page");
      const cs = root ? getComputedStyle(root) : null;
      const val = (k, fallback) => (cs && cs.getPropertyValue(k).trim()) || fallback;
      return {
        muted: val("--muted", "#6f5e4b"),
        forest: val("--forest", "#2d6a4f"),
        forestBorder: val("--forest-border", "#214f3b"),
        terra: val("--terracotta", "#c97b63"),
        terraBorder: val("--terra-border", "#ab624c"),
        linen: val("--linen", "#efe6d2"),
        rule: val("--rule", "#c2ad88"),
        ink: val("--ink", "#3b2f23")
      };
    }

    function applySwatches(pal){
      const good = document.querySelector(".cal-swatch-good");
      const low  = document.querySelector(".cal-swatch-low");
      const emp  = document.querySelector(".cal-swatch-empty");
      if(good){ good.style.background = pal.forest; good.style.border = `1px solid ${pal.forestBorder}`; }
      if(low){  low.style.background  = pal.terra;  low.style.border  = `1px solid ${pal.terraBorder}`; }
      if(emp){  emp.style.background  = pal.linen;  emp.style.border  = `1px dashed ${pal.rule}`; }
    }

    function render(){
      const grid  = document.getElementById("cal-grid");
      const label = document.getElementById("cal-month-label");
      if(!grid || !label) return;

      const pal = getPalette();
      applySwatches(pal);

      label.textContent = months[current.getMonth()] + " " + current.getFullYear();
      grid.innerHTML = "";

      days.forEach(d => {
        const h = document.createElement("div");
        h.textContent = d;
        h.style.cssText = `font-size:0.72rem;color:${pal.muted};padding:4px 0;font-weight:700;letter-spacing:0.06em;text-transform:uppercase`;
        grid.appendChild(h);
      });

      const year  = current.getFullYear();
      const month = current.getMonth();
      const firstDay = new Date(year, month, 1).getDay();
      const offset = (firstDay === 0) ? 6 : firstDay - 1;
      const daysInMonth = new Date(year, month + 1, 0).getDate();

      for(let i = 0; i < offset; i++){
        grid.appendChild(document.createElement("div"));
      }

      for(let d = 1; d <= daysInMonth; d++){
        const mm   = String(month + 1).padStart(2,"0");
        const dd   = String(d).padStart(2,"0");
        const key  = `${year}-${mm}-${dd}`;
        const data = studyData[key];

        const cell = document.createElement("div");
        cell.style.cssText = `
          width:100%;aspect-ratio:1;border-radius:8px;
          display:flex;flex-direction:column;align-items:center;
          justify-content:center;font-size:0.76rem;cursor:default;
          position:relative;transition:transform 0.15s ease,box-shadow 0.15s ease;
          box-sizing:border-box;
        `;

        if(data){
          const pct  = data.total > 0 ? data.done / data.total : 0;
          const good = pct >= 0.5;
          cell.style.background = good ? pal.forest : pal.terra;
          cell.style.color      = "#fbf7ee";
          cell.style.border     = good ? `1px solid ${pal.forestBorder}` : `1px solid ${pal.terraBorder}`;
          cell.style.cursor     = "pointer";
          cell.title = `${key}: ${data.done}/${data.total}`;
          cell.innerHTML = `<span style="font-weight:700;line-height:1.1">${d}</span><span style="font-size:0.58rem;opacity:0.92">${data.done}/${data.total}</span>`;
          cell.addEventListener("click", () => {
            window.location.href = data.link;
          });
          cell.addEventListener("mouseenter", () => {
            cell.style.transform = "translateY(-2px) scale(1.04)";
            cell.style.boxShadow = "0 4px 10px rgba(0,0,0,0.22)";
          });
          cell.addEventListener("mouseleave", () => {
            cell.style.transform = "none";
            cell.style.boxShadow = "none";
          });
        } else {
          cell.style.background = pal.linen;
          cell.style.border     = `1px dashed ${pal.rule}`;
          cell.style.color      = pal.muted;
          cell.title = `${key}: Uncovered`;
          cell.innerHTML = `<span style="font-weight:500">${d}</span>`;
        }

        grid.appendChild(cell);
      }
    }

    document.getElementById("cal-prev").addEventListener("click", () => {
      current.setMonth(current.getMonth() - 1);
      render();
    });
    document.getElementById("cal-next").addEventListener("click", () => {
      current.setMonth(current.getMonth() + 1);
      render();
    });

    const mq = window.matchMedia("(prefers-color-scheme: dark)");
    if(mq && mq.addEventListener) mq.addEventListener("change", render);

    render();
  })();
  </script>
</details>

<details class="rustic-card" open>
  <summary><strong>🪶 Daily Affirmation</strong></summary>

  <div id="daily-affirmation" class="rustic-affirmation-box"></div>

  <button id="affirmation-btn" class="rustic-affirmation-btn">✦ Turn Page</button>

  <script>
  (function(){
    const affirmations = [
      "I picture finding my name on the UPSC CSE 2028 final list. Today, I sit down and do the work that brings me closer.",
      "Every page I read today is a brick in the foundation of my IAS career.",
      "In Prelims, I read carefully and trust the reasoning I have practised.",
      "In Mains, I answer the question asked. I make my point clearly and support it with evidence.",
      "In the interview, I listen closely and have the courage to say when I don't know.",
      "I am becoming the IAS officer I would want to meet on a difficult day.",
      "Consistency is my superpower. I show up even when motivation fades.",
      "Hard days are part of the process. I adapt, I persist, I grow.",
      "I do not need to be perfect today — I need to be present and focused.",
      "My notes, my revisions, my effort — they are all compounding silently.",
      "I trust the process. Every microtopic I complete moves me forward.",
      "I study with intention. Quality over quantity, always.",
      "The rank I want demands the discipline I am building right now.",
      "I am not competing with others — I am becoming the best version of myself.",
      "Each revision makes the knowledge mine. I revise with purpose.",
      "I write clearly, think critically, and answer with confidence.",
      "Difficult questions are opportunities to show what I know.",
      "I protect my study time because my dream is worth protecting.",
      "Small progress every day leads to extraordinary results by exam day.",
      "I am calm under pressure. I have prepared for this moment.",
      "My dedication today is the story I will tell after I clear UPSC.",
      "I choose focus over distraction, depth over shortcuts.",
      "Every hour of honest study is an investment that will pay off.",
      "I believe in my preparation and I back it with daily action.",
      "The IAS officer I am becoming is shaped by the student I am today."
    ];

    function getDailyAffirmation(){
      const today = new Date();
      const seed  = today.getFullYear() * 10000 + (today.getMonth()+1) * 100 + today.getDate();
      return affirmations[seed % affirmations.length];
    }

    function showRandom(){
      const el = document.getElementById("daily-affirmation");
      if(!el) return;
      const idx = Math.floor(Math.random() * affirmations.length);
      el.textContent = affirmations[idx];
    }

    const el = document.getElementById("daily-affirmation");
    if(el) el.textContent = getDailyAffirmation();

    const btn = document.getElementById("affirmation-btn");
    if(btn) btn.addEventListener("click", showRandom);
  })();
  </script>
</details>

<div class="rustic-gallery">
  <figure class="rustic-photo">
    <img src="https://i.pinimg.com/474x/44/8d/b2/448db233563996baab8692739fc52e0e.jpg" alt="UPSC CSE inspiration 1" loading="lazy">
  </figure>
  <figure class="rustic-photo">
    <img src="https://i.pinimg.com/474x/86/e6/bb/86e6bb711fcff629e50f5e235e27b04a.jpg" alt="UPSC CSE inspiration 2" loading="lazy">
  </figure>
  <figure class="rustic-photo">
    <img src="https://i.pinimg.com/474x/f7/d6/aa/f7d6aa5e81067f202b111b0f3c03cd41.jpg" alt="UPSC CSE inspiration 3" loading="lazy">
  </figure>
  <figure class="rustic-photo">
    <img src="https://i.pinimg.com/474x/0c/f7/37/0cf7370cfa97a614bc16297cc3fc81ac.jpg" alt="UPSC CSE inspiration 4" loading="lazy">
  </figure>
</div>

</div>

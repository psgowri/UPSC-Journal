---
title: "My UPSC Journey"
---

<details open>
<summary><strong>Progress</strong></summary>

- Days since start: **2**
- Handwritten notes: **19**
- Completed microtopics: **19/41**
- Completion: **46.3%**
- Fully completed days: **0**
- Pending microtopics: **22**
- Revisions: **0/0**

</details>

<details>
<summary><strong>📅 Study Calendar</strong></summary>

<div id="study-calendar-wrapper" style="font-family:inherit">

<div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:0.75rem">
  <button id="cal-prev" style="background:none;border:1px solid #444;color:inherit;padding:4px 10px;border-radius:6px;cursor:pointer">‹</button>
  <strong id="cal-month-label" style="font-size:1rem"></strong>
  <button id="cal-next" style="background:none;border:1px solid #444;color:inherit;padding:4px 10px;border-radius:6px;cursor:pointer">›</button>
</div>

<div id="cal-grid" style="display:grid;grid-template-columns:repeat(7,1fr);gap:4px;text-align:center"></div>

<div style="display:flex;gap:1rem;flex-wrap:wrap;margin-top:0.75rem;font-size:0.78rem;opacity:0.8">
  <span><span style="display:inline-block;width:12px;height:12px;border-radius:3px;background:#218651;vertical-align:middle;margin-right:4px"></span>Good (≥50%)</span>
  <span><span style="display:inline-block;width:12px;height:12px;border-radius:3px;background:#ef9999;vertical-align:middle;margin-right:4px"></span>Low (&lt;50%)</span>
  <span><span style="display:inline-block;width:12px;height:12px;border-radius:3px;background:#555;vertical-align:middle;margin-right:4px"></span>No data</span>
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

  let current = new Date(2026, 11, 1); // December 2026

  function render(){
    const grid  = document.getElementById("cal-grid");
    const label = document.getElementById("cal-month-label");
    if(!grid || !label) return;

    label.textContent = months[current.getMonth()] + " " + current.getFullYear();
    grid.innerHTML = "";

    // Day headers
    days.forEach(d => {
      const h = document.createElement("div");
      h.textContent = d;
      h.style.cssText = "font-size:0.72rem;opacity:0.6;padding:2px 0;font-weight:600";
      grid.appendChild(h);
    });

    const year  = current.getFullYear();
    const month = current.getMonth();
    const firstDay = new Date(year, month, 1).getDay(); // 0=Sun
    // Convert Sunday-based to Monday-based offset
    const offset = (firstDay === 0) ? 6 : firstDay - 1;
    const daysInMonth = new Date(year, month + 1, 0).getDate();

    // Empty cells before first day
    for(let i = 0; i < offset; i++){
      grid.appendChild(document.createElement("div"));
    }

    // Day cells
    for(let d = 1; d <= daysInMonth; d++){
      const mm   = String(month + 1).padStart(2,"0");
      const dd   = String(d).padStart(2,"0");
      const key  = `${year}-${mm}-${dd}`;
      const data = studyData[key];

      const cell = document.createElement("div");
      cell.style.cssText = `
        width:100%;aspect-ratio:1;border-radius:6px;
        display:flex;flex-direction:column;align-items:center;
        justify-content:center;font-size:0.7rem;cursor:default;
        position:relative;transition:transform 0.15s;
      `;

      if(data){
        const pct  = data.total > 0 ? data.done / data.total : 0;
        const good = pct >= 0.5;
        cell.style.background = good ? "#218651" : "#ef9999";
        cell.style.color       = good ? "#fff"    : "#333";
        cell.style.cursor      = "pointer";
        cell.title = `${key}: ${data.done}/${data.total}`;
        cell.innerHTML = `<span style="font-weight:700">${d}</span><span style="font-size:0.6rem;opacity:0.9">${data.done}/${data.total}</span>`;
        cell.addEventListener("click", () => {
          window.location.href = data.link;
        });
        cell.addEventListener("mouseenter", () => cell.style.transform = "scale(1.12)");
        cell.addEventListener("mouseleave", () => cell.style.transform = "scale(1)");
      } else {
        cell.style.background = "#2a2a2a";
        cell.style.color      = "#888";
        cell.innerHTML = `<span>${d}</span>`;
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

  render();
})();
</script>

</details>

<details>
<summary><strong>💡 Daily Affirmation</strong></summary>

<div id="daily-affirmation" style="
  border-left: 3px solid #218651;
  padding: 0.75rem 1rem;
  margin: 0.5rem 0;
  border-radius: 0 8px 8px 0;
  background: rgba(33,134,81,0.08);
  font-style: italic;
  line-height: 1.6;
"></div>

<div style="margin-top:0.5rem">
  <button id="affirmation-btn" style="
    background:none;border:1px solid #218651;color:#218651;
    padding:5px 14px;border-radius:20px;cursor:pointer;font-size:0.82rem;
  ">✦ New Affirmation</button>
</div>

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

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,240px),1fr));gap:1rem;margin-top:1rem">
  <img src="https://i.pinimg.com/474x/44/8d/b2/448db233563996baab8692739fc52e0e.jpg" alt="UPSC CSE inspiration 1" loading="lazy" style="width:100%;height:auto;border-radius:8px">
  <img src="https://i.pinimg.com/474x/86/e6/bb/86e6bb711fcff629e50f5e235e27b04a.jpg" alt="UPSC CSE inspiration 2" loading="lazy" style="width:100%;height:auto;border-radius:8px">
  <img src="https://i.pinimg.com/474x/f7/d6/aa/f7d6aa5e81067f202b111b0f3c03cd41.jpg" alt="UPSC CSE inspiration 3" loading="lazy" style="width:100%;height:auto;border-radius:8px">
  <img src="https://i.pinimg.com/474x/0c/f7/37/0cf7370cfa97a614bc16297cc3fc81ac.jpg" alt="UPSC CSE inspiration 4" loading="lazy" style="width:100%;height:auto;border-radius:8px">
</div>





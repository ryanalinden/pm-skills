---
name: create-presentation
description: >
  Builds a complete, branded HTML presentation slide deck and saves it to the Presentations folder.
  Use this skill whenever user says "create a presentation about X", "build slides for X", "make a deck for X",
  "create slides from my script", "build me a presentation", "put together a slide deck", or any variation
  where the goal is to produce a presentation. Also triggers when user pastes a YouTube script and asks for slides.
  Always use this skill for any presentation-related request — do NOT just generate inline markdown or a text outline.
---

# create-presentation

Build a complete, polished HTML slide deck. The output is a single `.html` file saved to the Presentations folder.

---

## Design Aesthetic

Dark, cinema-quality look. Big bold typography on a near-black background. One accent color on key words only. Generous negative space. Cards for feature breakdowns. **No bullet-point lists.**

The gold standard reference file is `claude-cowork-7-use-cases-deck.html` in the Presentations folder — when in doubt, match it.

---

## Color System

| Token | Value | Use |
|---|---|---|
| Background | `#0B0D11` | Slide/page background |
| Surface | `#131620` | Cards, feature rows |
| Border | `#252933` | Card borders, dividers |
| Accent | `#2CB8A8` | Eyebrows, highlighted words, dots, CTAs |
| Accent Glow | `rgba(44,184,168,0.12)` | Featured card inner glow |
| Text | `#F2EEE9` | Primary body text |
| Text Muted | `#7A7E8C` | Card body, subtitles, descriptions |
| Text Subtle | `#3A3D4A` | Counter, hint text |

---

## Typography

- Font: `-apple-system, BlinkMacSystemFont, 'Inter', 'Segoe UI', sans-serif`
- Statement titles: `font-size: clamp(52px, 8.5vw, 108px)`, weight 800, letter-spacing -3px
- Section titles: `font-size: clamp(36px, 5.8vw, 72px)`, weight 800, letter-spacing -2px
- Card titles: `clamp(14px, 1.6vw, 18px)`, weight 700
- Card body: `clamp(11px, 1.2vw, 14px)`, color: text-muted
- Eyebrows: `clamp(9px, 1vw, 12px)`, weight 700, letter-spacing 0.2em, uppercase, accent color

---

## Four Slide Layout Types

### 1. STATEMENT — Centered full-bleed text
Use for: title slide, hook/problem, transitions, closing.
```html
<div class="slide active">
  <div class="l-statement">
    <div class="eyebrow">EYEBROW TEXT</div>
    <h1 class="big">Title With One<br><em class="hl">Highlighted</em> Word</h1>
    <p class="sub">Italic subtitle. Short.</p>
    <div class="rule"></div>
    <div class="byline"></div>
  </div>
</div>
```

### 2. SECTION — Left title + 2x2 card grid
Use for: use cases, feature lists, what's included, step-by-step.
```html
<div class="slide">
  <div class="l-section">
    <div class="eyebrow">USE CASE 01</div>
    <h2 class="big">Section <em class="hl">Title</em> Here</h2>
    <div class="grid">
      <div class="card hi">
        <div class="c-label">Label</div>
        <div class="c-title">Card Title</div>
        <div class="c-body">Short punchy description. 1-2 sentences.</div>
      </div>
      <div class="card">...</div>
      <div class="card">...</div>
      <div class="card">...</div>
    </div>
  </div>
</div>
```
One card should use class="card hi" (accent border + glow) to highlight the main point.

### 3. SPLIT — Left statement + right feature list
Use for: comparisons, how-it-works, tool explanations.
```html
<div class="slide">
  <div class="l-split">
    <div>
      <div class="eyebrow">USE CASE 03</div>
      <h2 class="big">Left Side<br><em class="hl">Title</em></h2>
      <p class="desc">Short paragraph description.</p>
    </div>
    <div class="feat-list">
      <div class="feat">
        <div class="fdot"></div>
        <div><div class="ft">Feature name</div><div class="fs">Sub-line</div></div>
      </div>
    </div>
  </div>
</div>
```

### 4. SPONSOR — For sponsor segments
```html
<div class="slide">
  <div class="l-sponsor">
    <div>
      <div class="sp-badge">Sponsored</div>
      <div class="sp-name"><em class="hl">Brand</em>Name</div>
      <p class="sp-tag">Tagline.</p>
      <a class="sp-btn" href="#">CTA</a><br>
      <span class="sp-fine">Fine print</span>
    </div>
    <div class="sp-feats">
      <div class="sp-feat"><div class="sp-ft">Feature</div><div class="sp-fb">Description</div></div>
    </div>
  </div>
</div>
```

---

## Content Rules

1. No full sentences on slides. Ever.
2. Card body = 1-2 short punchy sentences. Not bullet points.
3. Titles up to ~8 words — feel like chapter headings.
4. Max 4 cards per SECTION slide. More = split into two slides.
5. Highlight exactly ONE word per title with em.hl — not zero, not two.
6. Vary layouts — don't use SECTION for every slide. Mix in STATEMENT and SPLIT.
7. When in doubt, make it shorter.

---

## Slide Structure

1. Title (STATEMENT) — video title + subtitle
2. Hook (STATEMENT) — the bold claim from the intro
3. Content slides (mix of SECTION + SPLIT) — one per major topic
4. Sponsor (SPONSOR) — only if script has a sponsor read
5. Closing (STATEMENT) — "Thanks for watching." + subscribe CTA

Target: 8-12 slides total.

---

## Full HTML Template

Use this exact shell every time. Replace only the slides inside #deck.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PRESENTATION_TITLE - </title>
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
:root {
  --bg:#0B0D11; --surface:#131620; --surface2:#1C1F2B; --border:#252933;
  --accent:#2CB8A8; --accent-glow:rgba(44,184,168,0.12);
  --text:#F2EEE9; --text-muted:#7A7E8C; --text-subtle:#3A3D4A;
  --font:-apple-system,BlinkMacSystemFont,'Inter','Segoe UI',sans-serif;
}
html,body{width:100%;height:100%;background:var(--bg);font-family:var(--font);color:var(--text);overflow:hidden;-webkit-font-smoothing:antialiased;}
#deck{width:100vw;height:100vh;position:relative;overflow:hidden;}
.slide{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;padding:6vh 8vw;opacity:0;transform:translateY(20px);transition:opacity .38s cubic-bezier(.4,0,.2,1),transform .38s cubic-bezier(.4,0,.2,1);pointer-events:none;z-index:1;}
.slide.active{opacity:1;transform:translateY(0);pointer-events:all;z-index:2;}
.slide.out{opacity:0;transform:translateY(-20px);}
#counter{position:fixed;top:28px;right:72px;font-size:12px;font-weight:500;letter-spacing:.06em;color:var(--text-subtle);z-index:100;}
#counter b{color:var(--text-muted);font-weight:600;}
#nav-dots{position:fixed;right:26px;top:50%;transform:translateY(-50%);display:flex;flex-direction:column;gap:7px;z-index:100;}
.dot{width:7px;height:7px;border-radius:50%;background:var(--text-subtle);cursor:pointer;transition:background .2s,transform .2s;}
.dot:hover{background:var(--text-muted);}
.dot.on{background:var(--accent);transform:scale(1.35);}
#hint{position:fixed;bottom:18px;left:50%;transform:translateX(-50%);font-size:11px;color:var(--text-subtle);letter-spacing:.07em;z-index:100;user-select:none;}
.glow{position:fixed;border-radius:50%;filter:blur(130px);pointer-events:none;z-index:0;}
.glow-a{width:700px;height:700px;background:rgba(44,184,168,.035);top:-250px;right:-200px;}
.glow-b{width:500px;height:500px;background:rgba(44,184,168,.025);bottom:-200px;left:-150px;}
.eyebrow{font-size:clamp(9px,1vw,12px);font-weight:700;letter-spacing:.2em;text-transform:uppercase;color:var(--accent);margin-bottom:20px;}
.hl{color:var(--accent);font-style:normal;}
.l-statement{display:flex;flex-direction:column;align-items:center;text-align:center;max-width:860px;}
.l-statement .big{font-size:clamp(52px,8.5vw,108px);font-weight:800;line-height:1.0;letter-spacing:-3px;margin-bottom:28px;}
.l-statement .sub{font-size:clamp(15px,1.7vw,22px);font-style:italic;color:var(--text-muted);line-height:1.6;margin-bottom:32px;max-width:600px;}
.rule{width:44px;height:2px;background:var(--accent);margin:0 auto 28px;}
.byline{font-size:clamp(10px,1vw,12px);font-weight:700;letter-spacing:.22em;text-transform:uppercase;color:var(--text-subtle);}
.l-section{display:flex;flex-direction:column;align-items:flex-start;width:100%;max-width:1060px;}
.l-section .big{font-size:clamp(36px,5.8vw,72px);font-weight:800;line-height:1.06;letter-spacing:-2px;margin-bottom:36px;}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;width:100%;}
.card{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:22px 26px;}
.card.hi{border-color:var(--accent);box-shadow:inset 0 0 50px var(--accent-glow);}
.c-label{font-size:10px;font-weight:700;letter-spacing:.14em;text-transform:uppercase;color:var(--accent);margin-bottom:8px;}
.c-title{font-size:clamp(14px,1.6vw,18px);font-weight:700;color:var(--text);margin-bottom:6px;line-height:1.25;}
.c-body{font-size:clamp(11px,1.2vw,14px);color:var(--text-muted);line-height:1.55;}
.l-split{display:grid;grid-template-columns:1fr 1fr;gap:64px;max-width:1060px;width:100%;align-items:center;}
.l-split .big{font-size:clamp(34px,5vw,62px);font-weight:800;line-height:1.06;letter-spacing:-1.5px;margin-bottom:18px;}
.l-split .desc{font-size:clamp(13px,1.45vw,17px);color:var(--text-muted);line-height:1.65;}
.feat-list{display:flex;flex-direction:column;gap:10px;}
.feat{display:flex;align-items:flex-start;gap:14px;padding:16px 20px;background:var(--surface);border:1px solid var(--border);border-radius:10px;}
.fdot{width:7px;height:7px;border-radius:50%;background:var(--accent);margin-top:5px;flex-shrink:0;}
.ft{font-size:clamp(13px,1.4vw,16px);font-weight:600;color:var(--text);line-height:1.35;}
.fs{font-size:clamp(10px,1.1vw,13px);color:var(--text-muted);margin-top:3px;line-height:1.4;}
.l-sponsor{display:grid;grid-template-columns:1fr 1fr;gap:60px;max-width:1060px;width:100%;align-items:center;}
.sp-badge{display:inline-block;padding:5px 14px;border:1px solid var(--accent);border-radius:100px;font-size:10px;font-weight:700;letter-spacing:.18em;color:var(--accent);text-transform:uppercase;margin-bottom:22px;}
.sp-name{font-size:clamp(42px,6vw,76px);font-weight:800;letter-spacing:-2px;line-height:1.0;margin-bottom:18px;}
.sp-tag{font-size:clamp(13px,1.5vw,17px);color:var(--text-muted);line-height:1.6;margin-bottom:30px;}
.sp-btn{display:inline-flex;align-items:center;gap:10px;padding:13px 26px;background:var(--accent);border-radius:8px;font-size:14px;font-weight:700;color:#fff;text-decoration:none;letter-spacing:.02em;margin-bottom:14px;}
.sp-fine{font-size:11px;color:var(--text-subtle);}
.sp-feats{display:flex;flex-direction:column;gap:12px;}
.sp-feat{padding:18px 22px;background:var(--surface);border:1px solid var(--border);border-radius:10px;}
.sp-ft{font-size:clamp(13px,1.4vw,15px);font-weight:700;color:var(--text);margin-bottom:4px;}
.sp-fb{font-size:clamp(10px,1.1vw,13px);color:var(--text-muted);line-height:1.45;}
</style>
</head>
<body>
<div id="deck">
  <div class="glow glow-a"></div>
  <div class="glow glow-b"></div>
  <div id="counter"><b>01</b> / 1</div>
  <div id="nav-dots"></div>
  <div id="hint">left/right arrows to navigate, F for fullscreen</div>

  <!-- SLIDES GO HERE -->
  <!-- First slide must have class="slide active", all others class="slide" -->

</div>
<script>
(function(){
  const slides=Array.from(document.querySelectorAll('.slide'));
  const total=slides.length;
  let cur=0;
  const dotsEl=document.getElementById('nav-dots');
  slides.forEach((_,i)=>{const d=document.createElement('div');d.className='dot'+(i===0?' on':'');d.addEventListener('click',()=>go(i));dotsEl.appendChild(d);});
  function updateUI(){const n=String(cur+1).padStart(2,'0');document.getElementById('counter').innerHTML='<b>'+n+'</b> / '+total;dotsEl.querySelectorAll('.dot').forEach((d,i)=>d.classList.toggle('on',i===cur));}
  function go(n){if(n===cur)return;slides[cur].classList.add('out');slides[cur].classList.remove('active');setTimeout(()=>slides[n].classList.remove('out'),380);cur=Math.max(0,Math.min(total-1,n));slides[cur].classList.add('active');updateUI();}
  function next(){if(cur<total-1)go(cur+1);}
  function prev(){if(cur>0)go(cur-1);}
  document.addEventListener('keydown',e=>{if(e.key==='ArrowRight'||e.key==='ArrowDown')next();if(e.key==='ArrowLeft'||e.key==='ArrowUp')prev();if(e.key==='f'||e.key==='F')document.fullscreenElement?document.exitFullscreen():document.documentElement.requestFullscreen();});
  let tx=0;document.addEventListener('touchstart',e=>tx=e.touches[0].clientX,{passive:true});document.addEventListener('touchend',e=>{const dx=tx-e.changedTouches[0].clientX;if(Math.abs(dx)>40)dx>0?next():prev();},{passive:true});
  updateUI();
})();
</script>
</body>
</html>
```

---

## File Naming

[topic-slug]-deck.html saved to the Presentations folder.

Examples:
- gemini-deep-dive-deck.html
- chatgpt-vs-claude-deck.html
- notebooklm-tutorial-deck.html

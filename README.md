<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Scientific Calculator — Responsive</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg-1: #061024;
      --muted: rgba(255,255,255,0.75);
      --accent-start: #60a5fa;
      --accent-end: #6ee7b7;
      --accent-2-start: #7c3aed;
      --accent-2-end: #06b6d4;
      --glass-border: rgba(255,255,255,0.06);
      --radius: 14px;
      --key-min: 64px; /* min key size */
    }

    *{box-sizing:border-box}
    html,body{height:100%;margin:0}
    body{
      display:flex;align-items:center;justify-content:center;padding:28px;background:radial-gradient(600px 240px at 15% 10%, rgba(96,165,250,0.08), transparent), radial-gradient(500px 200px at 90% 90%, rgba(110,231,183,0.04), transparent), var(--bg-1);font-family:Inter,system-ui,Segoe UI,Roboto,"Helvetica Neue",Arial;color: #eaf4ff;
    }

    /* Layout: responsive — on wide screens show calculator + side panel, on small screens stacked */
    .wrapper{width:100%;max-width:1100px;display:grid;grid-template-columns:1fr 360px;gap:20px;align-items:start}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:18px;padding:18px;border:1px solid var(--glass-border);box-shadow:0 10px 30px rgba(2,6,23,0.65)}

    .header{display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:54px;height:54px;border-radius:12px;background:linear-gradient(135deg,var(--accent-start),var(--accent-end));display:flex;align-items:center;justify-content:center;color:#042032;font-weight:800}
    .brand h1{margin:0;font-size:18px}
    .brand p{margin:0;color:var(--muted);font-size:13px}

    .screen{margin-top:14px;border-radius:12px;padding:12px;background:linear-gradient(180deg, rgba(255,255,255,0.015), rgba(255,255,255,0.01));border:1px solid rgba(255,255,255,0.02)}
    .expr{font-family:'JetBrains Mono',monospace;color:rgba(255,255,255,0.75);font-size:14px;text-align:right;min-height:22px;overflow:hidden}
    .result{font-family:'JetBrains Mono',monospace;font-weight:700;font-size:clamp(20px,4vw,36px);text-align:right;margin-top:6px}

    .controls{display:flex;gap:8px;margin-top:12px;flex-wrap:wrap}
    .btn{padding:8px 10px;border-radius:10px;border:1px solid rgba(255,255,255,0.03);background:transparent;color:var(--muted);font-weight:600;cursor:pointer}

    /* Keys grid: responsive columns using minmax to keep keys readable on small screens */
    .keys{display:grid;grid-template-columns:repeat(6, minmax(var(--key-min), 1fr));gap:10px;margin-top:14px}
    .key{padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,0.03);background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.005));font-weight:700;color:#e6f3ff;cursor:pointer;display:flex;align-items:center;justify-content:center;user-select:none}
    .key.op{color:#a7f3d0}
    .key.eq{grid-column:span 2;background:linear-gradient(90deg,var(--accent-start),var(--accent-end));color:#042032}

    /* make calculator stretch nicely on mobile: bigger keys, fewer columns */
    @media (max-width:920px){
      .wrapper{grid-template-columns:1fr;}
      .keys{grid-template-columns:repeat(5,minmax(56px,1fr));}
      .key{padding:14px}
    }
    @media (max-width:520px){
      .keys{grid-template-columns:repeat(4,minmax(56px,1fr));gap:8px}
      .controls{gap:6px}
      .btn{padding:8px}
      .logo{width:48px;height:48px}
    }

    /* right panel simplified for mobile: collapsible */
    .panel{display:flex;flex-direction:column;gap:12px}
    .panel .section{padding:12px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.005));border:1px solid rgba(255,255,255,0.02)}

    .history-list{max-height:320px;overflow:auto}
    .hist-item{padding:10px;border-radius:8px;margin-bottom:8px;background:rgba(255,255,255,0.01);border:1px solid rgba(255,255,255,0.02)}

    /* floating panel toggle for small screens */
    .panel-toggle{display:none}
    @media (max-width:920px){ .panel{display:none} .panel-toggle{display:inline-flex} }

    /* accessibility focus */
    button:focus{outline:3px solid rgba(96,165,250,0.18);outline-offset:2px}

  </style>
</head>
<body>
  <div class="wrapper">
    <main class="card" aria-label="Scientific calculator">
      <div class="header">
        <div class="brand">
          <div class="logo">SC</div>
          <div>
            <h1>Scientific Calculator</h1>
            <p>Responsive • Touch-friendly • Keyboard ready</p>
          </div>
        </div>
        <div style="display:flex;gap:8px;align-items:center">
          <button class="btn panel-toggle" id="openPanel">Options</button>
          <button class="btn" id="modeBtn">DEG</button>
        </div>
      </div>

      <section class="screen" aria-live="polite">
        <div class="expr" id="expression">0</div>
        <div class="result" id="result">0</div>

        <div class="controls">
          <button class="btn" id="mc">MC</button>
          <button class="btn" id="mr">MR</button>
          <button class="btn" id="mPlus">M+</button>
          <button class="btn" id="mMinus">M-</button>
          <button class="btn" id="histBtn">History</button>
        </div>

        <div class="keys" id="buttons">
          <!-- row 1 -->
          <div class="key" data-cmd="(">(</div>
          <div class="key" data-cmd=")">)</div>
          <div class="key" data-cmd="pi">π</div>
          <div class="key" data-cmd="e">e</div>
          <div class="key" data-cmd="^">^</div>
          <div class="key op" data-cmd="sqrt">√</div>

          <!-- row 2 -->
          <div class="key" data-cmd="sin">sin</div>
          <div class="key" data-cmd="cos">cos</div>
          <div class="key" data-cmd="tan">tan</div>
          <div class="key" data-cmd="asin">asin</div>
          <div class="key" data-cmd="acos">acos</div>
          <div class="key" data-cmd="atan">atan</div>

          <!-- row 3 -->
          <div class="key" data-cmd="ln">ln</div>
          <div class="key" data-cmd="log">log</div>
          <div class="key" data-cmd="!">x!</div>
          <div class="key" data-cmd="abs">abs</div>
          <div class="key" data-cmd="%">%</div>
          <div class="key" data-cmd="exp">exp</div>

          <!-- numbers -->
          <div class="key" data-cmd="7">7</div>
          <div class="key" data-cmd="8">8</div>
          <div class="key" data-cmd="9">9</div>
          <div class="key" data-cmd="DEL">DEL</div>
          <div class="key op" data-cmd="/">÷</div>
          <div class="key op" data-cmd="*">×</div>

          <div class="key" data-cmd="4">4</div>
          <div class="key" data-cmd="5">5</div>
          <div class="key" data-cmd="6">6</div>
          <div class="key" data-cmd="C">C</div>
          <div class="key op" data-cmd="-">−</div>
          <div class="key op" data-cmd="+">+</div>

          <div class="key" data-cmd="1">1</div>
          <div class="key" data-cmd="2">2</div>
          <div class="key" data-cmd="3">3</div>
          <div class="key eq" data-cmd="=">=</div>
          <div class="key" data-cmd="ANS">ANS</div>
          <div class="key" data-cmd="%full">% (of)</div>

          <div class="key" data-cmd="0">0</div>
          <div class="key" data-cmd=".">.</div>
          <div class="key" data-cmd=","> </div>
          <div class="key" data-cmd="pi">π</div>
          <div class="key" data-cmd="sqrt">√</div>
          <div class="key op" data-cmd="!">fact</div>
        </div>
      </section>

    </main>

    <aside class="panel card" id="panel">
      <div class="section">
        <strong>History</strong>
        <div class="history-list" id="historyList"><div style="color:var(--muted)">No history yet</div></div>
        <div style="display:flex;gap:8px;margin-top:8px">
          <button class="btn" id="clearHistory">Clear</button>
          <button class="btn" id="export">Export</button>
        </div>
      </div>

      <div class="section">
        <strong>Theme</strong>
        <div style="display:flex;gap:8px;margin-top:8px">
          <button class="btn" id="themeDefault">Cool Blue</button>
          <button class="btn" id="themeViolet">Violet</button>
        </div>
      </div>

      <div class="section">
        <strong>Tips</strong>
        <div style="color:var(--muted);margin-top:6px">Use ^ for power (e.g. 2^3). Use ANS to reuse last result. Toggle between DEG/RAD for trig. On small screens the layout stacks — big touch targets included.</div>
    </aside>
  </div>

  <!-- History modal for small screens -->
  <div id="historyModal" style="position:fixed;inset:0;background:rgba(3,6,23,0.6);display:none;align-items:center;justify-content:center;padding:20px">
    <div style="width:640px;max-width:96vw;background:rgba(6,16,36,0.95);border-radius:12px;padding:14px;border:1px solid rgba(255,255,255,0.03)">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
        <h3 style="margin:0">History</h3>
        <div style="display:flex;gap:8px"><button class="btn" id="closeHist">Close</button></div>
      </div>
      <div id="historyDialog" style="max-height:360px;overflow:auto;color:var(--muted)"></div>
    </div>
  </div>

  <script>
    (function(){
      const exprEl = document.getElementById('expression');
      const resEl = document.getElementById('result');
      const buttons = document.getElementById('buttons');
      const modeBtn = document.getElementById('modeBtn');
      const histBtn = document.getElementById('histBtn');
      const historyModal = document.getElementById('historyModal');
      const historyDialog = document.getElementById('historyDialog');
      const historyList = document.getElementById('historyList');
      const closeHist = document.getElementById('closeHist');
      const clearHistory = document.getElementById('clearHistory');
      const panel = document.getElementById('panel');
      const openPanel = document.getElementById('openPanel');

      let expression = '';
      let memory = 0;
      let lastAns = 0;
      let angleMode = 'DEG';
      let history = [];

      function updateUI(){
        exprEl.textContent = expression || '0';
        resEl.textContent = (lastAns === undefined) ? '0' : String(lastAns);
        renderHistoryPanel();
      }

      function pushHistory(item){ history.unshift(item); if(history.length>80) history.pop(); renderHistoryPanel(); }

      function renderHistoryPanel(){
        historyList.innerHTML = history.length ? history.map(it=>`<div class=\"hist-item\" style=\"display:flex;justify-content:space-between;gap:10px\"><div style=\"flex:1\"><small style=\"color:var(--muted)\">${escapeHtml(it.expr)}</small></div><div style=\"font-weight:700\">${escapeHtml(String(it.result))}</div></div>`).join('') : '<div style=\"color:var(--muted)\">No history yet</div>';
      }

      function fact(n){ n = Math.floor(n); if(n<0) return NaN; if(n===0) return 1; let r=1; for(let i=1;i<=n;i++) r*=i; return r; }
      function makeContext(){
        const toRad = (x)=> angleMode==='DEG' ? x*Math.PI/180 : x;
        return {
          sin: (x)=>Math.sin(toRad(x)),
          cos: (x)=>Math.cos(toRad(x)),
          tan: (x)=>Math.tan(toRad(x)),
          asin: (x)=> (angleMode==='DEG'? Math.asin(x)*180/Math.PI : Math.asin(x)),
          acos: (x)=> (angleMode==='DEG'? Math.acos(x)*180/Math.PI : Math.acos(x)),
          atan: (x)=> (angleMode==='DEG'? Math.atan(x)*180/Math.PI : Math.atan(x)),
          ln: (x)=>Math.log(x),
          log: (x)=>Math.log10?Math.log10(x):Math.log(x)/Math.LN10,
          sqrt: (x)=>Math.sqrt(x),
          abs: (x)=>Math.abs(x),
          exp: (x)=>Math.exp(x),
          PI: Math.PI,
          E: Math.E,
          pi: Math.PI,
          e: Math.E,
          fact: fact,
          ans: lastAns
        };
      }

      function safeEval(input){
        try{
          if(!input) return 0;
          let expr = input.replace(/×/g,'*').replace(/÷/g,'/').replace(/\u00A0/g,'');
          expr = expr.replace(/(\d+(?:\.\d+)?)%/g,'($1/100)');
          expr = expr.replace(/(\d+(?:\.\d+)?)\!/g,'fact($1)');
          expr = expr.replace(/\^/g,'**');
          if(!/^[0-9+\-*/().!%^,\sA-Za-z*_\u005E]*$/.test(expr)) throw 'Invalid characters';

          const ctx = makeContext();
          const keys = Object.keys(ctx);
          const vals = keys.map(k=>ctx[k]);

          const func = new Function(...keys, 'return ' + expr + ';');
          const result = func(...vals);
          return result;
        }catch(e){
          return NaN;
        }
      }

      function evaluateExpression(){
        const cleaned = expression.replace(/ANS/g, String(lastAns || 0));
        const value = safeEval(cleaned);
        if(Number.isFinite(value)){
          lastAns = (Math.round((value+Number.EPSILON)*1e12)/1e12);
          pushHistory({expr: expression, result: lastAns});
        } else {
          lastAns = 'Error';
        }
        updateUI();
      }

      // delegated clicks (works for div.key elements too)
      buttons.addEventListener('click', e=>{
        const key = e.target.closest('[data-cmd]'); if(!key) return; const cmd = key.dataset.cmd; handleCmd(cmd);
      });

      function handleCmd(cmd){
        if(!cmd) return;
        switch(cmd){
          case 'C': expression=''; updateUI(); break;
          case 'DEL': expression = expression.slice(0,-1); updateUI(); break;
          case '=': evaluateExpression(); break;
          case 'MC': memory=0; updateUI(); break;
          case 'MR': expression += String(memory); updateUI(); break;
          case 'mPlus': memory += (Number(lastAns) || 0); updateUI(); break;
          case 'mMinus': memory -= (Number(lastAns) || 0); updateUI(); break;
          case 'ANS': expression += 'ANS'; updateUI(); break;
          case '%full': if(expression){ expression = '('+expression+')/100'; updateUI(); } break;
          case 'pi': expression += 'pi'; updateUI(); break;
          case 'e': expression += 'e'; updateUI(); break;
          case 'sqrt': expression += 'sqrt('; updateUI(); break;
          case 'ln': expression += 'ln('; updateUI(); break;
          case 'log': expression += 'log('; updateUI(); break;
          case 'sin': expression += 'sin('; updateUI(); break;
          case 'cos': expression += 'cos('; updateUI(); break;
          case 'tan': expression += 'tan('; updateUI(); break;
          case 'asin': expression += 'asin('; updateUI(); break;
          case 'acos': expression += 'acos('; updateUI(); break;
          case 'atan': expression += 'atan('; updateUI(); break;
          case 'abs': expression += 'abs('; updateUI(); break;
          case 'exp': expression += 'exp('; updateUI(); break;
          case '!': expression += '!'; updateUI(); break;
          default:
            expression += cmd; updateUI();
        }
      }

      modeBtn.addEventListener('click', ()=>{ angleMode = angleMode==='DEG' ? 'RAD' : 'DEG'; modeBtn.textContent = angleMode; });

      histBtn.addEventListener('click', ()=>{ historyDialog.innerHTML = history.length ? history.map(it=>`<div style="padding:8px;border-bottom:1px solid rgba(255,255,255,0.02)"><div style="font-size:14px;color:var(--muted)">${escapeHtml(it.expr)}</div><div style="font-weight:700">${escapeHtml(String(it.result))}</div></div>`).join('') : '<div style="color:var(--muted)">No history yet</div>'; historyModal.style.display='flex'; });
      closeHist && closeHist.addEventListener('click', ()=> historyModal.style.display='none');
      clearHistory.addEventListener('click', ()=>{ history=[]; renderHistoryPanel(); historyDialog && (historyDialog.innerHTML=''); });

      openPanel && openPanel.addEventListener('click', ()=>{ panel.style.display = panel.style.display === 'none' || !panel.style.display ? 'block' : 'none'; openPanel.textContent = panel.style.display === 'block' ? 'Close' : 'Options'; });

      document.getElementById('export').addEventListener('click', ()=>{
        if(!history.length) return alert('No history to export');
        const csv = history.map(h=>`"${h.expr.replace(/"/g,'""')}","${h.result}"`).join('\n');
        const blob = new Blob([csv],{type:'text/csv'}); const url = URL.createObjectURL(blob);
        const a = document.createElement('a'); a.href=url; a.download='calc-history.csv'; a.click(); URL.revokeObjectURL(url);
      });

      document.getElementById('themeViolet').addEventListener('click', ()=>{
        document.documentElement.style.setProperty('--accent-start','#9f7aea');
        document.documentElement.style.setProperty('--accent-end','#7c3aed');
        document.documentElement.style.setProperty('--accent-2-start','#06b6d4');
        document.documentElement.style.setProperty('--accent-2-end','#a78bfa');
      });
      document.getElementById('themeDefault').addEventListener('click', ()=>{
        document.documentElement.style.setProperty('--accent-start','#60a5fa');
        document.documentElement.style.setProperty('--accent-end','#6ee7b7');
        document.documentElement.style.setProperty('--accent-2-start','#7c3aed');
        document.documentElement.style.setProperty('--accent-2-end','#06b6d4');
      });

      // keyboard support
      window.addEventListener('keydown', e=>{
        const k = e.key;
        if((/^[0-9+\-*/().]$/).test(k)) { expression += k; updateUI(); }
        else if(k==='Enter'){ evaluateExpression(); }
        else if(k==='Backspace'){ expression = expression.slice(0,-1); updateUI(); }
        else if(k==='Escape'){ expression=''; updateUI(); }
        else if(k==='%'){ expression += '%'; updateUI(); }
        else if(k==='^'){ expression += '^'; updateUI(); }
      });

      function escapeHtml(s){ return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;'); }
      updateUI();

      // ensure panel visibility on load depending on screen size
      function adaptPanel(){ if(window.innerWidth <= 920) panel.style.display='none'; else panel.style.display='block'; }
      adaptPanel(); window.addEventListener('resize', adaptPanel);

    })();
  </script>
</body>
</html>

# calculator
A working calculator completely made from HTML, CSS, and JS.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Calculator</title>
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@300;400;500&family=Inter:wght@400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg:        #0f0f10;
      --surface:   #1a1a1d;
      --raised:    #232327;
      --border:    #2e2e34;
      --accent:    #d4ff4e;
      --accent-dk: #a8cc2a;
      --text-hi:   #f0f0f0;
      --text-lo:   #7a7a8a;
      --op-bg:     #26262d;
      --op-active: #d4ff4e;
      --eq-bg:     #d4ff4e;
      --eq-text:   #0f0f10;
      --danger:    #ff5c5c;
      --shadow:    0 8px 40px rgba(0,0,0,.55);
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: var(--bg);
      font-family: 'Inter', sans-serif;
    }

    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(var(--border) 1px, transparent 1px),
        linear-gradient(90deg, var(--border) 1px, transparent 1px);
      background-size: 40px 40px;
      opacity: .18;
      pointer-events: none;
    }

    .calc {
      width: 320px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      box-shadow: var(--shadow);
      overflow: hidden;
      position: relative;
    }

    .calc::before {
      content: '';
      position: absolute;
      top: 0; left: 50%; transform: translateX(-50%);
      width: 80px; height: 2px;
      background: var(--accent);
      border-radius: 0 0 4px 4px;
      box-shadow: 0 0 18px 4px rgba(212,255,78,.35);
    }

    .display {
      padding: 28px 24px 20px;
      border-bottom: 1px solid var(--border);
      min-height: 110px;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      align-items: flex-end;
      gap: 6px;
    }

    .expression {
      font-family: 'IBM Plex Mono', monospace;
      font-size: 13px;
      color: var(--text-lo);
      min-height: 18px;
      word-break: break-all;
      text-align: right;
      letter-spacing: .02em;
    }

    .main-display {
      font-family: 'IBM Plex Mono', monospace;
      font-size: 42px;
      font-weight: 300;
      color: var(--text-hi);
      letter-spacing: -.02em;
      word-break: break-all;
      text-align: right;
      line-height: 1;
      transition: font-size .1s;
    }

    .main-display.shrink { font-size: 28px; }

    .btn-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 1px;
      background: var(--border);
    }

    button {
      font-family: 'IBM Plex Mono', monospace;
      font-size: 17px;
      font-weight: 400;
      border: none;
      background: var(--raised);
      color: var(--text-hi);
      height: 70px;
      cursor: pointer;
      transition: background .12s, color .12s, transform .08s;
      -webkit-tap-highlight-color: transparent;
      outline: none;
      position: relative;
    }

    button:active { transform: scale(.92); }

    button:focus-visible {
      outline: 2px solid var(--accent);
      outline-offset: -2px;
      z-index: 1;
    }

    button.num { background: var(--raised); }
    button.num:hover { background: #2c2c32; }

    button.op {
      background: var(--op-bg);
      color: var(--accent);
      font-size: 20px;
    }
    button.op:hover { background: #2d2d36; }
    button.op.active {
      background: var(--accent);
      color: var(--eq-text);
    }

    button.fn {
      background: #202025;
      color: var(--text-lo);
      font-size: 15px;
    }
    button.fn:hover { background: #27272d; }
    button.fn.clear-active { color: var(--danger); }

    button.eq {
      background: var(--eq-bg);
      color: var(--eq-text);
      font-weight: 500;
      font-size: 22px;
    }
    button.eq:hover { background: var(--accent-dk); }

    button.zero {
      grid-column: span 2;
      text-align: left;
      padding-left: 28px;
      letter-spacing: .02em;
    }

    .btn-grid button:nth-child(1)  { border-radius: 0 0 0 16px; }
    .btn-grid button:last-child    { border-radius: 0 0 16px 0; }
  </style>
</head>
<body>

<div class="calc" role="application" aria-label="Calculator">
  <div class="display">
    <div class="expression" id="expression" aria-live="polite" aria-atomic="true"></div>
    <div class="main-display" id="main-display" aria-live="assertive" aria-atomic="true">0</div>
  </div>

  <div class="btn-grid">
    <button class="fn" id="btn-clear"    onclick="clearAll()"         aria-label="Clear">AC</button>
    <button class="fn"                   onclick="toggleSign()"        aria-label="Toggle sign">+/−</button>
    <button class="fn"                   onclick="percent()"           aria-label="Percent">%</button>
    <button class="op" data-op="/"       onclick="setOperator('/')"    aria-label="Divide">÷</button>

    <button class="num" onclick="appendDigit('7')">7</button>
    <button class="num" onclick="appendDigit('8')">8</button>
    <button class="num" onclick="appendDigit('9')">9</button>
    <button class="op" data-op="*"       onclick="setOperator('*')"    aria-label="Multiply">×</button>

    <button class="num" onclick="appendDigit('4')">4</button>
    <button class="num" onclick="appendDigit('5')">5</button>
    <button class="num" onclick="appendDigit('6')">6</button>
    <button class="op" data-op="-"       onclick="setOperator('-')"    aria-label="Subtract">−</button>

    <button class="num" onclick="appendDigit('1')">1</button>
    <button class="num" onclick="appendDigit('2')">2</button>
    <button class="num" onclick="appendDigit('3')">3</button>
    <button class="op" data-op="+"       onclick="setOperator('+')"    aria-label="Add">+</button>

    <button class="num zero" onclick="appendDigit('0')">0</button>
    <button class="num"      onclick="appendDot()">.</button>
    <button class="eq"       onclick="calculate()"                     aria-label="Equals">=</button>
  </div>
</div>

<script>
  let displayVal  = '0';
  let firstVal    = null;
  let operator    = null;
  let waitingNext = false;
  let expression  = '';
  let justEvaled  = false;

  const display    = document.getElementById('main-display');
  const exprEl     = document.getElementById('expression');
  const clearBtn   = document.getElementById('btn-clear');
  const opButtons  = document.querySelectorAll('.op');

  function render() {
    display.textContent = formatNumber(displayVal);
    display.classList.toggle('shrink', displayVal.replace('-','').length > 9);
    exprEl.textContent = expression;
    clearBtn.textContent = (displayVal === '0' && !firstVal) ? 'AC' : 'C';
    clearBtn.classList.toggle('clear-active', clearBtn.textContent === 'C');
  }

  function formatNumber(val) {
    if (val === 'Error') return 'Error';
    const num = parseFloat(val);
    if (isNaN(num)) return '0';
    if (Math.abs(num) >= 1e15 || (Math.abs(num) < 1e-7 && num !== 0)) {
      return num.toExponential(4);
    }
    return parseFloat(num.toPrecision(12)).toString();
  }

  function highlightOp() {
    opButtons.forEach(b => {
      b.classList.toggle('active', !waitingNext && b.dataset.op === operator && !justEvaled);
    });
  }

  function appendDigit(d) {
    if (displayVal === 'Error') clearAll();
    if (justEvaled) { displayVal = d; expression = ''; justEvaled = false; }
    else if (waitingNext) { displayVal = d; waitingNext = false; }
    else { displayVal = displayVal === '0' ? d : displayVal + d; }
    if (displayVal.replace('-','').length > 15) return;
    render(); highlightOp();
  }

  function appendDot() {
    if (displayVal === 'Error') clearAll();
    if (justEvaled || waitingNext) { displayVal = '0'; waitingNext = false; justEvaled = false; }
    if (!displayVal.includes('.')) displayVal += '.';
    render(); highlightOp();
  }

  function setOperator(op) {
    if (displayVal === 'Error') return;
    if (operator && waitingNext) { operator = op; highlightOp(); return; }
    if (firstVal !== null && !waitingNext) calculate(true);
    firstVal    = parseFloat(displayVal);
    operator    = op;
    waitingNext = true;
    justEvaled  = false;
    const opSymbols = { '+': '+', '-': '−', '*': '×', '/': '÷' };
    expression = formatNumber(String(firstVal)) + ' ' + opSymbols[op];
    render(); highlightOp();
  }

  function calculate(chaining = false) {
    if (operator === null || firstVal === null) return;
    const second = parseFloat(displayVal);
    const opSymbols = { '+': '+', '-': '−', '*': '×', '/': '÷' };
    if (!chaining) expression = formatNumber(String(firstVal)) + ' ' + opSymbols[operator] + ' ' + formatNumber(String(second)) + ' =';
    let result;
    switch (operator) {
      case '+': result = firstVal + second; break;
      case '-': result = firstVal - second; break;
      case '*': result = firstVal * second; break;
      case '/': result = second === 0 ? 'Error' : firstVal / second; break;
    }
    displayVal  = result === 'Error' ? 'Error' : String(parseFloat(result.toPrecision(12)));
    if (!chaining) { firstVal = null; operator = null; justEvaled = true; }
    else { firstVal = parseFloat(displayVal); waitingNext = true; }
    render(); highlightOp();
  }

  function clearAll() {
    displayVal  = '0';
    firstVal    = null;
    operator    = null;
    waitingNext = false;
    expression  = '';
    justEvaled  = false;
    render(); highlightOp();
  }

  function toggleSign() {
    if (displayVal === '0' || displayVal === 'Error') return;
    displayVal = displayVal.startsWith('-') ? displayVal.slice(1) : '-' + displayVal;
    render();
  }

  function percent() {
    if (displayVal === 'Error') return;
    displayVal = String(parseFloat(displayVal) / 100);
    render();
  }

  document.addEventListener('keydown', e => {
    if (e.key >= '0' && e.key <= '9') appendDigit(e.key);
    else if (e.key === '.')  appendDot();
    else if (e.key === '+')  setOperator('+');
    else if (e.key === '-')  setOperator('-');
    else if (e.key === '*')  setOperator('*');
    else if (e.key === '/') { e.preventDefault(); setOperator('/'); }
    else if (e.key === 'Enter' || e.key === '=') calculate();
    else if (e.key === 'Backspace') {
      if (displayVal.length > 1) displayVal = displayVal.slice(0,-1);
      else displayVal = '0';
      render();
    }
    else if (e.key === 'Escape') clearAll();
    else if (e.key === '%') percent();
  });

  render();
</script>
</body>
</html>

`<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Secret Sequence</title>
<style>
  :root{
    --bg:#1c1f26;
    --panel:#262b35;
    --ink:#eef1f5;
    --muted:#8b93a3;
    --accent:#5ac8a8;
    --wrong:#e2604f;
    --btn:#333a47;
    --btn-hover:#3f4757;
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    min-height:100vh;
    background:var(--bg);
    color:var(--ink);
    font-family:'Trebuchet MS', system-ui, sans-serif;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:32px 16px;
  }
  .card{
    background:var(--panel);
    border-radius:16px;
    padding:32px 28px 28px;
    max-width:460px;
    width:100%;
    text-align:center;
    box-shadow:0 20px 50px rgba(0,0,0,.35);
  }
  h1{
    font-size:1.3rem;
    margin:0 0 4px;
    letter-spacing:.02em;
  }
  .sub{
    color:var(--muted);
    font-size:.85rem;
    margin:0 0 22px;
  }
  .grid{
    display:grid;
    grid-template-columns:repeat(5, 1fr);
    gap:10px;
    margin-bottom:20px;
  }
  .btn{
    aspect-ratio:1/1;
    border:none;
    border-radius:10px;
    background:var(--btn);
    color:var(--ink);
    font-size:1.2rem;
    font-weight:600;
    cursor:pointer;
    transition:transform .1s ease, background .15s ease;
  }
  .btn:hover{background:var(--btn-hover);}
  .btn:active{transform:scale(.93);}
  .btn.correct-flash{background:var(--accent); color:#0b1512;}
  .btn.wrong-flash{background:var(--wrong); color:#fff; animation:shake .3s;}
  @keyframes shake{
    0%,100%{transform:translateX(0);}
    25%{transform:translateX(-4px);}
    75%{transform:translateX(4px);}
  }

  .progress{
    display:flex;
    justify-content:center;
    gap:6px;
    margin-bottom:18px;
    min-height:10px;
  }
  .dot{
    width:10px;height:10px;border-radius:50%;
    background:#3a4150;
    transition:background .15s ease;
  }
  .dot.filled{background:var(--accent);}

  .status{
    font-size:.85rem;
    color:var(--muted);
    min-height:20px;
    margin-bottom:10px;
  }
  .status.error{color:var(--wrong);}

  .reveal{
    display:none;
    margin-top:6px;
    padding:18px;
    border-radius:10px;
    background:linear-gradient(135deg, rgba(90,200,168,.15), rgba(90,200,168,.05));
    border:1px solid var(--accent);
  }
  .reveal.show{display:block;}
  .reveal .label{
    font-size:.7rem;
    text-transform:uppercase;
    letter-spacing:.12em;
    color:var(--accent);
    margin-bottom:6px;
  }
  .reveal .code{
    font-size:1.6rem;
    font-weight:700;
    letter-spacing:.06em;
  }

  .reset{
    margin-top:16px;
    background:none;
    border:1px solid #454c5c;
    color:var(--muted);
    padding:8px 16px;
    border-radius:8px;
    font-size:.8rem;
    cursor:pointer;
  }
  .reset:hover{color:var(--ink); border-color:var(--muted);}
</style>
</head>
<body>

<div class="card">
  <h1>🔒 Secret Sequence</h1>
  <p class="sub">Press the buttons in the correct order to unlock the code.</p>

  <div class="progress" id="progress"></div>

  <div class="grid" id="grid"></div>

  <p class="status" id="status">&nbsp;</p>

  <div class="reveal" id="reveal">
    <div class="label">Unlocked</div>
    <div class="code" id="code"></div>
  </div>

  <button class="reset" onclick="resetGame()">Reset</button>
</div>

<script>
  // ---- EDIT THESE TWO LINES TO CHANGE THE PUZZLE ----
  const SECRET_ORDER = [3, 7, 1, 9, 2, 5, 8, 4, 6, 10]; // order buttons must be pressed in
  const SECRET_CODE  = "YOU FOUND IT";                   // what appears when solved
  // -----------------------------------------------------

  const grid = document.getElementById('grid');
  const progressEl = document.getElementById('progress');
  const statusEl = document.getElementById('status');
  const revealEl = document.getElementById('reveal');
  const codeEl = document.getElementById('code');

  let step = 0;

  // build 10 buttons, numbered 1-10, shuffled visually so order isn't obvious left-to-right
  const numbers = [1,2,3,4,5,6,7,8,9,10];
  // simple shuffle for display order (positions are fixed once loaded)
  for (let i = numbers.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [numbers[i], numbers[j]] = [numbers[j], numbers[i]];
  }

  numbers.forEach(n => {
    const b = document.createElement('button');
    b.className = 'btn';
    b.textContent = n;
    b.dataset.value = n;
    b.addEventListener('click', () => handlePress(n, b));
    grid.appendChild(b);
  });

  // build progress dots
  for (let i = 0; i < SECRET_ORDER.length; i++) {
    const d = document.createElement('div');
    d.className = 'dot';
    progressEl.appendChild(d);
  }
  const dots = progressEl.querySelectorAll('.dot');

  function handlePress(value, btnEl) {
    if (revealEl.classList.contains('show')) return; // already solved

    if (value === SECRET_ORDER[step]) {
      step++;
      dots[step - 1].classList.add('filled');
      flash(btnEl, 'correct-flash');
      statusEl.textContent = '';
      statusEl.classList.remove('error');

      if (step === SECRET_ORDER.length) {
        setTimeout(() => {
          codeEl.textContent = SECRET_CODE;
          revealEl.classList.add('show');
          statusEl.textContent = 'Sequence complete!';
        }, 250);
      }
    } else {
      flash(btnEl, 'wrong-flash');
      statusEl.textContent = 'Not quite — sequence reset.';
      statusEl.classList.add('error');
      step = 0;
      dots.forEach(d => d.classList.remove('filled'));
    }
  }

  function flash(el, cls) {
    el.classList.add(cls);
    setTimeout(() => el.classList.remove(cls), 200);
  }

  function resetGame() {
    step = 0;
    dots.forEach(d => d.classList.remove('filled'));
    revealEl.classList.remove('show');
    statusEl.textContent = '';
    statusEl.classList.remove('error');
  }
</script>

</body>
</html>`

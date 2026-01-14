# Abschlussfahrt
<!doctype html>
<html lang="de">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Abschlussfahrt – Countdown</title>
  <style>
    :root{
      --bg1:#0b1020;
      --bg2:#140a2f;
      --text: rgba(255,255,255,.92);
      --muted: rgba(255,255,255,.70);
    }

    *{box-sizing:border-box}
    html,body{height:100%}

    body{
      margin:0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial;
      color:var(--text);
      background: linear-gradient(160deg, var(--bg1), var(--bg2));
      overflow:hidden;
    }

    /* 🚍 Bus-Animation im Hintergrund */
    .road{
      position:fixed;
      bottom:60px;
      left:0;
      width:100%;
      height:140px;
      pointer-events:none;
      overflow:hidden;
      opacity: .9;
    }

    .bus{
      position:absolute;
      bottom:0;
      font-size:72px;
      animation: drive 18s linear infinite;
      will-change: transform;
      filter: drop-shadow(0 10px 18px rgba(0,0,0,.35));
    }

    .bus.b2{ animation-delay: -6s;  bottom: 10px; font-size:64px; opacity:.85; }
    .bus.b3{ animation-delay: -12s; bottom: 0px; font-size:70px; opacity:.95; }

    @keyframes drive{
      from{ transform: translateX(-200px); }
      to{ transform: translateX(110vw); }
    }

    .wrap{
      min-height:100%;
      display:grid;
      place-items:center;
      padding:28px 18px;
      position:relative;
      z-index:2;
    }

    .card{
      width:min(900px, 100%);
      background: rgba(255,255,255,.08);
      border: 1px solid rgba(255,255,255,.12);
      border-radius: 22px;
      padding: 32px;
      text-align:center;
      backdrop-filter: blur(10px);
      box-shadow: 0 18px 60px rgba(0,0,0,.35);
    }

    h1{
      margin:0 0 10px;
      font-size: clamp(36px, 5vw, 56px);
      letter-spacing:-0.02em;
    }

    .subtitle{
      color: var(--muted);
      margin:0 0 24px;
      line-height:1.4;
    }

    .grid{
      display:grid;
      grid-template-columns: repeat(4, 1fr);
      gap:16px;
    }

    .tile{
      background: rgba(255,255,255,.10);
      border: 1px solid rgba(255,255,255,.10);
      border-radius:16px;
      padding:16px 10px;
    }

    .num{
      font-size: clamp(32px, 4vw, 52px);
      font-weight:800;
      font-variant-numeric: tabular-nums;
    }

    .label{
      font-size:12px;
      letter-spacing:.12em;
      color:var(--muted);
      text-transform:uppercase;
      margin-top:4px;
    }

    .done{
      display:none;
      margin-top:20px;
      font-size:22px;
      padding: 14px 16px;
      border-radius: 16px;
      background: rgba(255,255,255,.10);
      border: 1px solid rgba(255,255,255,.12);
    }

    .small{
      margin-top:14px;
      color: var(--muted);
      font-size: 13px;
    }

    @media(max-width:700px){
      .grid{ grid-template-columns: repeat(2, 1fr); }
      .road{ bottom: 40px; }
    }
  </style>
</head>
<body>

  <!-- 🚍 Hintergrund-Busse -->
  <div class="road" aria-hidden="true">
    <div class="bus b1">🚌</div>
    <div class="bus b2">🚌</div>
    <div class="bus b3">🚌</div>
  </div>

  <div class="wrap">
    <main class="card">
      <h1>Abschlussfahrt</h1>
      <p class="subtitle">
        Countdown bis <strong>04.05.2026 – 09:00 Uhr</strong> (Europe/Berlin)
      </p>

      <div class="grid" aria-live="polite">
        <div class="tile"><div class="num" id="days">–</div><div class="label">Tage</div></div>
        <div class="tile"><div class="num" id="hours">–</div><div class="label">Stunden</div></div>
        <div class="tile"><div class="num" id="minutes">–</div><div class="label">Minuten</div></div>
        <div class="tile"><div class="num" id="seconds">–</div><div class="label">Sekunden</div></div>
      </div>

      <div class="done" id="done">🎉 Es geht los – Abschlussfahrt!</div>
      <div class="small" id="debugLine"></div>
    </main>
  </div>

  <script>
    // ✅ Zielzeit: 4. Mai 2026, 09:00 Uhr Europe/Berlin
    // Im Mai ist Berlin i.d.R. UTC+02:00, also 07:00 UTC.
    const target = new Date(Date.UTC(2026, 4, 4, 7, 0, 0)); // Monat 4 = Mai

    const d = document.getElementById("days");
    const h = document.getElementById("hours");
    const m = document.getElementById("minutes");
    const s = document.getElementById("seconds");
    const done = document.getElementById("done");
    const debugLine = document.getElementById("debugLine");

    const pad = n => String(n).padStart(2, "0");

    function formatBerlin(date){
      return new Intl.DateTimeFormat("de-DE", {
        timeZone: "Europe/Berlin",
        weekday: "short",
        day: "2-digit",
        month: "2-digit",
        year: "numeric",
        hour: "2-digit",
        minute: "2-digit",
        second: "2-digit"
      }).format(date);
    }

    function tick(){
      const now = new Date();
      let diff = target.getTime() - now.getTime();

      // Debug-Zeile (hilft, falls irgendwas komisch ist)
      debugLine.textContent = `Jetzt (Berlin): ${formatBerlin(now)} | Ziel (Berlin): ${formatBerlin(target)}`;

      if(diff <= 0){
        d.textContent = "0";
        h.textContent = "00";
        m.textContent = "00";
        s.textContent = "00";
        done.style.display = "block";
        return;
      }

      const total = Math.floor(diff / 1000);
      const days = Math.floor(total / 86400);
      const hours = Math.floor((total % 86400) / 3600);
      const minutes = Math.floor((total % 3600) / 60);
      const seconds = total % 60;

      d.textContent = String(days);
      h.textContent = pad(hours);
      m.textContent = pad(minutes);
      s.textContent = pad(seconds);

      done.style.display = "none";
    }

    tick();
    setInterval(tick, 1000);
  </script>
</body>
</html>

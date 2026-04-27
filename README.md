<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>DSAO — Deep Space Anomaly Observatory</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">

  <meta name="description" content="Deep Space Anomaly Observatory — precision systems for analyzing unexplained cosmic phenomena." />
  <meta name="theme-color" content="#0a0b0f" />

  <meta property="og:type" content="website" />
  <meta property="og:title" content="DSAO — Deep Space Anomaly Observatory" />
  <meta property="og:description" content="Advanced observation systems for deep-space anomaly analysis." />
  <meta property="og:image" content="/assets/og-image.png" />
  <meta property="og:url" content="https://yourdomain.com" />

  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="DSAO — Deep Space Anomaly Observatory" />
  <meta name="twitter:description" content="Precision engineered astronomy systems." />
  <meta name="twitter:image" content="/assets/og-image.png" />

  <link rel="icon" href="/assets/favicon.ico" />

  <style>
    :root {
      --bg: #0a0b0f;
      --panel: rgba(255, 255, 255, 0.06);
      --border: rgba(255, 255, 255, 0.12);
      --text: #e6e6eb;
      --muted: #a1a1aa;
      --accent: linear-gradient(135deg, #d4af37, #f5e6b2);
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background:
        radial-gradient(1200px 600px at 20% -10%, #1a1b24, transparent),
        radial-gradient(800px 400px at 90% 10%, #14151c, transparent),
        var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      opacity: 0;
      transition: opacity 1.2s ease;
    }

    body.loaded { opacity: 1; }

    .container { width: 100%; max-width: 920px; padding: 48px; }

    .card {
      background: var(--panel);
      backdrop-filter: blur(18px);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 56px;
      box-shadow: 0 40px 80px rgba(0,0,0,0.55);
      transition: transform 0.6s cubic-bezier(.16,1,.3,1), box-shadow 0.6s cubic-bezier(.16,1,.3,1);
    }

    .card:hover { transform: translateY(-6px); box-shadow: 0 60px 120px rgba(0,0,0,0.65); }

    h1 { font-size: 42px; font-weight: 500; letter-spacing: -0.02em; margin: 0 0 16px; }

    .accent { background: var(--accent); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }

    p { font-size: 18px; line-height: 1.6; color: var(--muted); max-width: 640px; }

    .actions { margin-top: 40px; display: flex; gap: 16px; }

    .btn {
      padding: 16px 28px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: rgba(255,255,255,0.05);
      color: var(--text);
      font-size: 15px;
      font-weight: 500;
      cursor: pointer;
      transition: all 0.4s ease;
    }

    .btn.primary {
      background: var(--accent);
      color: #0a0b0f;
      border: none;
      box-shadow: 0 10px 30px rgba(212,175,55,0.35);
    }

    .btn:hover { transform: translateY(-2px); box-shadow: 0 15px 40px rgba(0,0,0,0.4); }

    .footer { margin-top: 48px; font-size: 13px; color: var(--muted); opacity: 0.7; }

    @media (max-width: 680px) {
      .card { padding: 36px; }
      h1 { font-size: 32px; }
    }
  </style>
</head>
<body onload="document.body.classList.add('loaded')">
  <div class="container">
    <div class="card">
      <h1><span class="accent">DSAO</span> — Deep Space Anomaly Observatory</h1>
      <p>Advanced observation systems for identifying, modeling, and analyzing unexplained deep-space phenomena — engineered with precision and clarity.</p>
      <div class="actions">
        <button class="btn primary">Download Package</button>
        <button class="btn">Documentation</button>
      </div>
      <div class="footer">© 2026 Deep Space Anomaly Observatory</div>
    </div>
  </div>
</body>
</html>
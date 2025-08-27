<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Zayrah Grocery | Fresh • Local • Everyday</title>
  <meta name="description" content="Zayrah Grocery — your friendly neighborhood store for fresh produce, pantry staples, and everyday essentials." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#0b1410;           /* deep green-black */
      --card:#101c16;         /* dark card */
      --muted:#2c3c34;        /* soft divider */
      --brand:#3ddc84;        /* zesty green */
      --brand-2:#a8ffcb;      /* light accent */
      --text:#e9f5ee;         /* primary text */
      --text-dim:#b9c9c1;     /* secondary */
      --warn:#ffe08a;         /* promo tag */
      --shadow: 0 10px 30px rgba(0,0,0,.35);
      --radius: 18px;
    }
    *{box-sizing:border-box}
    html,body{margin:0;height:100%;}
    body{font-family:Inter,system-ui,Segoe UI,Roboto,Helvetica,Arial,sans-serif;background:linear-gradient(180deg,var(--bg),#0f1a14 60%, #0a120e);color:var(--text);}
    a{color:inherit;text-decoration:none}
    .container{max-width:1120px;margin-inline:auto;padding:24px}
    header{position:sticky;top:0;backdrop-filter:saturate(150%) blur(10px);background:rgba(11,20,16,.7);border-bottom:1px solid rgba(255,255,255,.06);z-index:50}
    nav{display:flex;align-items:center;justify-content:space-between;gap:16px}
    .logo{display:flex;align-items:center;gap:10px;font-weight:800;letter-spacing:.3px}
    .logo-mark{width:36px;height:36px;border-radius:12px;background:conic-gradient(from 210deg at 50% 50%, var(--brand), var(--brand-2));display:grid;place-items:center;box-shadow:var(--shadow)}
    .logo-mark svg{filter:drop-shadow(0 2px 8px rgba(0,0,0,.35))}
    .nav-links{display:flex;gap:18px;flex-wrap:wrap}
    .btn{display:inline-flex;align-items:center;gap:10px;padding:10px 14px;border-radius:999px;background:var(--brand);color:#0a120e;font-weight:700;box-shadow:0 8px 20px rgba(61,220,132,.25);border:1px solid rgba(10,18,14,.1)}
    .btn.ghost{background:transparent;color:var(--text);border:1px solid rgba(255,255,255,.1)}

    /* Hero */
    .hero{display:grid;grid-template-columns:1.2fr .8fr;gap:28px;align-items:center;padding-top:26px}
    .hero-card{background:radial-gradient(1200px 500px at -20% -50%, rgba(61,220,132,.25), transparent 60%), linear-gradient(180deg, rgba(255,255,255,.05), rgba(255,255,255,0));padding:32px;border:1px solid rgba(255,255,255,.08);border-radius:var(--radius);box-shadow:var(--shadow)}
    .hero h1{font-size:clamp(28px, 4vw, 44px);line-height:1.08;margin:0 0 12px}
    .hero p{color:var(--text-dim);margin:0 0 18px}
    .chips{display:flex;flex-wrap:wrap;gap:10px;margin:12px 0 0}
    .chip{font-size:13px;padding:8px 12px;border:1px solid rgba(255,255,255,.12);border-radius:999px;color:var(--text-dim);background:rgba(255,255,255,.03)}
    .hours{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:20px}
    .hours .card{background:var(--card);padding:14px;border-radius:12px;border:1px solid rgba(255,255,255,.06)}

    /* Grid */
    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
    .card{background:linear-gradient(180deg, rgba(255,255,255,.03), rgba(255,255,255,.01));border:1px solid rgba(255,255,255,.06);border-radius:var(--radius);padding:18px;box-shadow:var(--shadow)}
    .tag{display:inline-flex;align-items:center;gap:8px;font-size:12px;padding:6px 10px;border-radius:999px;background:rgba(61,220,132,.12);border:1px solid rgba(61,220,132,.35);color:var(--brand)}
    .price{font-weight:800;font-size:20px;margin-top:6px}
    .muted{color:var(--text-dim)}

    /* Deals */
    .deals{display:grid;grid-template-columns:2fr 1fr;gap:16px;align-items:stretch}
    .banner{background:linear-gradient(135deg, rgba(61,220,132,.2), rgba(61,220,132,.05));border:1px dashed rgba(61,220,132,.45);padding:22px;border-radius:var(--radius)}
    .coupon{font-family:ui-monospace, SFMono-Regular, Menlo, monospace; letter-spacing:.4px;background:rgba(0,0,0,.35);padding:8px 10px;border-radius:10px;border:1px solid rgba(255,255,255,.12);display:inline-block}

    /* Footer */
    footer{border-top:1px solid rgba(255,255,255,.08);margin-top:40px}

    /* Responsive */
    @media (max-width: 900px){
      .hero{grid-template-columns:1fr}
      .deals{grid-template-columns:1fr}
      .grid{grid-template-columns:1fr 1fr}
    }
    @media (max-width: 620px){
      .grid{grid-template-columns:1fr}
      .nav-links{display:none}
    }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <nav>
        <a href="#" class="logo" aria-label="Zayrah Grocery Home">
          <span class="logo-mark" aria-hidden="true">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M4 12c4.5-6.5 11.5-6.5 16 0-4.5 6.5-11.5 6.5-16 0Z" stroke="#0a120e" stroke-width="1.8" fill="currentColor"/>
            </svg>
          </span>
          <span>Zayrah <span style="color:var(--brand)">Grocery</span></span>
        </a>
        <div class="nav-links">
          <a href="#products" class="muted">Products</a>
          <a href="#deals" class="muted">Deals</a>
          <a href="#hours" class="muted">Hours</a>
          <a href="#location" class="muted">Location</a>
          <a href="#contact" class="muted">Contact</a>
        </div>
        <a class="btn" href="https://wa.me/0000000000" target="_blank" rel="noopener">Order on WhatsApp</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="container hero">
      <div class="hero-card">
        <h1>Fresh, fast, and friendly — every day.</h1>
        <p>Your neighborhood store for crisp produce, pantry staples, and daily essentials. Free delivery above <strong>AED 30</strong> within 3 km.</p>
        <div class="chips" aria-label="Store highlights">
          <span class="chip">🥬 Fresh produce daily</span>
          <span class="chip">🛵 Quick delivery</span>
          <span class="chip">💳 Card & cash accepted</span>
          <span class="chip">♻️ Eco bags available</span>
        </div>
        <div style="display:flex;gap:10px;margin-top:18px">
          <a class="btn" href="#deals">See Today’s Deals</a>
          <a class="btn ghost" href="#products">Browse Products</a>
        </div>
        <div class="hours" id="hours">
          <div class="card">
            <div class="muted" style="font-size:12px">Open Hours</div>
            <div style="font-weight:800">7:00 AM – 12:00 AM</div>
            <div class="muted" style="font-size:12px">Mon – Sun</div>
          </div>
          <div class="card">
            <div class="muted" style="font-size:12px">Contact</div>
            <div style="font-weight:800"><a href="tel:+971000000000">+971 00 000 0000</a></div>
            <div class="muted" style="font-size:12px"><a href="mailto:hello@zayrahgrocery.example">hello@zayrahgrocery.example</a></div>
          </div>
        </div>
      </div>
      <div>
        <div class="card" style="height:100%;display:grid;place-items:center;text-align:center">
          <div>
            <div class="tag" style="margin-bottom:10px">New</div>
            <h3 style="margin:0">Organic Veg Box</h3>
            <p class="muted" style="margin:6px 0 12px">Seasonal mix for families (10–12 items)</p>
            <div class="price">AED 39.00</div>
            <div style="margin-top:14px">
              <a class="btn" href="#contact">Order Now</a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="products" class="container" aria-labelledby="products-title">
      <h2 id="products-title" style="margin:10px 0 8px">Popular Products</h2>
      <p class="muted" style="margin-top:0">Add your best-sellers here. Replace images, names, and prices.</p>
      <div class="grid" style="margin-top:12px">
        <article class="card">
          <div class="muted" style="font-size:12px">Category • Produce</div>
          <h3 style="margin:6px 0 4px">Bananas (1 kg)</h3>
          <div class="price">AED 6.50</div>
          <p class="muted">Sweet and fresh from local farms.</p>
        </article>
        <article class="card">
          <div class="muted" style="font-size:12px">Bakery</div>
          <h3 style="margin:6px 0 4px">Arabic Bread (6 pcs)</h3>
          <div class="price">AED 4.00</div>
          <p class="muted">Baked daily, soft and warm.</p>
        </article>
        <article class="card">
          <div class="muted" style="font-size:12px">Dairy</div>
          <h3 style="margin:6px 0 4px">Fresh Milk (1 L)</h3>

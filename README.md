<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Pink Bean Café Menu</title>
  <meta name="description" content="Welcome to Pink Bean Café — explore our handcrafted coffee and treats menu." />
  <style>
    :root{
      --bg:#1e0b1d;
      --card:#2a0f27;
      --accent:hotpink;
      --muted:#f5cce8;
      --glass:rgba(255,255,255,0.05)
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:'Poppins',ui-sans-serif,system-ui,-apple-system,'Segoe UI',Roboto,'Helvetica Neue',Arial;color:#ffe4f7;background:linear-gradient(180deg,var(--bg),#120513);-webkit-font-smoothing:antialiased}
    header{padding:20px 24px;display:flex;align-items:center;justify-content:space-between;background-color:#2a0f27}
    .logo{display:flex;gap:12px;align-items:center}
    .logo .mark{width:44px;height:44px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#ff8cc6);display:flex;align-items:center;justify-content:center;color:white;font-weight:700}
    nav{display:flex;gap:12px}
    nav a{color:var(--muted);text-decoration:none;padding:8px 12px;border-radius:8px;font-size:15px;transition:background .3s}
    nav a:hover{background:rgba(255,255,255,0.1)}
    nav a.cta{background:linear-gradient(90deg,var(--accent),#ff8cc6);color:white}
    .container{max-width:1100px;margin:18px auto;padding:0 20px}
    .hero{text-align:center;padding:50px 20px}
    h1{margin:0 0 12px;font-size:36px;line-height:1.1;color:var(--accent)}
    p.lead{margin:0 auto;color:var(--muted);max-width:600px;font-size:18px}
    .menu-section{margin-top:40px}
    .menu-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:18px;margin-top:20px}
    .menu-item{background:var(--card);padding:18px;border-radius:12px;text-align:center;transition:transform .2s}
    .menu-item:hover{transform:translateY(-4px)}
    .menu-item h3{margin:10px 0 6px;color:var(--accent)}
    .menu-item p{margin:0;color:var(--muted);font-size:14px}
    .price{font-weight:600;color:white;margin-top:8px}
    footer{margin-top:50px;padding:24px 0;color:var(--muted);font-size:14px;text-align:center;background-color:#2a0f27}
    @media (max-width:640px){h1{font-size:28px}}
  </style>
</head>
<body>
  <header class="container">
    <div class="logo">
      <div class="mark">☕</div>
      <div>
        <div style="font-weight:700">Pink Bean Café</div>
        <div style="font-size:12px;color:var(--muted)">Fresh brews • Sweet vibes</div>
      </div>
    </div>
    <nav>
      <a href="#menu">Menu</a>
      <a href="#about">About</a>
      <a href="#contact" class="cta">Order Now</a>
    </nav>
  </header>

  <main class="container">
    <section class="hero">
      <h1>Welcome to Pink Bean Café</h1>
      <p class="lead">Indulge in our handcrafted coffees, artisan pastries, and cozy atmosphere — where every sip feels like a hug in hot pink.</p>
    </section>

    <section id="menu" class="menu-section">
      <h2 style="color:var(--accent);text-align:center">Our Menu</h2>
      <div class="menu-grid">
        <div class="menu-item">
          <h3>Espresso</h3>
          <p>Rich, bold, and perfectly extracted from our finest beans.</p>
          <div class="price">$3.00</div>
        </div>
        <div class="menu-item">
          <h3>Latte</h3>
          <p>Creamy milk meets espresso in a smooth hot pink swirl of flavor.</p>
          <div class="price">$4.50</div>
        </div>
        <div class="menu-item">
          <h3>Cappuccino</h3>
          <p>Balanced foam and espresso harmony — dusted with cocoa.</p>
          <div class="price">$4.00</div>
        </div>
        <div class="menu-item">
          <h3>Mocha</h3>
          <p>Chocolate and coffee unite for your perfect sweet moment.</p>
          <div class="price">$4.75</div>
        </div>
        <div class="menu-item">
          <h3>Cold Brew</h3>
          <p>Steeped for 16 hours — cool, refreshing, and energizing.</p>
          <div class="price">$3.50</div>
        </div>
        <div class="menu-item">
          <h3>Strawberry Bliss</h3>
          <p>Signature pink drink — chilled strawberry milk with a hint of coffee.</p>
          <div class="price">$5.00</div>
        </div>
      </div>
    </section>

    <section id="about" style="margin-top:50px;text-align:center">
      <h2 style="color:var(--accent)">About Us</h2>
      <p style="color:var(--muted);max-width:600px;margin:0 auto">Pink Bean Café is your local spot for relaxation, conversation, and delicious coffee. Our passion is crafting drinks that make you smile, served with warmth and style.</p>
    </section>

    <section id="contact" style="margin-top:50px;text-align:center">
      <h2 style="color:var(--accent)">Get in Touch</h2>
      <p style="color:var(--muted)">Email: <a href="mailto:hello@pinkbeancafe.com" style="color:var(--accent)">hello@pinkbeancafe.com</a></p>
      <p style="color:var(--muted)">Visit us: 123 Brew Street, Coffee City ☕</p>
    </section>

    <footer>
      © <span id="year"></span> Pink Bean Café — Savor the moment.
    </footer>
  </main>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>

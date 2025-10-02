[index.html.txt](https://github.com/user-attachments/files/22654725/index.html.txt)
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Sweets Worl — Sweet Shop</title>
  <meta name="description" content="Sweets Worl — Homemade chocolates, cakes and candies. Visit us near School No.179 in Chilonzor, Tashkent." />
  <style>
    :root{
      --pink:#FF6FA3;
      --cream:#FFF6F8;
      --dark:#333;
      --accent:#FFD166;
      --card-bg: #ffffffcc;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      background: linear-gradient(180deg, #FFF0F6 0%, #FFF9F2 100%);
      color:var(--dark);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.4;
    }
    header{
      padding:24px;
      display:flex;
      gap:16px;
      align-items:center;
      justify-content:space-between;
      max-width:1100px;
      margin:0 auto;
    }
    .brand{
      display:flex;
      gap:12px;
      align-items:center;
    }
    .logo{
      width:64px;height:64px;
      border-radius:14px;
      background:conic-gradient(from 120deg,#FFD166,#FF6FA3,#B47CFF);
      display:flex;align-items:center;justify-content:center;
      color:white;font-weight:700;font-size:20px;
      box-shadow:0 6px 18px rgba(0,0,0,0.08);
    }
    h1{margin:0;font-size:20px}
    .sub{font-size:13px;color:#666}
    .contact{
      text-align:right;
      font-size:14px;
    }
    .contact a{color:var(--dark); text-decoration:none; font-weight:600}
    main{max-width:1100px;margin:0 auto;padding:12px;}
    .hero{
      display:grid;
      grid-template-columns: 1fr 420px;
      gap:20px;
      align-items:center;
      margin:18px 0 28px;
    }
    .hero-card{
      padding:28px;border-radius:18px;background:var(--card-bg);
      box-shadow:0 8px 30px rgba(0,0,0,0.06);
    }
    .hero h2{margin-top:0;font-size:28px}
    .cta{
      margin-top:14px;
      display:inline-block;
      background:linear-gradient(90deg,var(--pink),#FF9BC0);
      color:white;padding:10px 18px;border-radius:12px;
      text-decoration:none;font-weight:700;
      box-shadow:0 8px 18px rgba(255,111,163,0.18);
    }
    .features{display:flex;gap:12px;flex-wrap:wrap;margin-top:16px}
    .feat{background:#fff;border-radius:10px;padding:10px 12px;font-size:14px;box-shadow:0 6px 16px rgba(0,0,0,0.04)}
    /* Gallery */
    .gallery-grid{
      display:grid;
      grid-template-columns: repeat(auto-fit,minmax(200px,1fr));
      gap:12px;
      margin:18px 0;
    }
    .card{
      background:var(--card-bg);
      border-radius:14px;overflow:hidden;
      box-shadow:0 8px 24px rgba(0,0,0,0.06);display:flex;flex-direction:column;
    }
    .card img{width:100%;height:180px;object-fit:cover;display:block}
    .card .info{padding:10px 12px}
    .card h3{margin:0;font-size:16px}
    .card p{margin:6px 0 0;color:#666;font-size:13px}
    /* Footer */
    footer{
      margin-top:28px;padding:20px;border-radius:12px;background:#fff8f9;
      max-width:1100px;margin-left:auto;margin-right:auto;display:flex;justify-content:space-between;align-items:center;
      gap:12px;flex-wrap:wrap;
    }
    .address{font-size:14px}
    .phone{font-weight:700;color:var(--pink)}
    /* Lightbox */
    .lightbox{
      position:fixed;inset:0;background:rgba(0,0,0,0.6);display:none;align-items:center;justify-content:center;padding:20px;z-index:2000;
    }
    .lightbox img{max-width:90%;max-height:90%;border-radius:12px;box-shadow:0 8px 40px rgba(0,0,0,0.6)}
    .close-btn{
      position:fixed;right:20px;top:20px;background:white;border-radius:10px;padding:6px 10px;font-weight:700;cursor:pointer;box-shadow:0 6px 18px rgba(0,0,0,0.2)
    }
    @media(max-width:880px){
      .hero{grid-template-columns:1fr}
      .hero-card{order:2}
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo">SW</div>
      <div>
        <h1>Sweets Worl</h1>
        <div class="sub">Welcome to the world of sweetness</div>
      </div>
    </div>
    <div class="contact">
      <div>Call us: <a href="tel:+998998294941" class="phone">+998 99 829 4941</a></div>
      <div class="sub">Open daily · Fresh & homemade</div>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="hero-card">
        <h2>Treat yourself — delicious sweets made with love</h2>
        <p>Homemade chocolates, fruity caramels, custom cakes and more. Perfect for birthdays, holidays, and small celebrations. Family-friendly and kid-approved!</p>
        <a href="#gallery" class="cta">See our sweets</a>

        <div class="features" aria-hidden="false">
          <div class="feat">🎂 Custom cakes</div>
          <div class="feat">🍫 Handmade chocolates</div>
          <div class="feat">🍬 Party packs</div>
          <div class="feat">🚚 Local delivery</div>
        </div>
      </div>

      <div style="border-radius:18px;overflow:hidden;">
        <!-- Hero image placeholder -->
        <img src="https://picsum.photos/seed/sweets-hero/800/600" alt="Sweets hero" style="width:100%;height:100%;object-fit:cover;display:block;">
      </div>
    </section>

    <section id="gallery">
      <h2 style="margin:0 0 12px">Our sweets gallery</h2>
      <div class="gallery-grid">
        <!-- Replace these picsum URLs with your real product images -->
        <div class="card" onclick="openLightbox(this)">
          <img data-large="https://picsum.photos/seed/candy1/1200/900" src="https://picsum.photos/seed/candy1/600/400" alt="Colorful candies">
          <div class="info"><h3>Colorful Candies</h3><p>Assorted fruity candies — crunchy and chewy.</p></div>
        </div>

        <div class="card" onclick="openLightbox(this)">
          <img data-large="https://picsum.photos/seed/cake1/1200/900" src="https://picsum.photos/seed/cake1/600/400" alt="Chocolate cake">
          <div class="info"><h3>Chocolate Cake</h3><p>Rich, moist chocolate cake with ganache.</p></div>
        </div>

        <div class="card" onclick="openLightbox(this)">
          <img data-large="https://picsum.photos/seed/choco2/1200/900" src="https://picsum.photos/seed/choco2/600/400" alt="Handmade chocolates">
          <div class="info"><h3>Handmade Chocolates</h3><p>Filled chocolates made in small batches.</p></div>
        </div>

        <div class="card" onclick="openLightbox(this)">
          <img data-large="https://picsum.photos/seed/caramel/1200/900" src="https://picsum.photos/seed/caramel/600/400" alt="Caramels">
          <div class="info"><h3>Fruity Caramels</h3><p>Soft caramel with natural fruit flavors.</p></div>
        </div>

        <div class="card" onclick="openLightbox(this)">
          <img data-large="https://picsum.photos/seed/cupcake/1200/900" src="https://picsum.photos/seed/cupcake/600/400" alt="Cupcakes">
          <div class="info"><h3>Cupcakes</h3><p>Cute cupcakes decorated for any party.</p></div>
        </div>

        <div class="card" onclick="openLightbox(this)">
          <img data-large="https://picsum.photos/seed/box/1200/900" src="https://picsum.photos/seed/box/600/400" alt="Gift boxes">
          <div class="info"><h3>Gift Boxes</h3><p>Beautifully packed sweet gift boxes.</p></div>
        </div>

      </div>
    </section>
  </main>

  <footer>
    <div>
      <strong>Visit Sweets Worl</strong>
      <div class="address">Tashkent city, Chilonzor district — near School No. 179</div>
    </div>

    <div>
      <div>Phone: <a href="tel:+998998294941" class="phone">+998 99 829 4941</a></div>
      <div style="font-size:13px;color:#666;margin-top:6px">Open daily: 09:00 — 20:00</div>
    </div>
  </footer>

  <!-- Lightbox -->
  <div id="lightbox" class="lightbox" onclick="closeLightbox(event)">
    <div class="close-btn" onclick="closeLightbox(event)">✕</div>
    <img id="lightbox-img" src="" alt="Large sweet">
  </div>

  <script>
    function openLightbox(card){
      const img = card.querySelector('img');
      const large = img.getAttribute('data-large') || img.src;
      const lb = document.getElementById('lightbox');
      const lbimg = document.getElementById('lightbox-img');
      lbimg.src = large;
      lb.style.display = 'flex';
      document.body.style.overflow = 'hidden';
    }
    function closeLightbox(e){
      // prevent parent click when clicking close button
      if(e.target && (e.target.classList.contains('close-btn') || e.target.id === 'lightbox' || e.target === document.getElementById('lightbox-img'))){
        // if clicked on image, do nothing (so user can click image to not close). We'll allow clicking background or close btn.
      }
      if(e.target.id === 'lightbox' || e.target.classList.contains('close-btn')){
        const lb = document.getElementById('lightbox');
        lb.style.display = 'none';
        document.body.style.overflow = '';
      }
    }
    // Accessibility: allow ESC to close
    document.addEventListener('keydown', function(e){
      if(e.key === 'Escape'){
        const lb = document.getElementById('lightbox');
        if(lb.style.display === 'flex'){ lb.style.display = 'none'; document.body.style.overflow = ''; }
      }
    });
  </script>
</body>
</html>
s

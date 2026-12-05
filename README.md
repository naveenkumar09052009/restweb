# Ex.06 Book Front Cover Page Design
## Date:03-12-2026
##Ref No:26019228

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
~~~

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f8f6f1">
  <meta name="description" content="Saffron & Stone serves seasonal, thoughtfully sourced food in a warm neighborhood setting. Explore our menu, private dining, and catering.">
  <title>Saffron & Stone — A neighborhood table</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --paper: #f8f6f1;
      --ink: #23281f;
      --muted: #73766c;
      --green: #304b38;
      --green-dark: #243b2c;
      --orange: #d77848;
      --line: #e6e2d9;
      --serif: "Playfair Display", Georgia, serif;
      --sans: "DM Sans", Arial, sans-serif;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body { margin: 0; background: var(--paper); color: var(--ink); font-family: var(--sans); }
    a { color: inherit; text-decoration: none; }
    button { font: inherit; }
    img { display: block; width: 100%; object-fit: cover; }
    .wrap { width: min(1120px, calc(100% - 48px)); margin: 0 auto; }
    .eyebrow { color: var(--orange); font-size: .73rem; font-weight: 700; letter-spacing: .16em; text-transform: uppercase; }
    .section-title { margin: 10px 0 14px; font: 600 clamp(2.2rem, 4vw, 3.4rem)/1.12 var(--serif); letter-spacing: -.035em; }
    .section-copy { max-width: 520px; margin: 0; color: var(--muted); line-height: 1.8; }
    .button { display: inline-flex; min-height: 48px; align-items: center; justify-content: center; gap: 10px; padding: 0 22px; border: 1px solid var(--green); border-radius: 4px; background: var(--green); color: white; font-size: .85rem; font-weight: 600; transition: background .2s, transform .2s; }
    .button:hover { transform: translateY(-2px); background: var(--green-dark); }
    .button-light { border-color: rgba(255,255,255,.7); background: transparent; }
    .button-light:hover { background: rgba(255,255,255,.12); }

    header { position: sticky; z-index: 5; top: 0; border-bottom: 1px solid rgba(35,40,31,.08); background: rgba(248,246,241,.94); backdrop-filter: blur(12px); }
    .nav { display: flex; height: 76px; align-items: center; justify-content: space-between; }
    .brand { display: flex; align-items: center; gap: 11px; font: 600 1.13rem var(--serif); letter-spacing: -.02em; }
    .brand-mark { display: grid; width: 35px; height: 35px; place-items: center; border-radius: 50%; background: var(--green); color: white; font: 600 1.1rem var(--serif); }
    .nav-links { display: flex; align-items: center; gap: 32px; color: #565a51; font-size: .84rem; }
    .nav-links a:not(.button):hover { color: var(--orange); }
    .nav-links .button { min-height: 42px; padding: 0 17px; color: white; }
    .menu-toggle { display: none; border: 0; background: none; color: var(--ink); font-size: 1.5rem; cursor: pointer; }

    .hero { display: grid; min-height: 590px; grid-template-columns: 1fr 1fr; align-items: center; gap: 42px; padding: 62px 0 76px; }
    .hero-copy { padding: 8px 0 12px; }
    .hero h1 { max-width: 550px; margin: 16px 0 19px; font: 600 clamp(3.3rem, 6vw, 5.45rem)/.99 var(--serif); letter-spacing: -.055em; }
    .hero h1 em { color: var(--orange); font-weight: 500; }
    .hero-copy > p { max-width: 450px; margin: 0; color: var(--muted); font-size: 1rem; line-height: 1.8; }
    .hero-actions { display: flex; flex-wrap: wrap; align-items: center; gap: 19px; margin-top: 30px; }
    .text-link { font-size: .85rem; font-weight: 600; }
    .text-link span { margin-left: 5px; color: var(--orange); }
    .hero-visual { position: relative; min-height: 450px; }
    .hero-image { position: absolute; inset: 0 25px 0 0; height: 100%; border-radius: 48% 48% 5px 5px; }
    .hero-stamp { position: absolute; right: 0; bottom: 28px; display: grid; width: 116px; height: 116px; place-content: center; border: 6px solid var(--paper); border-radius: 50%; background: var(--orange); color: white; text-align: center; transform: rotate(9deg); }
    .hero-stamp strong { font: 600 1.4rem var(--serif); }
    .hero-stamp span { margin-top: 3px; font-size: .58rem; letter-spacing: .13em; text-transform: uppercase; }
    .hero-note { position: absolute; top: 52px; right: 0; padding: 12px 15px; border-radius: 4px; background: var(--paper); box-shadow: 0 8px 30px #23281f18; font-size: .72rem; }
    .hero-note strong { display: block; margin-bottom: 3px; font-size: .8rem; }

    .ticker { overflow: hidden; background: var(--green); color: #f8f6f1; }
    .ticker-inner { display: flex; min-height: 67px; align-items: center; justify-content: space-between; gap: 22px; white-space: nowrap; }
    .ticker-item { display: flex; align-items: center; gap: 12px; font: 500 1rem var(--serif); }
    .ticker-item span { color: #e7a17b; font-size: 1.1rem; }

    section { scroll-margin-top: 85px; }
    .menu-section { padding: 102px 0 110px; }
    .section-heading { display: flex; align-items: end; justify-content: space-between; gap: 24px; margin-bottom: 34px; }
    .section-heading .section-copy { max-width: 370px; padding-bottom: 4px; }
    .filters { display: flex; flex-wrap: wrap; gap: 9px; margin-bottom: 25px; }
    .filter { min-height: 37px; padding: 0 16px; border: 1px solid var(--line); border-radius: 24px; background: transparent; color: var(--muted); font-size: .78rem; cursor: pointer; transition: .2s; }
    .filter:hover, .filter.active { border-color: var(--green); background: var(--green); color: white; }
    .menu-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; }
    .dish { overflow: hidden; border: 1px solid var(--line); border-radius: 5px; background: #fffefa; transition: transform .2s, box-shadow .2s; }
    .dish:hover { transform: translateY(-4px); box-shadow: 0 14px 35px #23281f0c; }
    .dish[hidden] { display: none; }
    .dish-image { height: 210px; }
    .dish-content { padding: 18px 19px 20px; }
    .dish-top { display: flex; align-items: baseline; justify-content: space-between; gap: 10px; }
    .dish h3 { margin: 0; font: 600 1.18rem var(--serif); }
    .price { color: var(--orange); font-size: .88rem; font-weight: 700; white-space: nowrap; }
    .dish p { min-height: 42px; margin: 9px 0 0; color: var(--muted); font-size: .78rem; line-height: 1.65; }
    .diet-tag { display: inline-block; margin-top: 14px; color: var(--green); font-size: .66rem; font-weight: 700; letter-spacing: .06em; text-transform: uppercase; }

    .story { padding: 82px 0; background: #eeece4; }
    .story-grid { display: grid; grid-template-columns: .95fr 1.05fr; align-items: center; gap: 75px; }
    .story-visual { position: relative; min-height: 400px; }
    .story-image { height: 400px; border-radius: 5px; }
    .story-caption { position: absolute; right: -24px; bottom: 22px; max-width: 185px; padding: 17px 19px; background: var(--orange); color: white; font: 500 1rem/1.45 var(--serif); }
    .story-copy .section-copy { margin-bottom: 24px; }
    .story-signoff { margin-top: 25px; color: var(--green); font: italic 1.22rem var(--serif); }

    .services { padding: 100px 0; }
    .services-heading { margin-bottom: 38px; text-align: center; }
    .services-heading .section-copy { margin: 0 auto; }
    .service-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
    .service-card { padding: 27px 25px 29px; border: 1px solid var(--line); border-radius: 5px; background: #fffefa; }
    .service-icon { display: grid; width: 45px; height: 45px; place-items: center; border-radius: 50%; background: #f2e7dc; color: var(--orange); font-size: 1.25rem; }
    .service-card h3 { margin: 18px 0 9px; font: 600 1.25rem var(--serif); }
    .service-card p { margin: 0; color: var(--muted); font-size: .82rem; line-height: 1.75; }
    .service-card a { display: inline-block; margin-top: 17px; color: var(--green); font-size: .77rem; font-weight: 700; }

    .visit { padding: 74px 0; background: var(--green); color: white; }
    .visit-grid { display: grid; grid-template-columns: 1fr auto; align-items: center; gap: 30px; }
    .visit .eyebrow { color: #e7a17b; }
    .visit h2 { margin: 10px 0 12px; font: 600 clamp(2rem, 4vw, 3rem)/1.15 var(--serif); }
    .visit p { margin: 0; color: #d6ddd4; font-size: .88rem; line-height: 1.7; }
    .visit-details { display: flex; flex-wrap: wrap; gap: 26px; margin-top: 23px; }
    .visit-details div { color: #d6ddd4; font-size: .78rem; line-height: 1.7; }
    .visit-details strong { display: block; color: white; font-size: .8rem; }

    footer { padding: 29px 0; background: #1d3024; color: #d6ddd4; }
    .footer-row { display: flex; align-items: center; justify-content: space-between; gap: 20px; }
    footer .brand { color: white; font-size: 1rem; }
    footer .brand-mark { width: 30px; height: 30px; background: #49624e; font-size: .95rem; }
    .footer-note, .footer-links { font-size: .72rem; }
    .footer-links { display: flex; gap: 18px; }
    .footer-links a:hover { color: white; }

    @media (max-width: 760px) {
      .wrap { width: min(100% - 36px, 560px); }
      .nav { height: 67px; }
      .menu-toggle { display: block; }
      .nav-links { position: absolute; top: 66px; right: 0; left: 0; display: none; align-items: stretch; gap: 0; padding: 8px 18px 18px; border-bottom: 1px solid var(--line); background: var(--paper); }
      .nav-links.open { display: flex; flex-direction: column; }
      .nav-links a:not(.button) { padding: 12px 0; }
      .nav-links .button { margin-top: 6px; }
      .hero { min-height: unset; grid-template-columns: 1fr; gap: 32px; padding: 56px 0 53px; }
      .hero h1 { max-width: 480px; font-size: clamp(3.2rem, 14vw, 4.65rem); }
      .hero-visual { min-height: 370px; }
      .hero-image { right: 22px; }
      .hero-note { top: 25px; }
      .hero-stamp { width: 98px; height: 98px; }
      .ticker-inner { min-height: 58px; justify-content: center; }
      .ticker-item:nth-child(even) { display: none; }
      .menu-section, .services { padding: 73px 0; }
      .section-heading { display: block; }
      .section-heading .section-copy { margin-top: 10px; }
      .menu-grid { grid-template-columns: repeat(2, 1fr); gap: 13px; }
      .dish-image { height: 155px; }
      .dish-content { padding: 14px; }
      .dish h3 { font-size: 1.04rem; }
      .dish p { min-height: 62px; font-size: .75rem; }
      .story { padding: 65px 0; }
      .story-grid { grid-template-columns: 1fr; gap: 39px; }
      .story-visual { min-height: 320px; margin-right: 20px; }
      .story-image { height: 320px; }
      .story-caption { right: -20px; }
      .service-grid { grid-template-columns: 1fr; gap: 12px; }
      .service-card { padding: 22px; }
      .visit-grid { grid-template-columns: 1fr; }
      .visit .button { justify-self: start; }
      .footer-row { align-items: flex-start; flex-direction: column; }
    }
    @media (max-width: 390px) {
      .wrap { width: calc(100% - 28px); }
      .menu-grid { grid-template-columns: 1fr; }
      .dish-image { height: 205px; }
      .dish p { min-height: auto; }
      .hero-actions { gap: 14px; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; transition-duration: .01ms !important; }
    }
  </style>
</head>
<body>
  <header>
    <nav class="nav wrap" aria-label="Main navigation">
      <a class="brand" href="#home" aria-label="Saffron and Stone home">
        <span class="brand-mark" aria-hidden="true">S</span>
        <span>Saffron &amp; Stone</span>
      </a>
      <button class="menu-toggle" type="button" aria-label="Open navigation" aria-expanded="false">☰</button>
      <div class="nav-links">
        <a href="#menu">Our menu</a>
        <a href="#story">Our story</a>
        <a href="#services">Services</a>
        <a href="#visit" class="button">Find a table <span aria-hidden="true">↗</span></a>
      </div>
    </nav>
  </header>

  <main>
    <section class="hero wrap" id="home">
      <div class="hero-copy">
        <span class="eyebrow">Good food, good company</span>
        <h1>A little more <em>season</em> on your table.</h1>
        <p>Thoughtful plates, ingredients from our neighbors, and a place that always feels like yours. Come hungry; leave happy.</p>
        <div class="hero-actions">
          <a class="button" href="#menu">Explore the menu <span aria-hidden="true">→</span></a>
          <a class="text-link" href="#story">Get to know us <span aria-hidden="true">↗</span></a>
        </div>
      </div>
      <div class="hero-visual">
        <img class="hero-image" src="https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&amp;fit=crop&amp;w=1100&amp;q=85" alt="Colorful seasonal salad with fresh vegetables and herbs">
        <div class="hero-note"><strong>Fresh from the farm</strong>Local ingredients, always</div>
        <div class="hero-stamp"><strong>Made</strong><span>with a little love</span></div>
      </div>
    </section>

    <div class="ticker" aria-label="Our values">
      <div class="ticker-inner wrap">
        <div class="ticker-item"><span>✳</span> Seasonal ingredients</div>
        <div class="ticker-item"><span>✳</span> Made from scratch</div>
        <div class="ticker-item"><span>✳</span> Locally loved</div>
        <div class="ticker-item"><span>✳</span> Always room for one more</div>
      </div>
    </div>

    <section class="menu-section wrap" id="menu">
      <div class="section-heading">
        <div>
          <span class="eyebrow">A taste of the season</span>
          <h2 class="section-title">Made to be shared.</h2>
        </div>
        <p class="section-copy">A few of our current favorites. Our menu changes with the seasons, so there’s always something new to fall for.</p>
      </div>
      <div class="filters" role="group" aria-label="Filter menu items">
        <button class="filter active" type="button" data-filter="all" aria-pressed="true">Everything</button>
        <button class="filter" type="button" data-filter="small" aria-pressed="false">To start</button>
        <button class="filter" type="button" data-filter="mains" aria-pressed="false">Mains</button>
        <button class="filter" type="button" data-filter="sweet" aria-pressed="false">Something sweet</button>
      </div>
      <div class="menu-grid">
        <article class="dish" data-category="small">
          <img class="dish-image" src="https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&amp;fit=crop&amp;w=700&amp;q=80" alt="Roasted carrots topped with herbs and seeds" loading="lazy">
          <div class="dish-content"><div class="dish-top"><h3>Honey-roasted carrots</h3><span class="price">$12</span></div><p>Whipped feta, toasted pistachio, garden herbs.</p><span class="diet-tag">Vegetarian</span></div>
        </article>
        <article class="dish" data-category="small">
          <img class="dish-image" src="https://images.unsplash.com/photo-1572695157366-5e585ab2b69f?auto=format&amp;fit=crop&amp;w=700&amp;q=80" alt="Freshly baked flatbread topped with colorful vegetables" loading="lazy">
          <div class="dish-content"><div class="dish-top"><h3>Market garden flatbread</h3><span class="price">$14</span></div><p>House dough, seasonal vegetables, green herb oil.</p><span class="diet-tag">Vegetarian</span></div>
        </article>
        <article class="dish" data-category="mains">
          <img class="dish-image" src="https://images.unsplash.com/photo-1476224203421-9ac39bcb3327?auto=format&amp;fit=crop&amp;w=700&amp;q=80" alt="Grilled salmon served with vegetables" loading="lazy">
          <div class="dish-content"><div class="dish-top"><h3>Seared catch of the day</h3><span class="price">$26</span></div><p>Golden potatoes, charred greens, lemon-caper butter.</p><span class="diet-tag">Gluten-free</span></div>
        </article>
        <article class="dish" data-category="mains">
          <img class="dish-image" src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?auto=format&amp;fit=crop&amp;w=700&amp;q=80" alt="Handmade pasta with fresh herbs" loading="lazy">
          <div class="dish-content"><div class="dish-top"><h3>Sunday kind of pasta</h3><span class="price">$22</span></div><p>Fresh ribbons, slow tomato, parmesan, basil.</p><span class="diet-tag">Vegetarian</span></div>
        </article>
        <article class="dish" data-category="mains">
          <img class="dish-image" src="https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&amp;fit=crop&amp;w=700&amp;q=80" alt="Slow-cooked roast served with vegetables" loading="lazy">
          <div class="dish-content"><div class="dish-top"><h3>Slow Sunday short rib</h3><span class="price">$29</span></div><p>Red wine jus, buttery mash, crisp shallots.</p><span class="diet-tag">House favorite</span></div>
        </article>
        <article class="dish" data-category="sweet">
          <img class="dish-image" src="https://images.unsplash.com/photo-1488477181946-6428a0291777?auto=format&amp;fit=crop&amp;w=700&amp;q=80" alt="A slice of seasonal fruit tart" loading="lazy">
          <div class="dish-content"><div class="dish-top"><h3>Whatever’s in season tart</h3><span class="price">$10</span></div><p>Flaky pastry, market fruit, softly whipped cream.</p><span class="diet-tag">Made in-house</span></div>
        </article>
      </div>
    </section>

    <section class="story" id="story">
      <div class="story-grid wrap">
        <div class="story-visual">
          <img class="story-image" src="https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&amp;fit=crop&amp;w=1000&amp;q=85" alt="A warm restaurant table set for a shared meal" loading="lazy">
          <div class="story-caption">Gather around. There’s always room at our table.</div>
        </div>
        <div class="story-copy">
          <span class="eyebrow">A neighborhood kind of place</span>
          <h2 class="section-title">Good things grow<br>when we gather.</h2>
          <p class="section-copy">Saffron &amp; Stone started with a simple idea: the best meals aren’t just about what’s on the plate. They’re the long lunches, familiar faces, and that last bite someone insists you try.</p>
          <p class="section-copy" style="margin-top:13px">We cook with the seasons, buy from the growers around us, and make everything we can right here. Pull up a chair — we’ve been saving you a spot.</p>
          <div class="story-signoff">See you around the table.</div>
        </div>
      </div>
    </section>

    <section class="services wrap" id="services">
      <div class="services-heading">
        <span class="eyebrow">More ways to gather</span>
        <h2 class="section-title">We’ll bring the good stuff.</h2>
        <p class="section-copy">A little celebration, a big one, or dinner without the dishes. We’ve got you.</p>
      </div>
      <div class="service-grid">
        <article class="service-card">
          <div class="service-icon" aria-hidden="true">◷</div>
          <h3>Private dining</h3>
          <p>Make the occasion yours in our cozy dining room. Menus are made around your people, with plenty of space to linger.</p>
          <a href="mailto:hello@saffronandstone.example?subject=Private%20dining">Plan a gathering ↗</a>
        </article>
        <article class="service-card">
          <div class="service-icon" aria-hidden="true">✿</div>
          <h3>Thoughtful catering</h3>
          <p>Our seasonal favorites, ready to share at your place. We’ll help put together a spread that feels just right.</p>
          <a href="mailto:hello@saffronandstone.example?subject=Catering">Ask about catering ↗</a>
        </article>
        <article class="service-card">
          <div class="service-icon" aria-hidden="true">⌂</div>
          <h3>Take it home</h3>
          <p>Bring a little Saffron &amp; Stone to your own table. Order our kitchen favorites for a lovely night in.</p>
          <a href="#menu">See what’s cooking ↗</a>
        </article>
      </div>
    </section>

    <section class="visit" id="visit">
      <div class="visit-grid wrap">
        <div>
          <span class="eyebrow">Come on in</span>
          <h2>Your seat’s waiting.</h2>
          <p>Drop by for a bite, stay for another. We’d love to see you.</p>
          <div class="visit-details">
            <div><strong>Find us</strong>24 Garden Lane<br>Your Neighborhood, ST 10001</div>
            <div><strong>Come by</strong>Tue–Sun, 11:30 am–10 pm<br>Happy hour, 3–5 pm</div>
            <div><strong>Say hello</strong><a href="tel:+15550142368">(555) 014-2368</a><br><a href="mailto:hello@saffronandstone.example">Send us a note</a></div>
          </div>
        </div>
        <a class="button button-light" href="tel:+15550142368">Call to reserve <span aria-hidden="true">↗</span></a>
      </div>
    </section>
  </main>

  <footer>
    <div class="footer-row wrap">
      <a class="brand" href="#home"><span class="brand-mark" aria-hidden="true">S</span><span>Saffron &amp; Stone</span></a>
      <span class="footer-note">Made with care, served with a smile.</span>
      <div class="footer-links"><a href="#menu">Menu</a><a href="#services">Services</a><a href="#visit">Visit</a></div>
    </div>
  </footer>

  <script>
    const filterButtons = document.querySelectorAll(".filter");
    const dishes = document.querySelectorAll(".dish");

    filterButtons.forEach((button) => {
      button.addEventListener("click", () => {
        const category = button.dataset.filter;
        filterButtons.forEach((item) => {
          const selected = item === button;
          item.classList.toggle("active", selected);
          item.setAttribute("aria-pressed", String(selected));
        });
        dishes.forEach((dish) => {
          dish.hidden = category !== "all" && dish.dataset.category !== category;
        });
      });
    });

    const menuToggle = document.querySelector(".menu-toggle");
    const navLinks = document.querySelector(".nav-links");
    menuToggle.addEventListener("click", () => {
      const isOpen = navLinks.classList.toggle("open");
      menuToggle.setAttribute("aria-expanded", String(isOpen));
      menuToggle.setAttribute("aria-label", isOpen ? "Close navigation" : "Open navigation");
      menuToggle.textContent = isOpen ? "×" : "☰";
    });
    navLinks.querySelectorAll("a").forEach((link) => {
      link.addEventListener("click", () => {
        navLinks.classList.remove("open");
        menuToggle.setAttribute("aria-expanded", "false");
        menuToggle.setAttribute("aria-label", "Open navigation");
        menuToggle.textContent = "☰";
      });
    });
  </script>
</body>
</html>

~~~

## OUTPUT:
<img width="1437" height="573" alt="Screenshot 2026-12-04 135027" src="https://github.com/user-attachments/assets/96506d68-098c-4c9b-b8b5-b692980f971c" />

<img width="1300" height="782" alt="Screenshot 2026-12-04 135038" src="https://github.com/user-attachments/assets/9691b85e-4be0-4fea-a03d-f6335e7be94e" />
<img width="1467" height="802" alt="Screenshot 2026-12-04 135051" src="https://github.com/user-attachments/assets/deabf2f5-79d7-40dc-b670-4bebf76fe237" />
<img width="1436" height="920" alt="Screenshot 2026-12-04 135102" src="https://github.com/user-attachments/assets/08e8aca4-2104-46e9-b0f9-6c5bf603d38c" />


## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.

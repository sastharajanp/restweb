# Ex.07 Restaurant Website
## Date: 2 / 12 / 2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Olive &amp; Ember Restaurant</title>
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      color: #20251d;
      background: #f7f3eb;
      line-height: 1.6;
    }

    header {
      padding: 18px 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #fffdf8;
    }

    .logo {
      font-family: Georgia, serif;
      font-size: 26px;
      font-weight: bold;
      color: #345540;
    }

    nav a {
      margin-left: 22px;
      color: #345540;
      text-decoration: none;
    }

    nav a:hover {
      color: #d66b43;
    }

    .hero {
      min-height: 480px;
      padding: 80px 8%;
      display: flex;
      align-items: center;
      color: white;
      background:
        linear-gradient(90deg, rgba(20, 35, 25, .82), rgba(20, 35, 25, .15)),
        url("https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=1400&q=85")
        center/cover;
    }

    .hero-content {
      max-width: 550px;
    }

    .hero h1 {
      font-family: Georgia, serif;
      font-size: clamp(42px, 7vw, 72px);
      line-height: 1.05;
      margin: 10px 0 20px;
    }

    .hero p {
      font-size: 18px;
    }

    .button {
      display: inline-block;
      margin-top: 14px;
      padding: 12px 20px;
      background: #d66b43;
      color: white;
      text-decoration: none;
      border-radius: 4px;
    }

    section {
      padding: 65px 8%;
    }

    h2 {
      font-family: Georgia, serif;
      font-size: 38px;
      color: #345540;
    }

    .menu {
      background: #fffdf8;
      text-align: center;
    }

    .menu-items {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
      margin-top: 30px;
    }

    .dish {
      padding: 14px;
      background: white;
      border: 1px solid #e7e2d8;
      text-align: left;
    }

    .dish img {
      width: 100%;
      height: 190px;
      object-fit: cover;
    }

    .dish h3 {
      font-family: Georgia, serif;
      color: #345540;
    }

    .price {
      color: #d66b43;
      font-weight: bold;
    }

    .about {
      display: flex;
      align-items: center;
      gap: 40px;
    }

    .about img {
      width: 48%;
      border-radius: 4px;
    }

    .contact {
      background: #345540;
      color: white;
      text-align: center;
    }

    .contact h2 {
      color: white;
    }

    footer {
      padding: 20px;
      text-align: center;
      background: #fffdf8;
      color: #72756b;
    }

    @media (max-width: 700px) {
      header {
        flex-direction: column;
        gap: 12px;
      }

      nav a {
        margin: 0 8px;
      }

      .menu-items {
        grid-template-columns: 1fr;
      }

      .about {
        flex-direction: column;
      }

      .about img {
        width: 100%;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">Olive &amp; Ember</div>
    <nav>
      <a href="#home">Home</a>
      <a href="#menu">Menu</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="hero-content">
        <p>GOOD FOOD, GOOD COMPANY</p>
        <h1>A table worth gathering around.</h1>
        <p>Seasonal dishes, fresh ingredients and a warm welcome for everyone.</p>
        <a class="button" href="#menu">Explore Our Menu</a>
      </div>
    </section>

    <section class="menu" id="menu">
      <h2>Our Favourite Dishes</h2>
      <p>Freshly prepared with care using seasonal ingredients.</p>

      <div class="menu-items">
        <article class="dish">
          <img src="https://images.unsplash.com/photo-1476224203421-9ac39bcb3327?auto=format&fit=crop&w=750&q=80" alt="Roasted vegetables">
          <h3>Garden Plate</h3>
          <p>Market vegetables, whipped feta, toasted seeds and herbs.</p>
          <p class="price">₹380</p>
        </article>

        <article class="dish">
          <img src="https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=750&q=80" alt="Fresh green salad">
          <h3>Green Goodness</h3>
          <p>Crisp greens, warm grains, avocado and citrus dressing.</p>
          <p class="price">₹320</p>
        </article>

        <article class="dish">
          <img src="https://images.unsplash.com/photo-1490645935967-10de6ba17061?auto=format&fit=crop&w=750&q=80" alt="Freshly prepared food">
          <h3>House Sourdough</h3>
          <p>Slow-fermented bread served with herb butter.</p>
          <p class="price">₹190</p>
        </article>
      </div>
    </section>

    <section class="about" id="about">
      <img src="https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=1000&q=85" alt="Restaurant dining area">
      <div>
        <h2>Our Story</h2>
        <p>Olive &amp; Ember began with a simple idea: food tastes better when it brings people together. We cook with the seasons, work with local growers and make room at the table for everyone.</p>
        <p>Visit us for a relaxed meal, friendly service and dishes made with care.</p>
      </div>
    </section>

    <section class="contact" id="contact">
      <h2>Visit Us</h2>
      <p>24 Green Market Road, Central District</p>
      <p>Open every day: 11:00 AM – 10:00 PM</p>
      <p>Phone: +91 12345 67890</p>
      <p>Email: hello@oliveandember.example</p>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Olive &amp; Ember Restaurant. All rights reserved.</p>
  </footer>

</body>
</html>
```
## OUTPUT:

<img width="1862" height="887" alt="Screenshot 2026-12-03 131249" src="https://github.com/user-attachments/assets/29f2b21f-b01e-4e87-bb75-30f074e7daad" />
<img width="1847" height="885" alt="Screenshot 2026-12-03 131238" src="https://github.com/user-attachments/assets/5427225c-3058-4ecb-b5d0-9b875532ed8d" />
<img width="1887" height="916" alt="Screenshot 2026-12-03 131227" src="https://github.com/user-attachments/assets/89754b63-3b57-4872-8ce7-65564b4a7316" />

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.

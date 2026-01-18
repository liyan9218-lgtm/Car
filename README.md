<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Aurora Motors</title>

  <!-- CSS INSIDE HTML -->
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, Helvetica, sans-serif;
    }

    /* NAVBAR */
    .navbar {
      background: #111;
      color: white;
      padding: 15px 40px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .navbar a {
      color: white;
      margin-left: 20px;
      text-decoration: none;
    }

    .navbar a:hover {
      color: #f39c12;
    }

    /* HERO */
    .hero {
      height: 90vh;
      background: linear-gradient(to right, #000, #333);
      color: white;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
    }

    .hero h2 {
      font-size: 48px;
      margin-bottom: 10px;
    }

    .hero button {
      margin-top: 20px;
      padding: 12px 25px;
      border: none;
      background: #f39c12;
      color: black;
      font-size: 16px;
      cursor: pointer;
    }

    .hero button:hover {
      background: #d68910;
    }

    /* MODELS */
    .models {
      padding: 60px 40px;
      text-align: center;
    }

    .car-grid {
      display: flex;
      justify-content: center;
      gap: 20px;
      margin-top: 30px;
      flex-wrap: wrap;
    }

    .car-card {
      background: #f4f4f4;
      padding: 30px;
      width: 250px;
      border-radius: 10px;
      box-shadow: 0 5px 10px rgba(0,0,0,0.1);
    }

    /* ABOUT */
    .about {
      background: #111;
      color: white;
      padding: 60px 40px;
      text-align: center;
    }

    /* CONTACT */
    .contact {
      padding: 60px 40px;
      text-align: center;
    }

    /* FOOTER */
    footer {
      background: #000;
      color: white;
      text-align: center;
      padding: 15px;
    }
  </style>
</head>

<body>

  <header class="navbar">
    <h1>Aurora Motors</h1>
    <nav>
      <a href="#models">Models</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <h2>Drive the Future</h2>
    <p>Luxury • Performance • Innovation</p>
    <button>Explore Models</button>
  </section>

  <section id="models" class="models">
    <h2>Our Models</h2>
    <div class="car-grid">
      <div class="car-card">
        <h3>Aurora X</h3>
        <p>Electric • 500km range</p>
      </div>
      <div class="car-card">
        <h3>Aurora GT</h3>
        <p>Sport • 0–100 in 3.8s</p>
      </div>
      <div class="car-card">
        <h3>Aurora SUV</h3>
        <p>Luxury • AWD</p>
      </div>
    </div>
  </section>

  <section id="about" class="about">
    <h2>About Us</h2>
    <p>
      Aurora Motors builds next-generation vehicles focused on innovation,
      sustainability, and premium performance.
    </p>
  </section>

  <section id="contact" class="contact">
    <h2>Contact</h2>
    <p>Email: info@auroramotors.com</p>
    <p>Phone: +91 90000 00000</p>
  </section>

  <footer>
    <p>© 2026 Aurora Motors</p>
  </footer>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Elitebridge Consultancy Pte Ltd</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f8f9fa;
      color: #333;
    }

    header {
      background-color: #003366;
      color: white;
      padding: 20px 0;
      text-align: center;
    }

    nav {
      margin-top: 10px;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin: 0 15px;
      font-weight: bold;
    }

    .hero {
      background-color: #e1ecf4;
      text-align: center;
      padding: 60px 20px;
    }

    .hero h1 {
      font-size: 2.8em;
      margin-bottom: 10px;
    }

    section {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
    }

    .about, .services, .contact {
      background-color: white;
      margin-top: 20px;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      padding: 30px;
    }

    h2 {
      color: #003366;
    }

    ul {
      list-style: none;
      padding: 0;
    }

    ul li::before {
      content: "✔️ ";
      color: #007BFF;
    }

    form {
      display: flex;
      flex-direction: column;
    }

    input, textarea {
      padding: 10px;
      margin: 10px 0;
      font-size: 1em;
      border: 1px solid #ccc;
      border-radius: 4px;
    }

    button {
      padding: 10px;
      background-color: #003366;
      color: white;
      border: none;
      font-size: 1em;
      border-radius: 4px;
      cursor: pointer;
    }

    button:hover {
      background-color: #002244;
    }

    footer {
      background-color: #003366;
      color: white;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Elitebridge Consultancy Pte Ltd</h1>
    <nav>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <h1>Your Trusted Manpower Partner</h1>
    <p>Connecting top talent with leading employers across industries.</p>
  </section>

  <section id="about" class="about">
    <h2>About Us</h2>
    <p>
      At Elitebridge Consultancy Pte Ltd, we specialize in delivering customized manpower solutions tailored to meet the needs of businesses in Singapore and beyond. With a dedicated team of recruitment experts, we connect top-tier talent with companies looking to grow and succeed.
    </p>
  </section>

  <section id="services" class="services">
    <h2>Our Services</h2>
    <ul>
      <li>Permanent and Contract Staffing</li>
      <li>Foreign Worker Recruitment</li>
      <li>Executive Search & Headhunting</li>
      <li>HR Consultancy & Compliance</li>
      <li>Industry-Specific Talent Matching</li>
    </ul>
  </section>

  <section id="contact" class="contact">
    <h2>Contact Us</h2>
    <form>
      <input type="text" placeholder="Your Name" required>
      <input type="email" placeholder="Your Email" required>
      <textarea rows="4" placeholder="Your Message" required></textarea>
      <button type="submit">Send Message</button>
    </form>
  </section>

  <footer>
    &copy; 2025 Elitebridge Consultancy Pte Ltd. All rights reserved.
  </footer>

</body>
</html>

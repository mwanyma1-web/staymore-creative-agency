x<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Staymore Creative Agency Limited</title>

  <style>
    * {
      margin: 0;
      padding: 0; 
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      background: #0b0b0b;
      color: #ffffff;
      line-height: 1.6;
    }

    header {
      height: 100vh;
      background: linear-gradient(rgba(0,0,0,.7), rgba(0,0,0,.7)),
      url('https://images.unsplash.com/photo-1492724441997-5dc865305da7') center/cover no-repeat;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 20px;
    }

    header h1 {
      font-size: 3rem;
      letter-spacing: 2px;
      margin-bottom: 15px;
    }

    header p {
      max-width: 600px;
      font-size: 1.1rem;
      margin-bottom: 25px;
      color: #ccc;
    }

    .btn {
      padding: 12px 30px;
      background: #ff0066;
      color: #fff;
      text-decoration: none;
      border-radius: 30px;
      font-weight: bold;
      transition: 0.3s;
    }

    .btn:hover {
      background: #e6005c;
    }

    section {
      padding: 80px 10%;
    }

    .section-title {
      text-align: center;
      margin-bottom: 50px;
    }

    .section-title h2 {
      font-size: 2.2rem;
      margin-bottom: 10px;
    }

    .section-title p {
      color: #aaa;
    }

    .about {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 40px;
      align-items: center;
    }

    .about img {
      width: 100%;
      border-radius: 15px;
    }

    .services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 30px;
    }

    .service-card {
      background: #141414;
      padding: 30px;
      border-radius: 15px;
      transition: 0.3s;
    }

    .service-card:hover {
      transform: translateY(-10px);
      background: #1c1c1c;
    }

    .service-card h3 {
      margin-bottom: 10px;
      color: #ff0066;
    }

    .portfolio {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .portfolio img {
      width: 100%;
      border-radius: 15px;
      transition: 0.3s;
    }

    .portfolio img:hover {
      transform: scale(1.05);
    }

    .contact {
      text-align: center;
    }

    .contact p {
      margin-bottom: 20px;
      color: #ccc;
    }

    footer {
      background: #000;
      text-align: center;
      padding: 20px;
      font-size: 0.9rem;
      color: #777;
    }

    @media(max-width: 768px) {
      header h1 {
        font-size: 2.2rem;
      }
    }
  </style>
</head>

<body>

  <!-- HERO -->
  <header>
    <h1>Staymore Creative Agency Limited</h1>
    <p>
      We create powerful brands, viral marketing campaigns, and unforgettable digital experiences.
    </p>
    <a href="#contact" class="btn">Work With Us</a>
  </header>

  <!-- ABOUT -->
  <section>
    <div class="section-title">
      <h2>About Us</h2>
      <p>Creative. Strategic. Impactful.</p>
    </div>

    <div class="about">
      <div>
        <p>
          Staymore Creative Agency Limited is a full-service marketing and creative agency
          specializing in brand development, digital marketing, content creation,
          entertainment marketing, and strategic campaigns.
        </p>
        <p style="margin-top:15px;">
          We help brands grow visibility, influence culture, and connect with the right audience.
        </p>
      </div>
      <img src="https://images.unsplash.com/photo-1521737604893-d14cc237f11d" alt="Creative Team">
    </div>
  </section>

  <!-- SERVICES -->
  <section>
    <div class="section-title">
      <h2>Our Services</h2>
      <p>What we do best</p>
    </div>

    <div class="services">
      <div class="service-card">
        <h3>Brand Strategy</h3>
        <p>Brand identity, positioning, and storytelling that stands out.</p>
      </div>
      <div class="service-card">
        <h3>Digital Marketing</h3>
        <p>Social media management, ads, influencer marketing & growth.</p>
      </div>
      <div class="service-card">
        <h3>Content Creation</h3>
        <p>Photography, videography, reels, and creative visuals.</p>
      </div>
      <div class="service-card">
        <h3>Entertainment Marketing</h3>
        <p>Artist branding, event promotion, and media campaigns.</p>
      </div>
    </div>
  </section>

  <!-- PORTFOLIO -->
  <section>
    <div class="section-title">
      <h2>Our Work</h2>
      <p>Selected creative projects</p>
    </div>

    <div class="portfolio">
      <img src="https://images.unsplash.com/photo-1515378791036-0648a3ef77b2" alt="">
      <img src="https://images.unsplash.com/photo-1521334884684-d80222895322" alt="">
      <img src="https://images.unsplash.com/photo-1492724441997-5dc865305da7" alt="">
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <div class="section-title">
      <h2>Contact Us</h2>
      <p>Let’s build something amazing</p>
    </div>

    <div class="contact">
      <p>Email: staymorecreativeagencylimited@gmail.com</p>
      <p>Phone: +254 719444078,0729450051</p>
      <a href="mailto:staymorecreativeagecylimited@gmail.com" class="btn">Send Email</a>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    © 2025 Staymore Creative Agency Limited. All Rights Reserved.
  </footer>

</body>
</html>

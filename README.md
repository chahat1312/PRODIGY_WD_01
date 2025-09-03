# PRODIGY_WD_01
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Responsive Landing Page</title>
  <style>
    /* Reset */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
    }

    /* Navigation Bar */
    nav {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      background: transparent;
      padding: 15px 30px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      z-index: 1000;
      transition: background 0.3s, box-shadow 0.3s;
    }

    nav.scrolled {
      background: #333;
      box-shadow: 0 4px 6px rgba(0,0,0,0.2);
    }

    nav .logo {
      color: #fff;
      font-size: 24px;
      font-weight: bold;
    }

    nav ul {
      display: flex;
      list-style: none;
    }

    nav ul li {
      margin-left: 20px;
    }

    nav ul li a {
      color: #fff;
      text-decoration: none;
      font-size: 18px;
      padding: 6px 10px;
      transition: color 0.3s, background 0.3s, border-radius 0.3s;
    }

    nav ul li a:hover {
      background: #fff;
      color: #333;
      border-radius: 5px;
    }

    /* Hero Section */
    .hero {
      height: 100vh;
      background: linear-gradient(to right, #6a11cb, #2575fc);
      display: flex;
      justify-content: center;
      align-items: center;
      color: white;
      text-align: center;
      padding: 20px;
    }

    .hero h1 {
      font-size: 48px;
      margin-bottom: 20px;
    }

    .hero p {
      font-size: 20px;
      max-width: 600px;
    }

    /* Content Sections */
    section {
      padding: 100px 20px;
      text-align: center;
    }

    section:nth-child(even) {
      background: #f4f4f4;
    }

    /* Responsive Menu */
    @media (max-width: 768px) {
      nav ul {
        flex-direction: column;
        background: #333;
        position: absolute;
        top: 60px;
        right: 0;
        width: 200px;
        display: none;
      }

      nav ul.active {
        display: flex;
      }

      nav ul li {
        margin: 10px 0;
      }

      .menu-toggle {
        display: block;
        cursor: pointer;
        font-size: 24px;
        color: #fff;
      }
    }

    .menu-toggle {
      display: none;
    }
  </style>
</head>
<body>
  <!-- Navigation -->
  <nav id="navbar">
    <div class="logo">MyBrand</div>
    <span class="menu-toggle" id="menu-toggle">&#9776;</span>
    <ul id="menu">
      <li><a href="#hero">Home</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#services">Services</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <!-- Hero Section -->
  <section class="hero" id="hero">
    <div>
      <h1>Welcome to My Landing Page</h1>
      <p>Scroll down to see the navigation bar change its style. Hover over menu items to see interaction.</p>
    </div>
  </section>

  <!-- About Section -->
  <section id="about">
    <h2>About Us</h2>
    <p>We provide amazing solutions to make your business grow and succeed online.</p>
  </section>

  <!-- Services Section -->
  <section id="services">
    <h2>Our Services</h2>
    <p>We specialize in web development, app design, and digital marketing tailored to your needs.</p>
  </section>

  <!-- Contact Section -->
  <section id="contact">
    <h2>Contact Us</h2>
    <p>Get in touch with us for collaborations, partnerships, or project inquiries.</p>
  </section>

  <script>
    // Change navbar style on scroll
    window.addEventListener("scroll", function() {
      const navbar = document.getElementById("navbar");
      if (window.scrollY > 50) {
        navbar.classList.add("scrolled");
      } else {
        navbar.classList.remove("scrolled");
      }
    });

    // Toggle menu on mobile
    const menuToggle = document.getElementById("menu-toggle");
    const menu = document.getElementById("menu");

    menuToggle.addEventListener("click", () => {
      menu.classList.toggle("active");
    });
  </script>
</body>
</html>

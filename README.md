<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Shruti Stone Crusher - Kapsi, Palam</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; padding: 0; }
    header { background: #333; color: white; text-align: center; padding: 20px; }
    nav { background: #555; padding: 10px; text-align: center; }
    nav a { color: white; text-decoration: none; margin: 0 15px; }
    section { padding: 20px; }
    .contact { background: #f4f4f4; padding: 30px; border-radius: 10px; max-width: 500px; margin: auto; }
    input, textarea { width: 100%; padding: 10px; margin: 10px 0; border-radius: 5px; border: 1px solid #ccc; }
    button { background: #333; color: white; border: none; padding: 12px; border-radius: 5px; cursor: pointer; width: 100%; }
    button:hover { background: #555; }
    #form-status { margin-top: 15px; font-weight: bold; }
    iframe { width: 100%; border: none; border-radius: 10px; }
  </style>
</head>
<body>
  <header>
    <h1>Shruti Stone Crusher</h1>
    <p>Kapsi, Palam - Maharashtra</p>
  </header>

  <nav>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
    <a href="#location">Location</a>
  </nav>

  <section id="about">
    <h2>About Us</h2>
    <p>Shruti Stone Crusher is a leading provider of high-quality stone aggregates and crushed stone in Kapsi, Palam. 
    We serve local construction and infrastructure projects with reliable and affordable material supply.</p>
  </section>

  <section id="services">
    <h2>Our Services</h2>
    <ul>
      <li>Stone Crushing</li>
      <li>Aggregate Supply</li>
      <li>Construction Material Delivery</li>
    </ul>
  </section>

  <section id="contact" class="contact">
    <h2>Contact Us</h2>
    <form id="contact-form">
      <input type="text" name="from_name" placeholder="Your Name" required>
      <input type="email" name="reply_to" placeholder="Your Email" required>
      <input type="text" name="phone" placeholder="Your Contact Number" required>
      <textarea name="message" rows="5" placeholder="Your Message" required></textarea>
      <button type="submit">Send Message</button>
    </form>
    <p id="form-status"></p>
  </section>

  <section id="location">
    <h2>Find Us on Map</h2>
    <iframe 
      src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3726.196768815133!2d76.857!3d18.459!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3bd017b2b31e0bfb%3A0x0000000000000000!2sKapsi%2C%20Palam%2C%20Maharashtra!5e0!3m2!1sen!2sin!4v1694354999999" 
      width="600" 
      height="450" 
      allowfullscreen="" 
      loading="lazy" 
      referrerpolicy="no-referrer-when-downgrade">
    </iframe>
  </section>

  <!-- EmailJS Script -->
  <script src="https://cdn.jsdelivr.net/npm/emailjs-com@3/dist/email.min.js"></script>
  <script>
    (function(){
      emailjs.init("YOUR_USER_ID"); // Replace with your EmailJS User ID
    })();

    document.getElementById("contact-form").addEventListener("submit", function(event) {
      event.preventDefault();
      emailjs.sendForm("YOUR_SERVICE_ID", "YOUR_TEMPLATE_ID", this)
        .then(function() {
          document.getElementById("form-status").innerText = "✅ Message sent successfully!";
        }, function(error) {
          document.getElementById("form-status").innerText = "❌ Failed to send message. Try again.";
        });
    });
  </script>
</body>
</html>    h2 { color: #2c3e50; margin-bottom: 15px; }
    footer { background: #2c3e50; color: #fff; text-align: center; padding: 15px 10px; margin-top: 20px; }
    iframe { border-radius: 8px; border: none; }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>Shruti Stone Crusher</h1>
    <p>Kapsi Palam, Parbhani, Maharashtra</p>
    <nav>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- About Section -->
  <section id="about">
    <h2>About Us</h2>
    <p>
      <strong>Shruti Stone Crusher</strong> is a proprietorship firm established on 
      <strong>1st January 2022</strong>, registered under MSME as 
      <strong>UDYAM-MH-25-0020051</strong>. 
      Our crushing unit is located in <strong>Kapsi, Palam, Parbhani (Maharashtra, 431720)</strong>.
    </p>
    <p>
      We are classified as a <strong>Micro Enterprise</strong> for 2022–25, 
      specializing in quarrying, crushing, and processing of stone, gravel, and basalt materials. 
      Our aggregates are widely used in road construction, building projects, and infrastructure works.
    </p>
  </section>

  <!-- Services Section -->
  <section id="services" class="services">
    <h2>Our Services</h2>
    <ul>
      <li>Supply of crushed stone aggregates</li>
      <li>Road construction materials</li>
      <li>Building and infrastructure stone</li>
      <li>Custom stone crushing services</li>
      <li>Transport and delivery to project sites</li>
    </ul>
  </section>

  <!-- Contact Section -->
  <section id="contact" class="contact">
    <h2>Contact Us</h2>
    <p><strong>Business Name:</strong> Shruti Stone Crusher</p>
    <p><strong>Location:</strong> Kapsi Palam, Parbhani, Maharashtra - 431720</p>
    <p><strong>Phone:</strong> +91-9876543210</p> <!-- Replace with your real number -->

    <!-- Embedded Google Form -->
    <h3>Send us a message</h3>
    <iframe src="https://docs.google.com/forms/d/e/YOUR_FORM_ID/viewform?embedded=true" 
            width="100%" height="600" frameborder="0" marginheight="0" marginwidth="0">
      Loading…
    </iframe>

    <!-- Google Maps Embed -->
    <div class="map" style="margin-top:20px;">
      <h3>Find us on Map</h3>
      <iframe 
        src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3782.08618020518!2d76.772!3d19.268!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3bda82c5c0b7b5b5%3A0x1234567890abcdef!2sKapsi%2C%20Palam%2C%20Maharashtra!5e0!3m2!1sen!2sin!4v0000000000000"
        width="100%" height="250" style="border:0;" allowfullscreen="" loading="lazy">
      </iframe>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2025 Shruti Stone Crusher, Kapsi Palam. All rights reserved.</p>
  </footer>

</body>
</html>

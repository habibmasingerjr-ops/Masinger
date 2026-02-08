<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Habib M. Masinger Jr.</title>

  <!-- Tailwind CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">

  <style>
    /* ================================
       BODY AND GENERAL STYLING
    ================================= */
    body {
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #000000, #111111, #222222); /* black aesthetic */
      color: white;
    }

    /* ================================
       NAME ANIMATION IMAGE MASK
    ================================= */
    .name-mask {
      font-family: 'Poppins', sans-serif;
      font-size: 5rem;
      font-weight: 800;
      background: url('https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=1000&q=80') repeat;
      background-size: cover;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: moveBg 15s linear infinite; /* sliding image inside letters */
    }

    @keyframes moveBg {
      0% { background-position: 0 0; }
      50% { background-position: 100% 0; }
      100% { background-position: 0 0; }
    }

    /* ================================
       FADE-IN ANIMATION FOR SECTIONS
    ================================= */
    .fade-in {
      opacity: 0;
      transform: translateY(20px);
      transition: all 1s ease-out;
    }
    .fade-in.show {
      opacity: 1;
      transform: translateY(0);
    }

    /* ================================
       FONT FOR BIO TEXT
    ================================= */
    .bio-text {
      font-family: 'Poppins', sans-serif;
      font-weight: 600;
      font-size: 1.5rem;
      color: #f0f0f0;
    }

    /* ================================
       LOCATION TEXT
    ================================= */
    .location-text {
      margin-top: 0.5rem;
      font-size: 1rem;
      text-align: center;
      color: #f0f0f0;
    }
  </style>
</head>
<body class="flex flex-col items-center justify-start min-h-screen py-10 px-4">

  <!-- ================================
       MAIN SECTION
  ================================= -->
  <section class="text-center my-10 fade-in" id="main">
    <!-- Name -->
    <h1 class="name-mask mb-6">Habib M. Masinger Jr.</h1>

    <!-- Profile Picture -->
    <img src="https://i.postimg.cc/13Mk9KJg/profile_jpg_(2).jpg" 
         alt="Profile Image" 
         class="w-64 h-64 rounded-full shadow-lg mx-auto mb-6">

    <!-- Bio Text -->
    <p class="bio-text max-w-xl mx-auto">
      I like gaming, watching movies, and have a peaceful mind.
    </p>
  </section>

  <!-- ================================
       LOCATION SECTION
  ================================= -->
  <section class="my-10 w-full max-w-2xl fade-in" id="location">
    <h2 class="text-2xl font-semibold mb-4 text-center">My Location</h2>
    <div class="w-full h-64 rounded-lg overflow-hidden shadow-lg border border-gray-700">
      <!-- GOOGLE MAPS -->
      <iframe
        src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d1143.8331474476715!2d121.19170981562237!3d14.5774331832044!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3397c0a049a421d9%3A0xef36239cf89e8921!2sAngelica%20Dr%2C%20Antipolo%2C%201870%20Rizal!5e1!3m2!1sen!2sph!4v1770561912612!5m2!1sen!2sph"
        class="w-full h-full border-0"
        allowfullscreen=""
        loading="lazy"
        referrerpolicy="no-referrer-when-downgrade">
      </iframe>
    </div>
    <!-- Location Text -->
    <p class="location-text">
       I currently live here at Robinson Homes East, Brgy. San Jose, Antipolo City ✨📍
    </p>
  </section>

  <!-- ================================
       JS FOR SCROLL FADE-IN
  ================================= -->
  <script>
    const faders = document.querySelectorAll('.fade-in');
    window.addEventListener('scroll', () => {
      faders.forEach(el => {
        const top = el.getBoundingClientRect().top;
        const windowHeight = window.innerHeight;
        if (top < windowHeight - 100) {
          el.classList.add('show');
        }
      });
    });

    // Trigger fade-in on load
    window.addEventListener('load', () => {
      faders.forEach(el => el.classList.add('show'));
    });
  </script>

</body>
</html>

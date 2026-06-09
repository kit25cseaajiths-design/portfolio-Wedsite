<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Portfolio</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter&family=JetBrains+Mono&family=Syne:wght@700&display=swap" rel="stylesheet">
  <style>
    /* Global */
    body {
      margin: 0;
      font-family: 'Inter', sans-serif;
      background-color: #0D1B2A;
      color: #F0EDE8;
    }

    nav {
      display: flex;
      gap: 2rem;
      padding: 1rem;
    }

    nav a {
      color: #F0EDE8;
      text-decoration: none;
      font-family: 'Syne', sans-serif;
    }

    nav a:focus,
    nav a:hover {
      color: #00C9A7;
    }

    section {
      padding: 3rem;
    }

    /* Hero typing */
    .hero {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 90vh;
    }

    .typing {
      font-family: 'Syne', sans-serif;
      font-size: 3rem;
      border-right: 2px solid #00C9A7;
      white-space: nowrap;
      overflow: hidden;
    }

    /* Skills tape */
    .skills-tape {
      display: flex;
      overflow-x: auto;
      gap: 2rem;
      padding: 2rem;
      scroll-behavior: smooth;
    }

    .skills-tape img {
      height: 60px;
      filter: brightness(0) invert(0.9);
      transition: filter 0.3s;
    }

    .skills-tape img:hover {
      filter: brightness(0) invert(0.9) drop-shadow(0 0 5px #00C9A7);
    }

    /* Contact form */
    form input, form textarea {
      display: block;
      width: 100%;
      margin-bottom: 1rem;
      padding: 0.5rem;
      border: 1px solid #F0EDE8;
      background: transparent;
      color: #F0EDE8;
      font-family: 'Inter', sans-serif;
    }

    form input:focus, form textarea:focus {
      outline: none;
      border-color: #00C9A7;
    }

    form button {
      background: transparent;
      border: 1px solid #00C9A7;
      color: #00C9A7;
      padding: 0.5rem 1rem;
      cursor: pointer;
      font-family: 'Syne', sans-serif;
    }

    form button:hover {
      background: #00C9A7;
      color: #0D1B2A;
    }
  </style>
</head>
<body>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
    <a href="#skills">Skills</a>
    <a href="#contact">Contact</a>
  </nav>

  <!-- Hero -->
  <section id="home" class="hero">
    <h1 class="typing"></h1>
  </section>

  <!-- About -->
  <section id="about">
    <h2>About</h2>
    <p>Hello! I’m a developer passionate about building clean, functional, and visually engaging web experiences.</p>
  </section>

  <!-- Projects -->
  <section id="projects">
    <h2>Projects</h2>
    <div>
      <p><strong>Project One</strong> — Description and tech stack.</p>
      <p><strong>Project Two</strong> — Description and tech stack.</p>
    </div>
  </section>

  <!-- Skills -->
  <section id="skills">
    <h2>Skills</h2>
    <div class="skills-tape">
      <img src="logo-html.svg" alt="HTML">
      <img src="logo-css.svg" alt="CSS">
      <img src="logo-js.svg" alt="JavaScript">
      <img src="logo-react.svg" alt="React">
      <!-- Add more logos -->
    </div>
  </section>

  <!-- Contact -->
  <section id="contact">
    <h2>Contact</h2>
    <form>
      <input type="text" placeholder="Your Name">
      <input type="email" placeholder="Your Email">
      <textarea placeholder="Your Message"></textarea>
      <button type="submit">Send</button>
    </form>
  </section>

  <script>
    // Typing effect
    const roles = ["Frontend Developer", "Creative Technologist", "Problem Solver"];
    let i = 0, j = 0, current = "", isDeleting = false;
    const typingElement = document.querySelector(".typing");

    function type() {
      current = roles[i];
      if (!isDeleting) {
        typingElement.textContent = current.substring(0, j+1);
        j++;
        if (j === current.length) {
          isDeleting = true;
          setTimeout(type, 1500);
          return;
        }
      } else {
        typingElement.textContent = current.substring(0, j-1);
        j--;
        if (j === 0) {
          isDeleting = false;
          i = (i+1) % roles.length;
        }
      }
      setTimeout(type, isDeleting ? 50 : 100);
    }
    type();
  </script>
</body>
</html>

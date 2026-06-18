# website-project
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>My First Website</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <!-- HEADER -->
  <header>
    <nav>
      <div class="logo">MyWebsite</div>
      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- HERO SECTION -->
  <section id="home" class="hero">
    <div class="hero-content">
      <p class="greeting">Hello, World! 👋</p>
      <h1>I'm Learning <span class="highlight">Web Hosting</span></h1>
      <p class="sub">This is my first website — built with HTML, CSS & JavaScript.</p>
      <a href="#about" class="btn">Learn More</a>
    </div>
  </section>

  <!-- ABOUT SECTION -->
  <section id="about" class="section">
    <h2>About This Site</h2>
    <p>
      This website was created to practice <strong>free web hosting</strong>.
      It uses three separate files: <code>index.html</code>, <code>style.css</code>, and <code>script.js</code>.
      Together, they form a complete static website that you can host on platforms like
      <strong>Netlify</strong>, <strong>GitHub Pages</strong>, or <strong>Vercel</strong> — all for free!
    </p>
  </section>

  <!-- SKILLS / CARDS SECTION -->
  <section id="skills" class="section dark">
    <h2>What I'm Practicing</h2>
    <div class="cards">
      <div class="card">
        <div class="card-icon">🌐</div>
        <h3>HTML</h3>
        <p>Structure and content of every webpage on the internet.</p>
      </div>
      <div class="card">
        <div class="card-icon">🎨</div>
        <h3>CSS</h3>
        <p>Colors, layouts, fonts — everything that makes a page look good.</p>
      </div>
      <div class="card">
        <div class="card-icon">⚡</div>
        <h3>JavaScript</h3>
        <p>Interactivity, animations, and dynamic behavior on the page.</p>
      </div>
    </div>
  </section>

  <!-- CONTACT SECTION -->
  <section id="contact" class="section">
    <h2>Say Hello</h2>
    <p>Click the button below to send a greeting!</p>
    <button class="btn" id="greetBtn">Say Hello 👋</button>
    <p id="greetMsg" class="greet-msg"></p>
  </section>

  <!-- FOOTER -->
  <footer>
    <p>Built with ❤️ for hosting practice • <span id="year"></span></p>
  </footer>

  <script src="script.js"></script>
</body>
</html>

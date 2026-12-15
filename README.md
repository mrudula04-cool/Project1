this is my first project
index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Mrudula Langot | Portfolio</title>
<style>
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;font-family:system-ui,sans-serif;color:#222;line-height:1.6}
header{background:#1d3557;color:#fff;text-align:center;padding:1.5rem 1rem}
nav{display:flex;flex-wrap:wrap;justify-content:center;gap:1rem}
nav a{color:#fff}
main{max-width:1000px;margin:auto;padding:1rem}
section{padding:1rem 0}
.skills{display:flex;flex-wrap:wrap;gap:.5rem;list-style:none;padding:0}
.skills li{background:#e8eef7;padding:.3rem .8rem;border-radius:20px}
.cards{display:grid;gap:1rem}
.card{border:1px solid #bbb;border-radius:8px;padding:1rem}
footer{background:#eee;text-align:center;padding:1rem}
@media(min-width:768px){.cards{grid-template-columns:repeat(3,1fr)}}
</style>
</head>
<body>
<header>
  <h1>Mrudula Langot</h1>
  <p>BBA (CA) Student | Aspiring Developer</p>
  <nav>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </nav>
</header>
<main>
  <section id="about">
    <h2>About</h2>
    <p>I am a third-year BBA (CA) student who enjoys coding and building simple web projects.</p>
  </section>
  <section id="skills">
    <h2>Skills</h2>
    <ul class="skills">
      <li>HTML</li><li>CSS</li><li>Java</li><li>Python</li><li>SQL</li>
    </ul>
  </section>
  <section id="projects">
    <h2>Projects</h2>
    <div class="cards">
      <article class="card"><h3>Project One</h3><p>Short description here.</p></article>
      <article class="card"><h3>Project Two</h3><p>Short description here.</p></article>
      <article class="card"><h3>Project Three</h3><p>Short description here.</p></article>
    </div>
  </section>
  <section id="contact">
    <h2>Contact</h2>
    <p>Email: <a href="mailto:bhoomilangote@gmail.com">bhoomilangote@gmail.com</a></p>
    <p><a href="https://github.com/YOUR-USERNAME">My GitHub</a></p>
  </section>
</main>
<footer><p>&copy; 2026 Mrudula Langot</p></footer>
</body>
</html>

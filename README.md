
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aftab Shaikh | SDET Portfolio</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
:root {
  --bg: #080b14;
  --card: #111827;
  --primary: #00e5ff;
  --purple: #9b5cff;
  --text: #f4f7ff;
  --muted: #9ca8bd;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: 'Inter', sans-serif;
  background: var(--bg);
  color: var(--text);
  overflow-x: hidden;
}

body::before {
  content: "";
  position: fixed;
  width: 500px;
  height: 500px;
  background: #0066ff20;
  filter: blur(130px);
  top: -150px;
  left: -100px;
  z-index: -1;
}

body::after {
  content: "";
  position: fixed;
  width: 400px;
  height: 400px;
  background: #9b5cff20;
  filter: blur(130px);
  bottom: 0;
  right: -100px;
  z-index: -1;
}

a {
  text-decoration: none;
  color: inherit;
}

.container {
  width: min(1150px, 90%);
  margin: auto;
}

/* NAVBAR */

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 25px 5%;
  position: sticky;
  top: 0;
  z-index: 100;
  background: #080b14dd;
  backdrop-filter: blur(20px);
  border-bottom: 1px solid #ffffff0d;
}

.logo {
  font-family: 'Space Grotesk';
  font-size: 25px;
  font-weight: 800;
  color: var(--primary);
}

.logo span {
  color: white;
}

.nav-links {
  display: flex;
  gap: 30px;
}

.nav-links a {
  color: var(--muted);
  font-size: 13px;
  transition: .3s;
}

.nav-links a:hover {
  color: var(--primary);
}

.menu {
  display: none;
  font-size: 25px;
  cursor: pointer;
}

/* HERO */

.hero {
  min-height: 90vh;
  display: grid;
  grid-template-columns: 1.2fr .8fr;
  align-items: center;
  gap: 50px;
  padding-top: 50px;
}

.tag {
  display: inline-block;
  padding: 10px 17px;
  border: 1px solid #00e5ff55;
  background: #00e5ff10;
  color: var(--primary);
  border-radius: 30px;
  font-size: 12px;
  margin-bottom: 25px;
}

.hero h1 {
  font-family: 'Space Grotesk';
  font-size: clamp(42px, 6vw, 72px);
  line-height: 1.1;
  margin-bottom: 20px;
}

.gradient {
  background: linear-gradient(90deg, #00e5ff, #9b5cff);
  -webkit-background-clip: text;
  color: transparent;
}

.hero p {
  color: var(--muted);
  line-height: 1.9;
  font-size: 15px;
  max-width: 600px;
}

.buttons {
  display: flex;
  gap: 15px;
  margin-top: 30px;
  flex-wrap: wrap;
}

.btn {
  padding: 14px 24px;
  border-radius: 9px;
  font-size: 13px;
  font-weight: 700;
  transition: .3s;
}

.btn-primary {
  background: var(--primary);
  color: #06111c;
  box-shadow: 0 0 25px #00e5ff40;
}

.btn-outline {
  border: 1px solid #ffffff30;
}

.btn:hover {
  transform: translateY(-5px);
}

/* 3D CARD */

.scene {
  perspective: 1000px;
  display: flex;
  justify-content: center;
}

.profile-card {
  width: 320px;
  height: 390px;
  background: linear-gradient(145deg, #17263d, #0c1120);
  border: 1px solid #00e5ff55;
  border-radius: 25px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
  transform-style: preserve-3d;
  animation: float 4s ease-in-out infinite;
  box-shadow: 0 30px 80px #0008, 0 0 40px #00e5ff18;
  transition: transform .15s ease;
}

@keyframes float {
  0%,100% { transform: translateY(0) rotateY(-8deg); }
  50% { transform: translateY(-15px) rotateY(8deg); }
}

.avatar {
  width: 125px;
  height: 125px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary), var(--purple));
  display: grid;
  place-items: center;
  font-family: 'Space Grotesk';
  font-size: 45px;
  font-weight: 800;
  color: #080b14;
  border: 5px solid #ffffff20;
  box-shadow: 0 0 40px #00e5ff55;
  transform: translateZ(50px);
}

.profile-card h2 {
  margin-top: 25px;
  font-family: 'Space Grotesk';
  transform: translateZ(40px);
}

.profile-card p {
  color: var(--primary);
  margin-top: 10px;
  font-size: 12px;
  transform: translateZ(35px);
}

.status {
  margin-top: 25px;
  padding: 10px 17px;
  border-radius: 30px;
  background: #00e5ff15;
  color: var(--primary);
  font-size: 11px;
  transform: translateZ(30px);
}

/* SECTIONS */

section {
  padding: 100px 0;
}

.section-heading {
  text-align: center;
  margin-bottom: 55px;
}

.section-heading h2 {
  font-family: 'Space Grotesk';
  font-size: 38px;
  margin-bottom: 12px;
}

.section-heading p {
  color: var(--muted);
  font-size: 14px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 22px;
}

.card {
  background: linear-gradient(145deg, #151e30, #0d1422);
  border: 1px solid #ffffff12;
  padding: 28px;
  border-radius: 16px;
  transition: .35s;
  transform-style: preserve-3d;
}

.card:hover {
  transform: translateY(-10px) rotateX(3deg);
  border-color: #00e5ff70;
  box-shadow: 0 20px 45px #0006;
}

.icon {
  font-size: 30px;
  margin-bottom: 20px;
}

.card h3 {
  font-family: 'Space Grotesk';
  margin-bottom: 12px;
  font-size: 19px;
}

.card p {
  color: var(--muted);
  font-size: 13px;
  line-height: 1.8;
}

/* SKILLS */

.skills {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 13px;
}

.skill {
  padding: 15px 22px;
  background: #121c2d;
  border: 1px solid #ffffff15;
  border-radius: 10px;
  font-size: 13px;
  color: var(--primary);
  transition: .3s;
}

.skill:hover {
  transform: translateY(-5px);
  background: #00e5ff15;
  border-color: var(--primary);
}

/* EXPERIENCE */

.timeline {
  max-width: 800px;
  margin: auto;
  border-left: 2px solid #00e5ff55;
  padding-left: 35px;
}

.timeline-card {
  background: var(--card);
  padding: 30px;
  border-radius: 15px;
  border: 1px solid #ffffff15;
  margin-bottom: 25px;
  position: relative;
}

.timeline-card::before {
  content: "";
  position: absolute;
  left: -43px;
  top: 35px;
  width: 14px;
  height: 14px;
  background: var(--primary);
  border-radius: 50%;
  box-shadow: 0 0 15px var(--primary);
}

.timeline-card h3 {
  font-size: 21px;
  margin-bottom: 8px;
}

.timeline-card .date {
  color: var(--primary);
  font-size: 12px;
  margin-bottom: 15px;
}

.timeline-card p,
.timeline-card li {
  color: var(--muted);
  font-size: 13px;
  line-height: 1.9;
}

.timeline-card ul {
  padding-left: 18px;
}

/* PROJECT */

.project {
  background: linear-gradient(135deg, #131e32, #111827);
  border: 1px solid #00e5ff40;
  border-radius: 20px;
  padding: 40px;
  max-width: 900px;
  margin: auto;
}

.project h3 {
  font-family: 'Space Grotesk';
  font-size: 25px;
  margin-bottom: 15px;
}

.project p {
  color: var(--muted);
  line-height: 1.9;
  font-size: 14px;
}

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 25px 0;
}

.project-tags span {
  background: #00e5ff15;
  color: var(--primary);
  padding: 9px 13px;
  font-size: 11px;
  border-radius: 6px;
}

/* CONTACT */

.contact-box {
  text-align: center;
  background: linear-gradient(135deg, #131e32, #17112c);
  border: 1px solid #ffffff15;
  padding: 55px 25px;
  border-radius: 20px;
}

.contact-box h2 {
  font-family: 'Space Grotesk';
  font-size: 35px;
  margin-bottom: 15px;
}

.contact-box p {
  color: var(--muted);
  margin-bottom: 25px;
}

.contact-links {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 15px;
}

.contact-links a {
  padding: 13px 18px;
  background: #ffffff10;
  border: 1px solid #ffffff20;
  border-radius: 8px;
  font-size: 13px;
  transition: .3s;
}

.contact-links a:hover {
  border-color: var(--primary);
  color: var(--primary);
}

/* FOOTER */

footer {
  text-align: center;
  padding: 30px;
  color: var(--muted);
  font-size: 12px;
  border-top: 1px solid #ffffff10;
}

footer span {
  color: var(--primary);
}

/* RESPONSIVE */

@media(max-width: 800px) {
  .hero {
    grid-template-columns: 1fr;
    text-align: center;
    padding-top: 70px;
  }

  .hero p {
    margin: auto;
  }

  .buttons {
    justify-content: center;
  }

  .scene {
    margin-top: 30px;
  }

  .grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .nav-links {
    display: none;
    position: absolute;
    top: 75px;
    right: 5%;
    background: #111827;
    padding: 25px;
    flex-direction: column;
    border: 1px solid #ffffff20;
    border-radius: 12px;
  }

  .nav-links.active {
    display: flex;
  }

  .menu {
    display: block;
  }
}

@media(max-width: 520px) {
  .grid {
    grid-template-columns: 1fr;
  }

  .profile-card {
    width: 280px;
    height: 350px;
  }

  .section-heading h2 {
    font-size: 30px;
  }

  .project {
    padding: 25px;
  }
}
</style>
</head>

<body>

<nav>
  <a href="#" class="logo">AFTAB<span>.</span></a>

  <div class="nav-links" id="navLinks">
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#experience">Experience</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </div>

  <div class="menu" onclick="toggleMenu()">☰</div>
</nav>

<!-- HERO -->

<div class="container">
<section class="hero" id="home">

  <div>
    <div class="tag">● SOFTWARE TEST ENGINEER | SDET ASPIRANT</div>

    <h1>
      Hi, I'm <span class="gradient">Aftab Shaikh</span>
    </h1>

    <h2 style="font-size:21px;margin-bottom:20px;">
      Manual & Automation Test Engineer
    </h2>

    <p>
      Passionate Software Test Engineer with 1 year of experience
      in Manual Testing, Playwright Automation and REST API Testing.
      Focused on building reliable, scalable and high-quality
      software through effective testing strategies.
    </p>

    <div class="buttons">
      <a href="#projects" class="btn btn-primary">Explore My Work ↗</a>
      <a href="#contact" class="btn btn-outline">Contact Me</a>
    </div>
  </div>

  <div class="scene">
    <div class="profile-card" id="profileCard">
      <div class="avatar">AS</div>
      <h2>SHAIKH AFTAB</h2>
      <p>SOFTWARE TEST ENGINEER</p>
      <div class="status">✦ Open to Opportunities</div>
      <p style="color:#9ca8bd;margin-top:20px;">
        Hyderabad, India
      </p>
    </div>
  </div>

</section>
</div>

<!-- ABOUT -->

<section id="about">
<div class="container">

<div class="section-heading">
  <h2>About <span class="gradient">Me</span></h2>
  <p>Quality is not an act, it is a habit.</p>
</div>

<div class="grid">

  <div class="card">
    <div class="icon">🧪</div>
    <h3>Manual Testing</h3>
    <p>Functional, Regression, Smoke, Sanity, Integration Testing, Test Case Design and Defect Reporting.</p>
  </div>

  <div class="card">
    <div class="icon">⚡</div>
    <h3>Automation Testing</h3>
    <p>Building reusable UI automation scripts using Playwright, JavaScript and Page Object Model.</p>
  </div>

  <div class="card">
    <div class="icon">🔌</div>
    <h3>API Testing</h3>
    <p>REST API validation using Postman, HTTP methods, status codes and JSON request/response validation.</p>
  </div>

</div>
</div>
</section>

<!-- SKILLS -->

<section id="skills">
<div class="container">

<div class="section-heading">
  <h2>Technical <span class="gradient">Skills</span></h2>
  <p>Technologies and tools I work with</p>
</div>

<div class="skills">
  <div class="skill">Playwright</div>
  <div class="skill">JavaScript</div>
  <div class="skill">Manual Testing</div>
  <div class="skill">Automation Testing</div>
  <div class="skill">Postman</div>
  <div class="skill">REST API</div>
  <div class="skill">Page Object Model</div>
  <div class="skill">Cucumber BDD</div>
  <div class="skill">Jira</div>
  <div class="skill">Git & GitHub</div>
  <div class="skill">SQL</div>
  <div class="skill">Selenium Basics</div>
  <div class="skill">Agile Scrum</div>
  <div class="skill">SDLC & STLC</div>
  <div class="skill">Cross Browser Testing</div>
</div>

</div>
</section>

<!-- EXPERIENCE -->

<section id="experience">
<div class="container">

<div class="section-heading">
  <h2>Work <span class="gradient">Experience</span></h2>
  <p>My professional journey</p>
</div>

<div class="timeline">

  <div class="timeline-card">
    <h3>Software Engineer</h3>
    <div class="date">COGNIZANT TECHNOLOGY SOLUTIONS | DEC 2025 – PRESENT</div>

    <ul>
      <li>Performed Functional, Regression, Smoke, Sanity and Integration Testing.</li>
      <li>Designed and executed test cases based on business requirements.</li>
      <li>Performed REST API Testing using Postman.</li>
      <li>Developed UI automation scripts using Playwright and JavaScript.</li>
      <li>Identified, reported and tracked defects using Jira.</li>
      <li>Performed database validation using SQL queries.</li>
      <li>Collaborated with QA and Development teams in Agile Scrum.</li>
    </ul>
  </div>

</div>
</div>
</section>

<!-- PROJECT -->

<section id="projects">
<div class="container">

<div class="section-heading">
  <h2>Featured <span class="gradient">Project</span></h2>
  <p>Practical testing and automation experience</p>
</div>

<div class="project">

  <h3>🛒 Playwright E-Commerce Automation Framework</h3>

  <p>
    Developed a reusable E-Commerce UI Automation Framework using
    Playwright with JavaScript and Page Object Model (POM).
    Automated 30+ end-to-end test scenarios covering Login,
    Product Search, Add to Cart, Checkout and Order Management.
  </p>

  <div class="project-tags">
    <span>Playwright</span>
    <span>JavaScript</span>
    <span>POM</span>
    <span>Manual Testing</span>
    <span>Cross Browser</span>
    <span>HTML Reports</span>
  </div>

  <p>
    ✔ 30+ Automated Test Scenarios<br>
    ✔ Chromium, Firefox & WebKit<br>
    ✔ Screenshots, Traces & HTML Reports<br>
    ✔ Reusable Functions and Assertions
  </p>

  <!-- Add your actual GitHub repository URL here -->
  <div class="buttons">
    <a href="https://github.com/" target="_blank" rel="noopener noreferrer"
       class="btn btn-primary">GitHub Repository ↗</a>
  </div>

</div>
</div>
</section>

<!-- EDUCATION -->

<section id="education">
<div class="container">

<div class="section-heading">
  <h2>My <span class="gradient">Education</span></h2>
  <p>Academic background and professional learning</p>
</div>

<div class="grid">

  <div class="card">
    <div class="icon">🎓</div>
    <h3>Bachelor of Commerce</h3>
    <p>Swami Ramanand Teerth Marathwada University</p>
    <p style="color:#00e5ff;margin-top:12px;">2020 – 2023</p>
  </div>

  <div class="card">
    <div class="icon">💻</div>
    <h3>SDET Program</h3>
    <p>Masai School</p>
    <p style="color:#00e5ff;margin-top:12px;">2024 – 2025</p>
  </div>

</div>
</div>
</section>

<!-- CONTACT -->

<section id="contact">
<div class="container">

<div class="contact-box">
  <h2>Let's Work <span class="gradient">Together</span></h2>

  <p>
    Looking for opportunities to grow as a Software Test Engineer
    and contribute to building quality software.
  </p>

  <div class="contact-links">
    <a href="mailto:aftab020127@gmail.com">✉ Email Me</a>
    <a href="tel:+917387316492">☎ Call Me</a>

    <!-- Replace with your actual LinkedIn URL -->
    <a href="https://www.linkedin.com/" target="_blank" rel="noopener noreferrer">LinkedIn ↗</a>

    <!-- Replace with your actual GitHub profile URL -->
    <a href="https://github.com/" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
  </div>

</div>
</div>
</section>

<footer>
  Designed & Developed by <span>Shaikh Aftab</span> | © 2026 All Rights Reserved
</footer>

<script>
function toggleMenu() {
  document.getElementById("navLinks").classList.toggle("active");
}

document.querySelectorAll(".nav-links a").forEach(link => {
  link.addEventListener("click", () => {
    document.getElementById("navLinks").classList.remove("active");
  });
});

// 3D mouse interaction
const card = document.getElementById("profileCard");

card.addEventListener("mousemove", (e) => {
  const rect = card.getBoundingClientRect();

  const x = e.clientX - rect.left;
  const y = e.clientY - rect.top;

  const rotateY = ((x / rect.width) - 0.5) * 22;
  const rotateX = ((y / rect.height) - 0.5) * -22;

  card.style.animation = "none";
  card.style.transform =
    `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg)`;
});

card.addEventListener("mouseleave", () => {
  card.style.transform = "";
  card.style.animation = "float 4s ease-in-out infinite";
});
</script>

</body>
</html>
i 

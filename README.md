<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#eaf3fb">
  <title>Y. Sahithya Naidu | Portfolio</title>
  <style>
    :root {
      --ink: #111827;
      --muted: #667085;
      --line: rgba(17, 24, 39, 0.10);
      --panel: rgba(255, 255, 255, 0.88);
      --lime: #86b91f;
      --coral: #e96750;
      --blue: #5c8df1;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      min-height: 100vh;
      overflow-x: hidden;
      color: var(--ink);
      background:
        radial-gradient(circle at 78% 12%, rgba(119, 169, 255, 0.18), transparent 22rem),
        radial-gradient(circle at 12% 68%, rgba(185, 243, 74, 0.08), transparent 20rem),
        #eaf3fb;
      font-family: Inter, "Segoe UI", Arial, sans-serif;
    }

    body::before {
      content: "";
      position: fixed;
      inset: 0;
      z-index: -2;
      background-image:
        linear-gradient(rgba(17,24,39,.035) 1px, transparent 1px),
        linear-gradient(90deg, rgba(17,24,39,.035) 1px, transparent 1px);
      background-size: 52px 52px;
      mask-image: linear-gradient(to bottom, black, transparent 85%);
    }

    a { color: inherit; }

    .cursor-glow {
      position: fixed;
      width: 28rem;
      aspect-ratio: 1;
      border-radius: 50%;
      pointer-events: none;
      z-index: -1;
      transform: translate(-50%, -50%);
      background: radial-gradient(circle, rgba(185, 243, 74, 0.075), transparent 68%);
    }

    nav {
      position: fixed;
      top: 18px;
      left: 50%;
      z-index: 20;
      width: min(1120px, calc(100% - 32px));
      height: 64px;
      transform: translateX(-50%);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 8px 10px 8px 20px;
      border: 1px solid var(--line);
      border-radius: 18px;
      background: rgba(234, 243, 251, 0.88);
      backdrop-filter: blur(18px);
      box-shadow: 0 18px 50px rgba(28, 39, 55, 0.10);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 800;
      letter-spacing: -0.02em;
    }

    .brand-mark {
      display: grid;
      width: 36px;
      height: 36px;
      place-items: center;
      border-radius: 11px;
      color: #11150b;
      background: var(--lime);
      transform: rotate(-5deg);
      box-shadow: 0 8px 22px rgba(185, 243, 74, 0.18);
    }

    nav ul {
      display: flex;
      align-items: center;
      gap: 4px;
      margin: 0;
      padding: 0;
      list-style: none;
    }

    nav a {
      display: block;
      padding: 12px 13px;
      border-radius: 10px;
      color: var(--muted);
      font-size: 0.86rem;
      font-weight: 700;
      text-decoration: none;
      transition: 180ms ease;
    }

    nav a:hover, nav a.active {
      color: var(--ink);
      background: rgba(17,24,39,.055);
    }

    main { padding: 0 24px; }

    section {
      width: min(1120px, 100%);
      margin: 0 auto;
      padding: 112px 0 48px;
    }

    .hero {
      min-height: 100vh;
      display: grid;
      grid-template-columns: 1.15fr .85fr;
      align-items: center;
      gap: 56px;
      padding-top: 108px;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 9px;
      margin-bottom: 22px;
      color: var(--lime);
      font-size: 0.78rem;
      font-weight: 800;
      letter-spacing: 0.15em;
      text-transform: uppercase;
    }

    .eyebrow::before {
      content: "";
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--lime);
      box-shadow: 0 0 18px var(--lime);
    }

    h1 {
      max-width: 780px;
      margin: 0;
      font-size: clamp(3.7rem, 7.6vw, 7.2rem);
      line-height: 0.86;
      letter-spacing: -0.065em;
    }

    h1 span {
      display: block;
      color: transparent;
      -webkit-text-stroke: 1.5px rgba(17, 24, 39, 0.55);
    }

    .hero-copy {
      max-width: 600px;
      margin: 30px 0 28px;
      color: var(--muted);
      font-size: clamp(1rem, 1.5vw, 1.16rem);
      line-height: 1.75;
    }

    .actions { display: flex; gap: 12px; flex-wrap: wrap; }

    .button {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      min-height: 50px;
      padding: 0 18px;
      border: 1px solid var(--line);
      border-radius: 12px;
      color: var(--ink);
      background: rgba(255,255,255,.035);
      font-size: 0.9rem;
      font-weight: 800;
      text-decoration: none;
      transition: 180ms ease;
    }

    .button.primary {
      color: #10140a;
      border-color: var(--lime);
      background: var(--lime);
      box-shadow: 0 12px 34px rgba(185, 243, 74, 0.12);
    }

    .button:hover { transform: translateY(-3px); border-color: rgba(185,243,74,.55); }

    .orb-stage {
      min-height: 520px;
      display: grid;
      place-items: center;
      perspective: 900px;
    }

    .orb {
      position: relative;
      width: min(360px, 70vw);
      aspect-ratio: 1;
      border: 1px solid rgba(17,24,39,.09);
      border-radius: 50%;
      background:
        radial-gradient(circle at 35% 28%, rgba(255,255,255,.16), transparent 8%),
        radial-gradient(circle at 62% 68%, rgba(185,243,74,.20), transparent 34%),
        linear-gradient(145deg, rgba(119,169,255,.20), rgba(255,255,255,.72) 52%, rgba(255,128,102,.12));
      box-shadow:
        inset -30px -26px 60px rgba(28,39,55,.16),
        inset 18px 18px 45px rgba(255,255,255,.55),
        0 50px 100px rgba(28,39,55,.16);
      transform-style: preserve-3d;
      animation: float 5.5s ease-in-out infinite;
    }

    .orb::before, .orb::after {
      content: "";
      position: absolute;
      inset: 11%;
      border: 1px solid rgba(185,243,74,.18);
      border-radius: 50%;
      transform: rotateX(68deg) rotateZ(18deg);
    }

    .orb::after {
      inset: 21%;
      border-color: rgba(119,169,255,.24);
      transform: rotateY(68deg) rotateZ(-22deg);
    }

    .orb-core {
      position: absolute;
      left: 50%;
      top: 50%;
      width: 95px;
      height: 95px;
      display: grid;
      place-items: center;
      transform: translate(-50%, -50%) translateZ(60px);
      border: 1px solid rgba(17,24,39,.10);
      border-radius: 28px;
      background: rgba(255,255,255,.88);
      backdrop-filter: blur(12px);
      font-size: 2.2rem;
      font-weight: 900;
      box-shadow: 0 20px 50px rgba(28,39,55,.16);
    }

    .orbit-dot {
      position: absolute;
      width: 14px;
      height: 14px;
      border-radius: 50%;
      background: var(--lime);
      box-shadow: 0 0 22px var(--lime);
      animation: orbit 8s linear infinite;
      transform-origin: 180px 180px;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0) rotateX(4deg) rotateY(-8deg); }
      50% { transform: translateY(-18px) rotateX(-3deg) rotateY(8deg); }
    }

    @keyframes orbit {
      to { transform: rotate(360deg) translateX(180px) rotate(-360deg); }
    }

    .section-head {
      display: flex;
      align-items: end;
      justify-content: space-between;
      gap: 24px;
      margin-bottom: 30px;
    }

    .section-head h2 {
      margin: 0;
      font-size: clamp(2.4rem, 5vw, 4.6rem);
      line-height: 1;
      letter-spacing: -0.05em;
    }

    .section-index {
      color: var(--lime);
      font-family: Consolas, monospace;
      font-size: 0.82rem;
    }

    .glass {
      border: 1px solid var(--line);
      border-radius: 22px;
      background: linear-gradient(145deg, rgba(255,255,255,.92), rgba(225,238,249,.82));
      box-shadow: 0 28px 70px rgba(28,39,55,.09);
      backdrop-filter: blur(12px);
    }

    .about-grid {
      display: grid;
      grid-template-columns: 1.3fr .7fr;
      gap: 18px;
    }

    .about-card {
      padding: clamp(28px, 5vw, 52px);
    }

    .about-card p {
      max-width: 760px;
      margin: 0;
      color: #4e5969;
      font-size: clamp(1.05rem, 2vw, 1.38rem);
      line-height: 1.75;
    }

    .stat-card {
      display: grid;
      align-content: end;
      min-height: 260px;
      padding: 28px;
    }

    .stat-card strong {
      display: block;
      color: var(--lime);
      font-size: clamp(3.7rem, 8vw, 6.5rem);
      line-height: .85;
      letter-spacing: -0.07em;
    }

    .stat-card span { margin-top: 14px; color: var(--muted); }

    .card-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    .card {
      position: relative;
      min-height: 250px;
      padding: 28px;
      overflow: hidden;
      transition: transform 220ms ease, border-color 220ms ease;
      transform-style: preserve-3d;
    }

    .card:hover {
      transform: translateY(-8px) rotateX(2deg);
      border-color: rgba(185,243,74,.28);
    }

    .card-number {
      color: var(--muted);
      font-family: Consolas, monospace;
      font-size: 0.78rem;
    }

    .card h3 {
      margin: 58px 0 10px;
      font-size: 1.42rem;
      letter-spacing: -0.03em;
    }

    .card p { margin: 0; color: var(--muted); line-height: 1.6; }

    .card-tag {
      position: absolute;
      right: 20px;
      top: 20px;
      padding: 7px 9px;
      border-radius: 8px;
      color: var(--lime);
      background: rgba(185,243,74,.08);
      font-size: 0.68rem;
      font-weight: 800;
      text-transform: uppercase;
    }

    .skills-layout {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
    }

    .skill-panel { padding: 30px; }

    .skill {
      display: grid;
      grid-template-columns: 110px 1fr 42px;
      align-items: center;
      gap: 16px;
      margin: 22px 0;
      color: #cbd3df;
    }

    .skill-name { font-weight: 800; }
    .skill-value { color: var(--lime); font-family: Consolas, monospace; }

    .bar {
      height: 7px;
      overflow: hidden;
      border-radius: 20px;
      background: rgba(17,24,39,.07);
    }

    .progress {
      height: 100%;
      width: var(--progress);
      border-radius: inherit;
      background: linear-gradient(90deg, var(--lime), #d8ff8d);
      box-shadow: 0 0 16px rgba(185,243,74,.24);
    }

    .project-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
    }

    .project {
      min-height: 330px;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      padding: 32px;
      background:
        linear-gradient(135deg, rgba(119,169,255,.12), transparent 55%),
        linear-gradient(145deg, rgba(255,255,255,.92), rgba(248,250,252,.78));
    }

    .project:nth-child(2) {
      background:
        linear-gradient(135deg, rgba(255,128,102,.12), transparent 55%),
        linear-gradient(145deg, rgba(255,255,255,.92), rgba(248,250,252,.78));
    }

    .project h3 { margin: 12px 0 10px; font-size: clamp(1.8rem, 4vw, 2.8rem); }
    .project p { max-width: 520px; color: var(--muted); line-height: 1.7; }

    .project-visual {
      height: 90px;
      margin-bottom: auto;
      border: 1px solid var(--line);
      border-radius: 14px;
      background:
        repeating-linear-gradient(90deg, transparent 0 28px, rgba(17,24,39,.055) 29px 30px),
        repeating-linear-gradient(0deg, transparent 0 28px, rgba(17,24,39,.055) 29px 30px);
      transform: perspective(500px) rotateX(55deg) rotateZ(-8deg);
      transform-origin: center bottom;
      box-shadow: 0 25px 40px rgba(0,0,0,.22);
    }

    .contact {
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: end;
      min-height: 520px;
      padding: clamp(30px, 6vw, 70px);
    }

    .contact h2 {
      margin: 12px 0;
      font-size: clamp(3.2rem, 7vw, 6.5rem);
      line-height: .92;
      letter-spacing: -0.065em;
    }

    .contact-links {
      display: grid;
      justify-items: end;
      gap: 12px;
    }

    .contact-link {
      width: min(390px, 100%);
      display: flex;
      justify-content: space-between;
      padding: 17px 18px;
      border: 1px solid var(--line);
      border-radius: 12px;
      color: #394150;
      text-decoration: none;
      transition: 180ms ease;
    }

    .contact-link:hover { color: #10140a; border-color: var(--lime); background: var(--lime); }

    footer {
      width: min(1120px, calc(100% - 48px));
      margin: 20px auto 0;
      padding: 30px 0 40px;
      display: flex;
      justify-content: space-between;
      border-top: 1px solid var(--line);
      color: var(--muted);
      font-size: 0.78rem;
    }

    .reveal {
      opacity: 0;
      transform: translateY(24px);
      transition: opacity 700ms ease, transform 700ms ease;
    }

    .reveal.visible { opacity: 1; transform: translateY(0); }

    @media (max-width: 900px) {
      nav ul a { padding: 10px 8px; }
      nav ul a:nth-child(3), nav ul a:nth-child(5) { display: none; }
      .hero { grid-template-columns: 1fr; padding-top: 150px; }
      .orb-stage { min-height: 380px; }
      .orb { width: 320px; }
      .about-grid, .skills-layout, .project-grid, .contact { grid-template-columns: 1fr; }
      .card-grid { grid-template-columns: 1fr 1fr; }
      .contact { align-items: start; }
      .contact-links { justify-items: start; }
    }

    @media (max-width: 620px) {
      main { padding: 0 16px; }
      nav { width: calc(100% - 20px); top: 10px; height: 58px; }
      nav ul a:not(.active) { display: none; }
      nav ul a.active { display: block; }
      .brand { font-size: 0.88rem; }
      section { padding-top: 92px; }
      .hero { min-height: auto; padding-top: 130px; padding-bottom: 50px; }
      h1 { font-size: clamp(3.2rem, 16vw, 5rem); }
      .orb-stage { min-height: 330px; }
      .orb { width: 270px; }
      .orbit-dot { transform-origin: 135px 135px; animation: none; }
      .section-head { align-items: start; }
      .card-grid, .about-grid, .skills-layout, .project-grid { grid-template-columns: 1fr; }
      .card { min-height: 220px; }
      .skill { grid-template-columns: 90px 1fr 38px; gap: 9px; }
      .contact { min-height: 430px; }
      footer { width: calc(100% - 32px); }
    }
  </style>
</head>
<body>
  <div class="cursor-glow" aria-hidden="true"></div>

  <nav aria-label="Primary navigation">
    <div class="brand"><span class="brand-mark">YN</span><span>Y. Sahithya</span></div>
    <ul>
      <li><a href="#home" class="active">Home</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#education">Education</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <main>
    <section class="hero" id="home">
      <div class="reveal">
        <div class="eyebrow">Available for opportunities</div>
        <h1>Creative <span>Developer.</span></h1>
        <p class="hero-copy">Hi, I'm Y. Sahithya Naidu — a BSc Computer Science student building thoughtful digital experiences while growing my skills in technology and communication.</p>
        <div class="actions">
          <a class="button primary" href="#projects">View my work <span>↗</span></a>
          <a class="button" href="https://mail.google.com/mail/?view=cm&fs=1&to=sahithyanaidu@gmail.com" target="_blank" rel="noopener noreferrer">Get in touch</a>
        </div>
      </div>

      <div class="orb-stage reveal" aria-label="Decorative 3D portfolio sphere">
        <div class="orb" id="orb">
          <div class="orbit-dot"></div>
          <div class="orb-core">YN</div>
        </div>
      </div>
    </section>

    <section id="about">
      <div class="section-head reveal">
        <h2>About me</h2>
        <span class="section-index">01 / PROFILE</span>
      </div>
      <div class="about-grid reveal">
        <article class="glass about-card">
          <p>I am passionate about learning new technologies, strengthening my technical foundation, and turning ideas into practical digital solutions. My goal is to become a successful technology professional through continuous learning and meaningful work.</p>
        </article>
        <aside class="glass stat-card">
          <strong>2026</strong>
          <span>Currently pursuing BSc Computer Science</span>
        </aside>
      </div>
    </section>

    <section id="education">
      <div class="section-head reveal">
        <h2>Education</h2>
        <span class="section-index">02 / JOURNEY</span>
      </div>
      <div class="card-grid reveal">
        <article class="glass card">
          <span class="card-tag">Completed</span>
          <span class="card-number">2022</span>
          <h3>School</h3>
          <p>ZPHS School</p>
        </article>
        <article class="glass card">
          <span class="card-tag">Completed</span>
          <span class="card-number">2024</span>
          <h3>Intermediate</h3>
          <p>Sri Chaitanya, Vuyurru</p>
        </article>
        <article class="glass card">
          <span class="card-tag">Current</span>
          <span class="card-number">2026 — Present</span>
          <h3>BSc Computer Science</h3>
          <p>Maris Stella College, Vijayawada</p>
        </article>
      </div>
    </section>

    <section id="skills">
      <div class="section-head reveal">
        <h2>Capabilities</h2>
        <span class="section-index">03 / SKILLS</span>
      </div>
      <div class="skills-layout reveal">
        <div class="glass skill-panel">
          <div class="skill"><span class="skill-name">HTML</span><div class="bar"><div class="progress" style="--progress:70%"></div></div><span class="skill-value">70</span></div>
          <div class="skill"><span class="skill-name">CSS</span><div class="bar"><div class="progress" style="--progress:60%"></div></div><span class="skill-value">60</span></div>
        </div>
        <div class="glass skill-panel">
          <div class="skill"><span class="skill-name">Python</span><div class="bar"><div class="progress" style="--progress:50%"></div></div><span class="skill-value">50</span></div>
          <div class="skill"><span class="skill-name">Communication</span><div class="bar"><div class="progress" style="--progress:75%"></div></div><span class="skill-value">75</span></div>
        </div>
      </div>
    </section>

    <section id="projects">
      <div class="section-head reveal">
        <h2>Selected work</h2>
        <span class="section-index">04 / PROJECTS</span>
      </div>
      <div class="project-grid reveal">
        <article class="glass project">
          <div class="project-visual"></div>
          <span class="card-number">01 — WEB DEVELOPMENT</span>
          <h3>Calculator</h3>
          <p>A functional calculator interface developed with HTML, CSS, and JavaScript.</p>
        </article>
        <article class="glass project">
          <div class="project-visual"></div>
          <span class="card-number">02 — SOFTWARE PROJECT</span>
          <h3>Student Management System</h3>
          <p>A complete system for adding, updating, deleting, and viewing student records, marks, departments, and contact information.</p>
        </article>
      </div>
    </section>

    <section id="certificates">
      <div class="section-head reveal">
        <h2>Credentials</h2>
        <span class="section-index">05 / CERTIFICATIONS</span>
      </div>
      <div class="card-grid reveal">
        <article class="glass card">
          <span class="card-number">CERTIFICATE 01</span>
          <h3>Java Programming</h3>
          <p>Programming and application development fundamentals.</p>
        </article>
        <article class="glass card">
          <span class="card-number">CERTIFICATE 02</span>
          <h3>AWS Cloud Computing</h3>
          <p>Foundational cloud computing concepts and AWS services.</p>
        </article>
        <article class="glass card">
          <span class="card-number">NEXT</span>
          <h3>Keep growing</h3>
          <p>Always learning, building, and improving.</p>
        </article>
      </div>
    </section>

    <section id="contact">
      <div class="glass contact reveal">
        <div>
          <span class="eyebrow">Start a conversation</span>
          <h2>Let's<br>connect.</h2>
        </div>
        <div class="contact-links">
          <a class="contact-link" href="https://mail.google.com/mail/?view=cm&fs=1&to=sahithyanaidu@gmail.com" target="_blank" rel="noopener noreferrer"><span>sahithyanaidu@gmail.com</span><span>↗</span></a>
          <a class="contact-link" href="tel:+919121832899"><span>Phone</span><span>↗</span></a>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <span>© 2026 Y. Sahithya Naidu</span>
    <span>Designed with purpose</span>
  </footer>

  <script>
    const glow = document.querySelector(".cursor-glow");
    window.addEventListener("pointermove", (event) => {
      glow.style.left = event.clientX + "px";
      glow.style.top = event.clientY + "px";
    });

    const orb = document.getElementById("orb");
    window.addEventListener("pointermove", (event) => {
      if (window.innerWidth < 900) return;
      const x = (event.clientX / window.innerWidth - 0.5) * 10;
      const y = (event.clientY / window.innerHeight - 0.5) * -10;
      orb.style.animation = "none";
      orb.style.transform = `rotateX(${y}deg) rotateY(${x}deg)`;
    });

    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) entry.target.classList.add("visible");
      });
    }, { threshold: 0.12 });

    document.querySelectorAll(".reveal").forEach((element) => observer.observe(element));

    const sections = [...document.querySelectorAll("main section[id]")];
    const navLinks = [...document.querySelectorAll("nav a")];
    window.addEventListener("scroll", () => {
      let current = "home";
      sections.forEach((section) => {
        if (window.scrollY >= section.offsetTop - 180) current = section.id;
      });
      navLinks.forEach((link) => {
        link.classList.toggle("active", link.getAttribute("href") === "#" + current);
      });
    }, { passive: true });
  </script>
</body>
</html>

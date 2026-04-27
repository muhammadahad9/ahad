<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Muhammad Ahad — Personal Portfolio</title>
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet"/>
  <style>
    :root {
      --navy: #0a0e1a;
      --deep: #0d1530;
      --blue: #1a2a6c;
      --accent: #5b8dee;
      --cyan: #00d4ff;
      --pink: #ff6eb4;
      --white: #f0f4ff;
      --muted: #8a9bbf;
      --card: rgba(255,255,255,0.04);
      --border: rgba(91,141,238,0.18);
    }
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      background: var(--navy);
      color: var(--white);
      font-family: 'DM Sans', sans-serif;
      font-size: 16px;
      line-height: 1.7;
      overflow-x: hidden;
    }

    /* ── Background ── */
    body::before {
      content: '';
      position: fixed; inset: 0;
      background:
        radial-gradient(ellipse 60% 50% at 80% 10%, rgba(91,141,238,.18) 0%, transparent 70%),
        radial-gradient(ellipse 40% 40% at 10% 80%, rgba(0,212,255,.10) 0%, transparent 60%);
      pointer-events: none; z-index: 0;
    }

    /* ── Nav ── */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 1.1rem 5%;
      background: rgba(10,14,26,.85);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
    }
    .logo {
      font-family: 'Syne', sans-serif; font-weight: 800;
      font-size: 1.4rem; color: var(--cyan); letter-spacing: -1px;
    }
    .nav-links { display: flex; gap: 2rem; list-style: none; }
    .nav-links a {
      color: var(--muted); text-decoration: none; font-size: .92rem;
      font-weight: 500; transition: color .25s;
    }
    .nav-links a:hover { color: var(--cyan); }

    /* ── Sections ── */
    section { position: relative; z-index: 1; padding: 6rem 8% 4rem; }
    .section-label {
      font-size: .75rem; font-weight: 700; letter-spacing: .2em;
      color: var(--cyan); text-transform: uppercase; margin-bottom: .6rem;
    }
    h2 {
      font-family: 'Syne', sans-serif; font-size: clamp(2rem, 4vw, 3rem);
      font-weight: 800; line-height: 1.1; margin-bottom: 2.5rem;
    }
    .divider {
      width: 48px; height: 3px;
      background: linear-gradient(90deg, var(--cyan), var(--pink));
      border-radius: 2px; margin-bottom: 2.5rem;
    }

    /* ── Hero ── */
    #hero {
      min-height: 100vh; display: flex; flex-direction: column;
      justify-content: center; padding-top: 6rem;
    }
    .hero-tag {
      display: inline-block; background: rgba(0,212,255,.12);
      border: 1px solid rgba(0,212,255,.3); color: var(--cyan);
      font-size: .8rem; font-weight: 600; letter-spacing: .12em;
      text-transform: uppercase; padding: .35rem .9rem;
      border-radius: 100px; margin-bottom: 1.5rem;
    }
    #hero h1 {
      font-family: 'Syne', sans-serif;
      font-size: clamp(2.8rem, 7vw, 5.5rem);
      font-weight: 800; line-height: 1.05; margin-bottom: 1.2rem;
    }
    #hero h1 span { color: var(--cyan); }
    #hero p {
      font-size: 1.1rem; color: var(--muted); max-width: 520px;
      margin-bottom: 2.2rem;
    }
    .hero-btns { display: flex; gap: 1rem; flex-wrap: wrap; }
    .btn {
      padding: .75rem 1.8rem; border-radius: 8px; font-weight: 600;
      font-size: .95rem; text-decoration: none; transition: all .25s;
      cursor: pointer; border: none; display: inline-block;
    }
    .btn-primary {
      background: linear-gradient(135deg, var(--accent), var(--cyan));
      color: #fff;
    }
    .btn-primary:hover { opacity: .85; transform: translateY(-2px); }
    .btn-outline {
      border: 1.5px solid var(--border); color: var(--white);
      background: transparent;
    }
    .btn-outline:hover { border-color: var(--cyan); color: var(--cyan); }

    /* ── Cards grid ── */
    .cards { display: grid; gap: 1.4rem; }
    .cards-2 { grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); }
    .cards-3 { grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px; padding: 1.8rem;
      transition: border-color .25s, transform .25s;
    }
    .card:hover { border-color: var(--cyan); transform: translateY(-4px); }
    .card h3 {
      font-family: 'Syne', sans-serif; font-size: 1.05rem;
      font-weight: 700; margin-bottom: .5rem;
    }
    .card p { font-size: .9rem; color: var(--muted); }

    /* ── Background section alternation ── */
    .alt-bg { background: rgba(255,255,255,.015); }

    /* ── Skills ── */
    .skills-wrap { display: flex; flex-wrap: wrap; gap: .75rem; }
    .skill-tag {
      background: rgba(91,141,238,.12);
      border: 1px solid rgba(91,141,238,.3);
      color: var(--accent); border-radius: 100px;
      padding: .35rem 1rem; font-size: .85rem; font-weight: 500;
    }

    /* ── Experience timeline ── */
    .timeline { display: flex; flex-direction: column; gap: 2rem; }
    .tl-item { display: flex; gap: 1.5rem; }
    .tl-dot-col { display: flex; flex-direction: column; align-items: center; }
    .tl-dot {
      width: 14px; height: 14px; border-radius: 50%;
      background: linear-gradient(135deg, var(--cyan), var(--accent));
      flex-shrink: 0; margin-top: .35rem;
    }
    .tl-line {
      width: 2px; flex: 1; background: var(--border);
      margin-top: .4rem;
    }
    .tl-body h3 { font-family: 'Syne', sans-serif; font-weight: 700; margin-bottom: .25rem; }
    .tl-meta { font-size: .8rem; color: var(--cyan); margin-bottom: .5rem; }
    .tl-body p { font-size: .9rem; color: var(--muted); }

    /* ── Testimonials ── */
    .quote-card {
      background: var(--card); border: 1px solid var(--border);
      border-radius: 14px; padding: 2rem;
    }
    .quote-card blockquote {
      font-size: 1rem; color: var(--muted); font-style: italic;
      margin-bottom: 1rem;
    }
    .quote-card cite {
      font-size: .85rem; color: var(--white); font-weight: 600;
      font-style: normal;
    }

    /* ── Projects tags ── */
    .proj-tags { display: flex; flex-wrap: wrap; gap: .5rem; margin-top: .9rem; }
    .proj-tag {
      background: rgba(0,212,255,.08); border: 1px solid rgba(0,212,255,.2);
      color: var(--cyan); border-radius: 6px;
      padding: .2rem .65rem; font-size: .75rem;
    }
    .proj-role { font-size: .8rem; color: var(--pink); margin: .5rem 0 .2rem; font-weight: 500; }

    /* ── Articles ── */
    .article-link {
      display: flex; align-items: center; gap: .75rem;
      padding: 1rem 1.4rem; border-radius: 10px;
      border: 1px solid var(--border); background: var(--card);
      text-decoration: none; color: var(--white);
      transition: border-color .25s, background .25s;
      font-size: .95rem;
    }
    .article-link:hover { border-color: var(--cyan); background: rgba(0,212,255,.06); }
    .article-link .arrow { color: var(--cyan); font-size: 1.1rem; }
    .articles-list { display: flex; flex-direction: column; gap: .75rem; }

    /* ── Achievements ── */
    .ach-item { display: flex; align-items: flex-start; gap: 1rem; }
    .ach-icon {
      font-size: 1.5rem; background: rgba(91,141,238,.12);
      border: 1px solid var(--border); border-radius: 10px;
      padding: .5rem .7rem; flex-shrink: 0;
    }

    /* ── Contact ── */
    .contact-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1.2rem; }
    .contact-card {
      background: var(--card); border: 1px solid var(--border);
      border-radius: 12px; padding: 1.4rem;
      display: flex; align-items: center; gap: 1rem;
      text-decoration: none; color: var(--white);
      transition: border-color .25s, transform .2s;
    }
    .contact-card:hover { border-color: var(--cyan); transform: translateY(-3px); }
    .contact-card .ci { font-size: 1.5rem; }
    .contact-card .cl { font-size: .75rem; color: var(--muted); }
    .contact-card .cv { font-size: .95rem; font-weight: 500; }

    /* ── Footer ── */
    footer {
      text-align: center; padding: 2.5rem 8%;
      border-top: 1px solid var(--border);
      color: var(--muted); font-size: .85rem; position: relative; z-index: 1;
    }

    /* ── Animations ── */
    .reveal { opacity: 0; transform: translateY(28px); transition: opacity .6s, transform .6s; }
    .reveal.visible { opacity: 1; transform: none; }

    @media(max-width: 640px) {
      nav .nav-links { display: none; }
      section { padding: 5rem 5% 3rem; }
    }
  </style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="logo">Ahad.dev</div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO / INTRODUCTION -->
<section id="hero">
  <div class="hero-tag">👋 Open to Work</div>
  <h1>Hi, I'm <span>Muhammad Ahad</span><br>Web Developer</h1>
  <p>I build modern, fast, and clean websites. My ambition is to grow as a professional web developer and create digital experiences that are both functional and beautiful.</p>
  <div class="hero-btns">
    <a href="#projects" class="btn btn-primary">View Projects</a>
    <a href="#contact" class="btn btn-outline">Get in Touch</a>
  </div>
</section>

<!-- BACKGROUND / EDUCATION -->
<section id="about" class="alt-bg">
  <div class="section-label">Background</div>
  <h2>Education &amp; Certifications</h2>
  <div class="divider"></div>
  <div class="cards cards-2">
    <div class="card reveal">
      <h3>🎓 BS Computer Science</h3>
      <p class="proj-role">Currently Studying — 2024–2028</p>
      <p>Currently enrolled in a Bachelor's degree in Computer Science, building a strong foundation in programming, data structures, and software development.</p>
    </div>
    <div class="card reveal">
      <h3>⚡ DAE Electrical Diploma</h3>
      <p class="proj-role">Completed — 2023</p>
      <p>Diploma of Associate Engineering in Electrical Technology. Gained hands-on knowledge of electrical systems, circuits, and industrial applications.</p>
    </div>
    <div class="card reveal">
      <h3>📚 Matriculation (SSC)</h3>
      <p class="proj-role">Completed — 2020</p>
      <p>Completed Secondary School Certificate (Matric). Built the academic foundation that led to further studies in engineering and computer science.</p>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="section-label">Work</div>
  <h2>Featured Projects</h2>
  <div class="divider"></div>
  <div class="cards cards-3">
    <div class="card reveal">
      <h3>🛒 ShopFlow</h3>
      <p class="proj-role">Lead Developer</p>
      <p>E-commerce platform with real-time inventory, AI-powered recommendations, and 99.9% uptime SLA.</p>
      <div class="proj-tags"><span class="proj-tag">React</span><span class="proj-tag">Node.js</span><span class="proj-tag">PostgreSQL</span></div>
    </div>
    <div class="card reveal">
      <h3>🏥 MediTrack</h3>
      <p class="proj-role">Full-Stack Engineer</p>
      <p>Patient management system used by 3 clinics. HIPAA-compliant, supports offline-first mobile workflow.</p>
      <div class="proj-tags"><span class="proj-tag">Vue 3</span><span class="proj-tag">Django</span><span class="proj-tag">AWS</span></div>
    </div>
    <div class="card reveal">
      <h3>📊 Dataviz Studio</h3>
      <p class="proj-role">Solo Project</p>
      <p>Drag-and-drop dashboard builder that exports interactive charts as embeddable widgets.</p>
      <div class="proj-tags"><span class="proj-tag">D3.js</span><span class="proj-tag">TypeScript</span><span class="proj-tag">Vite</span></div>
    </div>
    <div class="card reveal">
      <h3>🤖 ChatBot SDK</h3>
      <p class="proj-role">Open Source</p>
      <p>Lightweight JavaScript SDK for embedding LLM-powered chat in any web app. 2k+ GitHub stars.</p>
      <div class="proj-tags"><span class="proj-tag">JavaScript</span><span class="proj-tag">OpenAI API</span></div>
    </div>
    <div class="card reveal">
      <h3>🌍 GeoRoute</h3>
      <p class="proj-role">Team Lead (4 devs)</p>
      <p>Logistics optimization app reducing delivery routes by up to 30% using graph algorithms.</p>
      <div class="proj-tags"><span class="proj-tag">Python</span><span class="proj-tag">FastAPI</span><span class="proj-tag">Mapbox</span></div>
    </div>
    <div class="card reveal">
      <h3>🎨 PortfolioGen</h3>
      <p class="proj-role">Creator</p>
      <p>AI-assisted tool that generates personal portfolio sites from a simple JSON resume file.</p>
      <div class="proj-tags"><span class="proj-tag">Next.js</span><span class="proj-tag">Tailwind</span><span class="proj-tag">Vercel AI</span></div>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section id="skills" class="alt-bg">
  <div class="section-label">Abilities</div>
  <h2>Technical Skills</h2>
  <div class="divider"></div>
  <div class="cards cards-2">
    <div class="card reveal">
      <h3>Frontend</h3>
      <div class="skills-wrap" style="margin-top:.9rem">
        <span class="skill-tag">HTML / CSS</span><span class="skill-tag">JavaScript (ES2024)</span>
        <span class="skill-tag">TypeScript</span><span class="skill-tag">React</span>
        <span class="skill-tag">Vue 3</span><span class="skill-tag">Next.js</span>
        <span class="skill-tag">Tailwind CSS</span><span class="skill-tag">Figma</span>
      </div>
    </div>
    <div class="card reveal">
      <h3>Backend &amp; Cloud</h3>
      <div class="skills-wrap" style="margin-top:.9rem">
        <span class="skill-tag">Node.js</span><span class="skill-tag">Python</span>
        <span class="skill-tag">Django / FastAPI</span><span class="skill-tag">PostgreSQL</span>
        <span class="skill-tag">MongoDB</span><span class="skill-tag">Redis</span>
        <span class="skill-tag">AWS</span><span class="skill-tag">Docker</span>
        <span class="skill-tag">CI/CD</span>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="section-label">Career</div>
  <h2>Work Experience</h2>
  <div class="divider"></div>
  <div class="timeline">
    <div class="tl-item reveal">
      <div class="tl-dot-col"><div class="tl-dot"></div><div class="tl-line"></div></div>
      <div class="tl-body">
        <h3>Senior Frontend Engineer — TechNova Inc.</h3>
        <div class="tl-meta">Jan 2024 – Present · Remote</div>
        <p>Lead a team of 4 engineers rebuilding the company's SaaS dashboard. Reduced page load time by 45% and improved accessibility score to AA standard.</p>
      </div>
    </div>
    <div class="tl-item reveal">
      <div class="tl-dot-col"><div class="tl-dot"></div><div class="tl-line"></div></div>
      <div class="tl-body">
        <h3>Full-Stack Developer — Startly Agency</h3>
        <div class="tl-meta">Jun 2022 – Dec 2023 · Hybrid</div>
        <p>Delivered 12 client projects end-to-end. Introduced automated testing (Jest + Playwright) that cut regression bugs by 60%.</p>
      </div>
    </div>
    <div class="tl-item reveal">
      <div class="tl-dot-col"><div class="tl-dot"></div></div>
      <div class="tl-body">
        <h3>Junior Developer Intern — DataBridge</h3>
        <div class="tl-meta">Jun 2021 – May 2022 · On-site</div>
        <p>Built internal analytics dashboards used daily by 200+ employees. Contributed to open-source data visualization library.</p>
      </div>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section class="alt-bg">
  <div class="section-label">Testimonials</div>
  <h2>What People Say</h2>
  <div class="divider"></div>
  <div class="cards cards-2">
    <div class="quote-card reveal">
      <blockquote>"Alex consistently delivered features ahead of schedule and mentored junior devs with patience and clarity. A genuine asset to any team."</blockquote>
      <cite>— Sarah M., Engineering Manager at TechNova Inc.</cite>
    </div>
    <div class="quote-card reveal">
      <blockquote>"Exceptional attention to detail and design sensibility. Our client satisfaction scores jumped 30% after Alex revamped the UI."</blockquote>
      <cite>— Carlos D., CTO at Startly Agency</cite>
    </div>
    <div class="quote-card reveal">
      <blockquote>"Alex's open-source SDK saved us weeks of work. Clean code, great docs, and responsive to issues — rare combination."</blockquote>
      <cite>— Priya K., Lead Engineer at CodeCraft</cite>
    </div>
    <div class="quote-card reveal">
      <blockquote>"Brilliant communicator who translates complex technical concepts for non-technical stakeholders effortlessly."</blockquote>
      <cite>— Tom R., Product Manager at DataBridge</cite>
    </div>
  </div>
</section>

<!-- BLOG / ARTICLES -->
<section>
  <div class="section-label">Blog</div>
  <h2>Articles &amp; Writing</h2>
  <div class="divider"></div>
  <div class="articles-list">
    <a href="#" class="article-link reveal"><span class="arrow">→</span> How I Reduced React Bundle Size by 60% Without Changing a Line of Logic</a>
    <a href="#" class="article-link reveal"><span class="arrow">→</span> Building Accessible Forms: Practical Patterns for Real-World Apps</a>
    <a href="#" class="article-link reveal"><span class="arrow">→</span> The State of Server Components in 2025 — An Honest Take</a>
    <a href="#" class="article-link reveal"><span class="arrow">→</span> From Monolith to Microservices: Lessons Learned the Hard Way</a>
  </div>
</section>

<!-- ACHIEVEMENTS -->
<section class="alt-bg">
  <div class="section-label">Achievements</div>
  <h2>Awards &amp; Honors</h2>
  <div class="divider"></div>
  <div class="cards cards-2">
    <div class="card reveal">
      <div class="ach-item">
        <div class="ach-icon">🏆</div>
        <div>
          <h3>Hackathon Champion</h3>
          <p class="tl-meta">HackPK 2023 — 1st Place out of 200+ teams</p>
          <p>Built a real-time disaster relief coordination app in 24 hours.</p>
        </div>
      </div>
    </div>
    <div class="card reveal">
      <div class="ach-item">
        <div class="ach-icon">⭐</div>
        <div>
          <h3>GitHub Star Developer</h3>
          <p class="tl-meta">2024 — Open Source Recognition</p>
          <p>Recognized by GitHub for community contributions and impactful open-source libraries.</p>
        </div>
      </div>
    </div>
    <div class="card reveal">
      <div class="ach-item">
        <div class="ach-icon">🎖️</div>
        <div>
          <h3>Dean's List</h3>
          <p class="tl-meta">University of Technology — 2021 & 2022</p>
          <p>Top 5% GPA in the Computer Science department for two consecutive academic years.</p>
        </div>
      </div>
    </div>
    <div class="card reveal">
      <div class="ach-item">
        <div class="ach-icon">📣</div>
        <div>
          <h3>Speaker — DevFest 2024</h3>
          <p class="tl-meta">Google Developer Groups</p>
          <p>Delivered a talk on Progressive Web Apps to an audience of 500+ developers.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="section-label">Contact</div>
  <h2>Get In Touch</h2>
  <div class="divider"></div>
  <div class="contact-grid">
    <a href="mailto:muhammadahad9669@gmail.com" class="contact-card reveal">
      <span class="ci">✉️</span>
      <div><div class="cl">Email</div><div class="cv">muhammadahad9669@gmail.com</div></div>
    </a>
    <a href="https://www.linkedin.com/in/ahad-ihsan-109333368" target="_blank" class="contact-card reveal">
      <span class="ci">💼</span>
      <div><div class="cl">LinkedIn</div><div class="cv">linkedin.com/in/ahad-ihsan</div></div>
    </a>
    <a href="tel:+923046966699" class="contact-card reveal">
      <span class="ci">📱</span>
      <div><div class="cl">Phone</div><div class="cv">+92 304 696 6699</div></div>
    </a>
  </div>
</section>

<footer>
  <p>Designed &amp; built by <strong>Muhammad Ahad</strong> · 2025 · All rights reserved</p>
</footer>

<script>
  // Scroll reveal
  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); } });
  }, { threshold: 0.12 });
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
</script>
</body>
</html>

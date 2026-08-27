<html lang="en"><head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Raghav Vashisht — Profile</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&amp;family=JetBrains+Mono:wght@400;500&amp;family=Orbitron:wght@600;800&amp;display=swap" rel="stylesheet">
<style>
  :root {
    --canvas: #08080b;
    --surface: #0e0e12;
    --surface-2: #131318;
    --line: rgba(255,255,255,0.08);
    --line-strong: rgba(255,255,255,0.16);
    --text: #f4f4f5;
    --dim: #a1a1aa;
    --mute: #6b6b74;
    --accent: #4f8dff;
    --accent-bright: #7da9ff;
    --accent-dim: rgba(79,141,255,0.14);
    --mono: "JetBrains Mono", monospace;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--canvas);
    color: var(--text);
    font-family: "Inter", system-ui, sans-serif;
    line-height: 1.6;
    -webkit-font-smoothing: antialiased;
    overflow-x: hidden;
  }
  img { max-width: 100%; height: auto; display: inline-block; }
  a { color: var(--accent-bright); text-decoration: none; }
  ::selection { background: var(--accent-dim); }
  ::-webkit-scrollbar { width: 10px; }
  ::-webkit-scrollbar-track { background: var(--canvas); }
  ::-webkit-scrollbar-thumb { background: #26262e; border-radius: 6px; border: 2px solid var(--canvas); }

  .wrap { max-width: 1000px; margin: 0 auto; padding: 0 clamp(16px, 4vw, 32px); }
  .glow {
    position: fixed; border-radius: 50%; filter: blur(100px);
    opacity: 0.4; pointer-events: none; z-index: 0;
    background: radial-gradient(circle, var(--accent) 0%, transparent 70%);
  }
  section { position: relative; z-index: 1; }

  /* hero */
  .hero { text-align: center; padding: clamp(48px, 10vh, 90px) 0 40px; }
  .hero .badge {
    display: inline-flex; align-items: center; gap: 8px;
    font-family: var(--mono); font-size: 11px; letter-spacing: 0.14em; text-transform: uppercase;
    color: var(--accent-bright); border: 1px solid var(--line-strong); background: var(--surface);
    padding: 6px 14px; border-radius: 999px; margin-bottom: 26px;
  }
  .dot { width: 7px; height: 7px; border-radius: 50%; background: var(--accent); box-shadow: 0 0 0 4px var(--accent-dim); }
  .hero h1 {
    font-family: "Orbitron", sans-serif; font-weight: 800;
    font-size: clamp(2.2rem, 1.2rem + 5vw, 4.5rem); line-height: 1.02; letter-spacing: -0.01em;
  }
  .hero h1 .accent { color: var(--accent); }
  .hero .sub { margin-top: 14px; color: var(--dim); font-size: clamp(1rem, 0.9rem + 0.6vw, 1.3rem); }
  .stat-badges { margin-top: 24px; display: flex; flex-wrap: wrap; gap: 8px; justify-content: center; }

  .divider { height: 1px; background: var(--line); margin: 8px 0; border: 0; }

  /* section head */
  .shead { display: flex; align-items: center; gap: 12px; margin: 64px 0 28px; }
  .shead .num { font-family: var(--mono); font-size: 12px; color: var(--accent); }
  .shead h2 { font-size: clamp(1.5rem, 1.1rem + 1.6vw, 2.3rem); font-weight: 600; letter-spacing: -0.02em; }
  .shead .rule { flex: 1; height: 1px; background: var(--line); }

  .card {
    background: var(--surface); border: 1px solid var(--line); border-radius: 14px;
    transition: border-color .3s, transform .3s, background .3s;
  }
  .card:hover { border-color: var(--line-strong); background: var(--surface-2); transform: translateY(-3px); }

  .about { display: grid; grid-template-columns: 1.4fr 1fr; gap: 32px; align-items: center; }
  .about ul { list-style: none; display: flex; flex-direction: column; gap: 12px; margin-top: 6px; }
  .about li { color: var(--dim); }
  .about li b { color: var(--text); }
  .about .gif { border-radius: 14px; overflow: hidden; border: 1px solid var(--line); }
  @media (max-width: 720px) { .about { grid-template-columns: 1fr; } .about .gif { order: -1; } }

  .subhead { font-family: var(--mono); text-transform: uppercase; letter-spacing: 0.1em; font-size: 12px; color: var(--accent-bright); margin: 22px 0 12px; }
  .chips { display: flex; flex-wrap: wrap; gap: 8px; }
  .skillicons { text-align: center; margin-top: 26px; }

  .proj-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 18px; }
  @media (max-width: 720px) { .proj-grid { grid-template-columns: 1fr; } }
  .proj { overflow: hidden; display: flex; flex-direction: column; }
  .proj .thumb { aspect-ratio: 16/10; overflow: hidden; background: var(--surface-2); }
  .proj .thumb img { width: 100%; height: 100%; object-fit: cover; }
  .proj .body { padding: 18px 20px 20px; }
  .proj h3 { font-size: 1.15rem; display: flex; align-items: center; gap: 8px; }
  .proj .tag { display: inline-block; font-family: var(--mono); font-size: 11px; color: var(--accent-bright); background: var(--accent-dim); padding: 2px 8px; border-radius: 6px; margin: 8px 0; }
  .proj p { color: var(--dim); font-size: 0.9rem; margin-top: 6px; }
  .proj .stack { font-family: var(--mono); font-size: 11px; color: var(--mute); margin-top: 12px; }
  .proj .links { margin-top: 14px; display: flex; gap: 10px; flex-wrap: wrap; }

  table.data { width: 100%; border-collapse: collapse; font-size: 0.92rem; }
  table.data th, table.data td { text-align: left; padding: 12px 14px; border-bottom: 1px solid var(--line); }
  table.data th { font-family: var(--mono); font-size: 11px; text-transform: uppercase; letter-spacing: 0.06em; color: var(--mute); font-weight: 500; }
  table.data td b { color: var(--text); }
  table.data tr:hover td { background: var(--surface); }
  .tbl-wrap { overflow-x: auto; border: 1px solid var(--line); border-radius: 14px; }

  .impact { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; margin-top: 22px; }
  @media (max-width: 640px) { .impact { grid-template-columns: repeat(2, 1fr); } }
  .impact .cell { padding: 22px 16px; text-align: center; }
  .impact .n { font-family: "Orbitron", sans-serif; font-size: 1.9rem; font-weight: 800; color: var(--accent); }
  .impact .l { font-family: var(--mono); font-size: 10px; text-transform: uppercase; letter-spacing: 0.06em; color: var(--mute); margin-top: 6px; }

  .center { text-align: center; }
  .stats-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; align-items: start; }
  @media (max-width: 720px) { .stats-row { grid-template-columns: 1fr; } }
  .full-img { width: 100%; border-radius: 14px; border: 1px solid var(--line); overflow: hidden; }

  .connect { text-align: center; }
  .connect p.lead { max-width: 60ch; margin: 0 auto 22px; color: var(--dim); }
  .connect .badges { display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; }
  .collab { max-width: 60ch; margin: 26px auto 0; }
  .collab ul { list-style: none; display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; }
  .collab li { font-family: var(--mono); font-size: 12px; color: var(--dim); border: 1px solid var(--line); padding: 6px 12px; border-radius: 999px; }

  footer { text-align: center; padding: 70px 0 50px; }
  footer .snake { margin-top: 30px; }
  .foot-note { font-family: var(--mono); font-size: 12px; color: var(--mute); margin-top: 20px; }
</style>
</head>
<body>
<div class="glow" style="width:520px;height:520px;top:-140px;left:50%;transform:translateX(-50%)"></div>

<!-- HERO -->
<section class="hero wrap">
  <span class="badge"><span class="dot"></span> Java Software Engineer · Bajaj Finserv Health</span>
  <h1>Hi 👋, I'm <span class="accent">Raghav Vashisht</span></h1>
  <p class="sub">Java Backend Engineer · Hackathon Leader · AI Enthusiast</p>
  <img style="margin-top:26px;max-width:760px;width:100%" src="https://readme-typing-svg.demolab.com?font=Orbitron&amp;size=24&amp;duration=2500&amp;pause=1000&amp;color=4F8DFF&amp;center=true&amp;vCenter=true&amp;multiline=true&amp;width=760&amp;height=120&amp;lines=Building+tomorrow's+solutions;AI+%7C+Blockchain+%7C+Full-Stack;Turning+ideas+into+deployable+systems" alt="Typing">
  <div class="stat-badges">
    <img src="https://komarev.com/ghpvc/?username=rv1304&amp;label=Profile%20Views&amp;color=4f8dff&amp;style=for-the-badge&amp;labelColor=0a0a0a" alt="Views">
    <img src="https://img.shields.io/github/followers/rv1304?label=Followers&amp;style=for-the-badge&amp;color=4f8dff&amp;labelColor=0a0a0a&amp;logo=github" alt="Followers">
    <img src="https://img.shields.io/badge/Focus-AI%20%26%20Innovation-4f8dff?style=for-the-badge&amp;labelColor=0a0a0a" alt="Focus">
  </div>
</section>

<!-- ABOUT -->
<section class="wrap">
  <div class="shead"><span class="num">01</span><h2>About Me</h2><span class="rule"></span></div>
  <div class="about">
    <div>
      <ul>
        <li>💼 <b>Java Software Engineer Intern</b> at <b>Bajaj Finserv Health</b> — scalable backend infra</li>
        <li>🎓 <b>CS @ Chitkara University</b> (2027, CGPA <b>9.15</b>) — UCA Elite Cohort, top 3%</li>
        <li>🚀 <b>President</b> at <b>Bits 'N' Bytes Tech Club</b> — leading 80+ members</li>
        <li>🏆 <b>15+ Hackathons Led</b> · 730+ LeetCode solved, global rank 80k</li>
      </ul>
      <div class="subhead">Current mission</div>
      <ul>
        <li>🔭 Building production Java with Spring Boot, microservices, Kafka &amp; Kubernetes</li>
        <li>🌱 Deep in distributed systems, concurrency, caching, and observability (OTel)</li>
        <li>👯 Open to collaboration on backend, AI safety &amp; blockchain projects</li>
        <li>💡 Philosophy: turn complex problems into elegant, correct-under-load solutions</li>
        <li>⚡ Superpower: turning caffeine into thread-safe, deployable systems</li>
      </ul>
    </div>
    <div class="gif">
      <img src="https://user-images.githubusercontent.com/74038190/229223263-cf2e4b07-2615-4f87-9c38-e37600f8381a.gif" alt="Coding" style="width:100%">
    </div>
  </div>
</section>

<!-- TECH -->
<section class="wrap">
  <div class="shead"><span class="num">02</span><h2>Tech Arsenal</h2><span class="rule"></span></div>

  <div class="subhead">Frontend</div>
  <div class="chips">
    <img src="https://img.shields.io/badge/React-0a0a0a?style=for-the-badge&amp;logo=react&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/Next.js-0a0a0a?style=for-the-badge&amp;logo=next.js&amp;logoColor=white">
    <img src="https://img.shields.io/badge/Flutter-0a0a0a?style=for-the-badge&amp;logo=flutter&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/TypeScript-0a0a0a?style=for-the-badge&amp;logo=typescript&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/Tailwind-0a0a0a?style=for-the-badge&amp;logo=tailwind-css&amp;logoColor=4f8dff">
  </div>

  <div class="subhead">Backend &amp; Systems</div>
  <div class="chips">
    <img src="https://img.shields.io/badge/Java-0a0a0a?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white">
    <img src="https://img.shields.io/badge/Spring_Boot-0a0a0a?style=for-the-badge&amp;logo=springboot&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/Apache_Kafka-0a0a0a?style=for-the-badge&amp;logo=apachekafka&amp;logoColor=white">
    <img src="https://img.shields.io/badge/Redis-0a0a0a?style=for-the-badge&amp;logo=redis&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/PostgreSQL-0a0a0a?style=for-the-badge&amp;logo=postgresql&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/Node.js-0a0a0a?style=for-the-badge&amp;logo=node.js&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/FastAPI-0a0a0a?style=for-the-badge&amp;logo=fastapi&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/MongoDB-0a0a0a?style=for-the-badge&amp;logo=mongodb&amp;logoColor=4f8dff">
  </div>

  <div class="subhead">AI &amp; Machine Learning</div>
  <div class="chips">
    <img src="https://img.shields.io/badge/TensorFlow-0a0a0a?style=for-the-badge&amp;logo=tensorflow&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/PyTorch-0a0a0a?style=for-the-badge&amp;logo=pytorch&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/OpenCV-0a0a0a?style=for-the-badge&amp;logo=opencv&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/scikit--learn-0a0a0a?style=for-the-badge&amp;logo=scikit-learn&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/Pandas-0a0a0a?style=for-the-badge&amp;logo=pandas&amp;logoColor=4f8dff">
  </div>

  <div class="subhead">Blockchain &amp; Web3</div>
  <div class="chips">
    <img src="https://img.shields.io/badge/Solidity-0a0a0a?style=for-the-badge&amp;logo=solidity&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/web3.js-0a0a0a?style=for-the-badge&amp;logo=web3.js&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/Ethereum-0a0a0a?style=for-the-badge&amp;logo=ethereum&amp;logoColor=4f8dff">
  </div>

  <div class="subhead">DevOps &amp; Tools</div>
  <div class="chips">
    <img src="https://img.shields.io/badge/Git-0a0a0a?style=for-the-badge&amp;logo=git&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/Docker-0a0a0a?style=for-the-badge&amp;logo=docker&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/AWS-0a0a0a?style=for-the-badge&amp;logo=amazon-aws&amp;logoColor=4f8dff">
    <img src="https://img.shields.io/badge/Vercel-0a0a0a?style=for-the-badge&amp;logo=vercel&amp;logoColor=white">
  </div>

  <div class="skillicons">
    <img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,python,tensorflow,solidity,mongodb,flutter,fastapi,docker,aws,git&amp;perline=6" alt="Skills">
  </div>
</section>

<!-- PROJECTS -->
<section class="wrap">
  <div class="shead"><span class="num">03</span><h2>Featured Projects</h2><span class="rule"></span></div>
  <div class="proj-grid">
    <article class="card proj">
      <div class="thumb" style="display:flex;flex-direction:column;justify-content:center;padding:0 22px;background:linear-gradient(135deg,var(--surface-2),var(--surface))">
        <div style="font-family:var(--mono);font-size:12px;color:var(--accent-bright)">~/mediconnect</div>
        <div style="font-family:var(--mono);font-size:11px;line-height:1.7;color:var(--mute);margin-top:8px">
          <span style="color:var(--dim)">@RestController</span><br>
          class AppointmentApi {<br>
          &nbsp;&nbsp;<span style="color:var(--accent)">@Version</span> // optimistic lock<br>
          }
        </div>
      </div>
      <div class="body">
        <h3>⚙️ MediConnect</h3>
        <span class="tag">◆ Featured · Java 17 backend</span>
        <p>Production healthcare API — Spring Boot 3.x, JWT + RBAC, thread-safe scheduling via optimistic locking (@Version) to kill race conditions under concurrency.</p>
        <div class="stack">Java 17 · Spring Boot · PostgreSQL · JWT</div>
        <div class="links"><a href="https://github.com/rv1304/mediConnect"><img src="https://img.shields.io/badge/Code-GitHub-0a0a0a?style=flat-square&amp;logo=github&amp;logoColor=4f8dff"></a></div>
      </div>
    </article>

    <article class="card proj">
      <div class="thumb"><img src="https://raghavashisht13.vercel.app/images/joget.png" alt="SafeCampus AI"></div>
      <div class="body">
        <h3>🛡️ SafeCampus AI</h3>
        <span class="tag">◆ 2nd Runner-Up · Joget Codeless 2024</span>
        <p>Real-time violence detection with <code>YOLOv8</code>, automated evidence logging &amp; alerts. Enhanced safety for 1000+ students.</p>
        <div class="stack">FastAPI · OpenCV · YOLOv8 · Python</div>
        <div class="links"><img src="https://img.shields.io/badge/Demo-Watch-4f8dff?style=flat-square&amp;labelColor=0a0a0a"></div>
      </div>
    </article>

    <article class="card proj">
      <div class="thumb"><img src="https://raghavashisht13.vercel.app/images/hospintel-screenshot.png" alt="HospIntel"></div>
      <div class="body">
        <h3>🏥 HospIntel</h3>
        <span class="tag">Privacy-preserving healthcare AI</span>
        <p>Hospital AI collaboration platform — disease detection without data sharing, blockchain-secured, federated learning.</p>
        <div class="stack">FastAPI · TensorFlow · Blockchain</div>
        <div class="links"><a href="https://github.com/SaayraPoswal25/HackIndia-Spark-7-2025-Syntax-Squad"><img src="https://img.shields.io/badge/Code-GitHub-0a0a0a?style=flat-square&amp;logo=github&amp;logoColor=4f8dff"></a></div>
      </div>
    </article>

    <article class="card proj">
      <div class="thumb"><img src="https://raghavashisht13.vercel.app/images/eventx-screenshot.png" alt="EventX"></div>
      <div class="body">
        <h3>🎉 EventX</h3>
        <span class="tag">Blockchain event ecosystem</span>
        <p>Transparent college event registration, smart-contract sponsorships, decentralized management for 50+ colleges.</p>
        <div class="stack">React · Solidity · Node.js · Web3</div>
        <div class="links">
          <a href="https://uit-event-management-4.onrender.com"><img src="https://img.shields.io/badge/Live-Visit-4f8dff?style=flat-square&amp;labelColor=0a0a0a"></a>
          <a href="https://github.com/rv1304/uiet-event-management"><img src="https://img.shields.io/badge/Code-GitHub-0a0a0a?style=flat-square&amp;logo=github&amp;logoColor=4f8dff"></a>
        </div>
      </div>
    </article>

    <article class="card proj">
      <div class="thumb"><img src="https://raghavashisht13.vercel.app/images/n.jpeg" alt="NIRBHAYA"></div>
      <div class="body">
        <h3>📱 NIRBHAYA</h3>
        <span class="tag">Women's-safety mobile app</span>
        <p>Emergency alerts, voice-activated threat detection, real-time location sharing, AI danger recognition.</p>
        <div class="stack">React Native · Twilio · AI/ML</div>
        <div class="links"><img src="https://img.shields.io/badge/Demo-Watch-4f8dff?style=flat-square&amp;labelColor=0a0a0a"></div>
      </div>
    </article>

    <article class="card proj">
      <div class="thumb"><img src="https://raghavashisht13.vercel.app/images/sharma-associates-screenshot.png" alt="Sharma Associates"></div>
      <div class="body">
        <h3>🌐 Sharma Associates</h3>
        <span class="tag">Corporate website · freelance</span>
        <p>Complete corporate web solution — responsive design, modern UX, Next.js performance.</p>
        <div class="stack">Next.js · Tailwind · Vercel</div>
        <div class="links"><a href="https://www.sharmaassociates.org.in/"><img src="https://img.shields.io/badge/Live-Visit-4f8dff?style=flat-square&amp;labelColor=0a0a0a"></a></div>
      </div>
    </article>

    <article class="card proj">
      <div class="thumb"><img src="https://raghavashisht13.vercel.app/images/q.png" alt="Quiz for All"></div>
      <div class="body">
        <h3>🧠 Quiz for All</h3>
        <span class="tag">Interactive learning · 500+ students</span>
        <p>Turns PDF MCQs into engaging quizzes with instant feedback and progress analytics.</p>
        <div class="stack">React · Node.js · MongoDB</div>
        <div class="links"><a href="https://quiz-for-all.onrender.com"><img src="https://img.shields.io/badge/Live-Try-4f8dff?style=flat-square&amp;labelColor=0a0a0a"></a></div>
      </div>
    </article>
  </div>
</section>

<!-- ACHIEVEMENTS -->
<section class="wrap">
  <div class="shead"><span class="num">04</span><h2>Achievement Gallery</h2><span class="rule"></span></div>
  <div class="tbl-wrap">
    <table class="data">
      <thead><tr><th>Achievement</th><th>Year</th><th>Impact</th></tr></thead>
      <tbody>
        <tr><td><b>🥇 GDG Top 6</b></td><td>2024</td><td>Google Developer Group elite recognition</td></tr>
        <tr><td><b>👑 President, Bits 'N' Bytes</b></td><td>2025</td><td>Leading 80+ members · events end to end</td></tr>
        <tr><td><b>🚀 HackIndia 2025 Top 12</b></td><td>2025</td><td>National elite hackathon — top 0.5%</td></tr>
        <tr><td><b>🥉 Joget Codeless 2nd Runner-Up</b></td><td>2024</td><td>SafeCampus AI innovation</td></tr>
        <tr><td><b>⭐ HackIndia 2024 Top 24</b></td><td>2024</td><td>Elite performance — national level</td></tr>
        <tr><td><b>🌟 Tech Abhivyakti 2.0 Top 30</b></td><td>2024</td><td>Top 1.2% from 2500+ entries</td></tr>
        <tr><td><b>🔥 15+ Hackathons</b></td><td>2023–25</td><td>Multiple top-10 finishes</td></tr>
      </tbody>
    </table>
  </div>

  <div class="impact">
    <div class="card cell"><div class="n">730+</div><div class="l">LeetCode solved</div></div>
    <div class="card cell"><div class="n">15+</div><div class="l">Hackathons led</div></div>
    <div class="card cell"><div class="n">80+</div><div class="l">Members led</div></div>
    <div class="card cell"><div class="n">9.15</div><div class="l">CGPA · Chitkara</div></div>
  </div>
</section>

<!-- GITHUB ANALYTICS -->
<section class="wrap">
  <div class="shead"><span class="num">05</span><h2>GitHub Analytics</h2><span class="rule"></span></div>
  <div class="full-img center">
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=rv1304&amp;theme=react-dark&amp;bg_color=0D1117&amp;color=4f8dff&amp;line=4f8dff&amp;point=ffffff&amp;area=true&amp;hide_border=true&amp;custom_title=Contribution%20Activity" alt="Activity Graph" style="width:100%">
  </div>
  <div class="stats-row" style="margin-top:16px">
    <img class="full-img" src="https://github-readme-stats.vercel.app/api?username=rv1304&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true&amp;bg_color=0D1117&amp;title_color=4f8dff&amp;icon_color=4f8dff&amp;text_color=ffffff" alt="Stats">
    <img class="full-img" src="https://github-readme-streak-stats.herokuapp.com?user=rv1304&amp;theme=tokyonight&amp;hide_border=true&amp;background=0D1117&amp;stroke=4f8dff&amp;ring=4f8dff&amp;fire=4f8dff&amp;currStreakLabel=ffffff&amp;dates=ffffff" alt="Streak">
  </div>
  <div class="center" style="margin-top:16px">
    <img class="full-img" style="max-width:480px" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rv1304&amp;layout=compact&amp;theme=tokyonight&amp;hide_border=true&amp;bg_color=0D1117&amp;title_color=4f8dff&amp;text_color=ffffff" alt="Top Languages">
  </div>
  <div class="center" style="margin-top:16px">
    <a href="https://leetcode.com/u/raghavashisht13/"><img class="full-img" style="max-width:520px" src="https://leetcard.jacoblin.cool/raghavashisht13?theme=dark&amp;font=JetBrains%20Mono" alt="LeetCode"></a>
  </div>
</section>

<!-- CONNECT -->
<section class="wrap connect">
  <div class="shead"><span class="num">06</span><h2>Connect &amp; Collaborate</h2><span class="rule"></span></div>
  <p class="lead">Let's collaborate on groundbreaking projects — from AI innovations to blockchain solutions. Let's code the future.</p>
  <div class="badges">
    <a href="https://drive.google.com/file/d/1ww5Gl9K_DyGqjUMYGoCdwH92klDnqwjH/view?usp=drive_link"><img src="https://img.shields.io/badge/Resume-Download-4f8dff?style=for-the-badge&amp;logo=google-drive&amp;logoColor=white&amp;labelColor=0a0a0a"></a>
    <a href="https://www.linkedin.com/in/raghav-vashisht13/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0a0a0a?style=for-the-badge&amp;logo=linkedin&amp;logoColor=4f8dff"></a>
    <a href="https://github.com/rv1304"><img src="https://img.shields.io/badge/GitHub-Follow-0a0a0a?style=for-the-badge&amp;logo=github&amp;logoColor=white"></a>
    <a href="https://leetcode.com/u/raghavashisht13/"><img src="https://img.shields.io/badge/LeetCode-Solve-0a0a0a?style=for-the-badge&amp;logo=leetcode&amp;logoColor=4f8dff"></a>
  </div>
  <div class="collab">
    <div class="subhead center">Open for collaboration on</div>
    <ul>
      <li>🤖 AI/ML Projects</li>
      <li>⛓️ Blockchain &amp; Web3</li>
      <li>📱 Mobile Apps</li>
      <li>🌐 Full-Stack Web</li>
      <li>🚀 Startup Ventures</li>
    </ul>
  </div>
</section>

<!-- FOOTER -->
<footer class="wrap">
  <img style="max-width:640px;width:100%" src="https://readme-typing-svg.demolab.com?font=Orbitron&amp;size=18&amp;duration=3000&amp;pause=1000&amp;color=4F8DFF&amp;center=true&amp;vCenter=true&amp;width=640&amp;height=50&amp;lines=Thanks+for+exploring+my+universe!;Let's+build+amazing+things+together!;Innovation+never+stops+%E2%80%94+neither+do+I!" alt="Footer">
  <div class="snake">
    <img src="https://raw.githubusercontent.com/platane/snk/output/github-contribution-grid-snake-dark.svg" alt="Snake" style="width:100%;max-width:900px">
  </div>
  <div class="foot-note">© 2026 Raghav Vashisht · Chandigarh, India</div>
</footer>


</body></html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="CGF Institute & Skill Development - Learn practical computer and professional skills.">
  <meta name="theme-color" content="#071b3d">
  <title>CGF Institute & Skill Development</title>
  <style>
    :root{--navy:#071b3d;--blue:#123d78;--gold:#e6b84a;--light:#f4f7fc;--ink:#17243a}
    *{box-sizing:border-box;margin:0;padding:0}
    html{scroll-behavior:smooth}
    body{font-family:Arial,Helvetica,sans-serif;color:var(--ink);background:#fff;line-height:1.6}
    a{text-decoration:none;color:inherit}
    .top{background:var(--navy);color:#dce7f8;text-align:center;padding:8px 15px;font-size:13px}
    header{background:#fff;box-shadow:0 3px 18px #071b3d12;position:sticky;top:0;z-index:10}
    .nav{max-width:1120px;margin:auto;padding:14px 22px;display:flex;align-items:center;justify-content:space-between;gap:18px}
    .brand{display:flex;align-items:center;gap:11px;color:var(--navy);font-weight:800;font-size:18px;line-height:1.15}
    .logo{width:43px;height:43px;border-radius:12px;background:var(--navy);color:var(--gold);display:grid;place-items:center;font-weight:900;border:2px solid var(--gold)}
    .brand small{display:block;font-size:10px;letter-spacing:1.5px;color:#65748b;margin-top:4px}
    nav{display:flex;gap:22px;align-items:center;font-size:14px;font-weight:700}
    nav a:hover{color:#b3831d}
    .btn{display:inline-block;background:var(--gold);color:var(--navy);padding:11px 18px;border-radius:8px;font-weight:800}
    .hero{background:linear-gradient(115deg,#071b3d 0%,#123d78 70%,#1d5793 100%);color:white;padding:78px 22px}
    .hero-inner{max-width:1120px;margin:auto;display:grid;grid-template-columns:1.25fr .75fr;gap:40px;align-items:center}
    .eyebrow{color:var(--gold);font-weight:800;letter-spacing:2px;text-transform:uppercase;font-size:12px}
    h1{font-size:clamp(34px,5vw,56px);line-height:1.12;margin:15px 0}
    .hero p{color:#dce7f8;max-width:600px;margin-bottom:25px}
    .hero-card{background:#ffffff12;border:1px solid #ffffff35;border-radius:18px;padding:28px;text-align:center;backdrop-filter:blur(5px)}
    .hero-card .big{font-size:54px;color:var(--gold);font-weight:900}
    .hero-card h3{font-size:21px;margin:5px 0}
    .section{max-width:1120px;margin:auto;padding:65px 22px}
    .section-head{text-align:center;margin-bottom:32px}
    .section-head span{color:#b3831d;font-weight:800;font-size:12px;letter-spacing:2px;text-transform:uppercase}
    .section-head h2{font-size:32px;color:var(--navy);margin:7px 0}
    .section-head p{color:#68768a}
    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
    .course{border:1px solid #e5eaf2;border-radius:14px;padding:23px;background:white;box-shadow:0 8px 25px #071b3d08}
    .course .icon{font-size:27px}
    .course h3{color:var(--navy);margin:10px 0 5px}
    .course p{color:#68768a;font-size:14px}
    .about{background:var(--light)}
    .about-inner{max-width:1120px;margin:auto;padding:60px 22px;display:grid;grid-template-columns:1fr 1fr;gap:38px;align-items:center}
    .about h2{color:var(--navy);font-size:32px;margin:8px 0 14px}
    .about p{color:#5e6b7e}
    .points{margin-top:17px;display:grid;gap:9px;font-weight:700;color:var(--navy)}
    .points div:before{content:"✓";color:#b3831d;margin-right:10px}
    .about-box{background:var(--navy);color:white;padding:32px;border-radius:18px}
    .about-box strong{font-size:36px;color:var(--gold);display:block}
    .contact{background:var(--navy);color:white;text-align:center;padding:55px 22px}
    .contact h2{font-size:30px;margin-bottom:8px}
    .contact p{color:#dce7f8;margin-bottom:20px}
    footer{background:#041229;color:#aebbd0;text-align:center;padding:18px;font-size:13px}
    @media(max-width:760px){.nav{flex-wrap:wrap}.nav nav{order:3;width:100%;overflow:auto;gap:17px;padding:8px 0}.nav nav a{white-space:nowrap}.hero-inner,.about-inner{grid-template-columns:1fr}.hero{padding:55px 0}.grid{grid-template-columns:1fr 1fr}}
    @media(max-width:480px){.grid{grid-template-columns:1fr}.section{padding:48px 18px}.hero-card{padding:22px}}
  </style>
</head>
<body>
  <div class="top">Admissions & Skill Development • Learn Today, Lead Tomorrow</div>
  <header>
    <div class="nav">
      <a class="brand" href="#home"><span class="logo">CGF</span><span>CGF INSTITUTE<small>& SKILL DEVELOPMENT</small></span></a>
      <nav aria-label="Main navigation">
        <a href="#home">Home</a><a href="#courses">Courses</a><a href="#about">About</a><a href="#contact">Contact</a>
      </nav>
      <a class="btn" href="#contact">Enquiry</a>
    </div>
  </header>
  <main>
    <section class="hero" id="home">
      <div class="hero-inner">
        <div><div class="eyebrow">Welcome to CGF Institute</div>
          <h1>Build Skills.<br><span style="color:var(--gold)">Shape Your Future.</span></h1>
          <p>Learn practical computer and professional skills with a focus on confidence, knowledge and career growth.</p>
          <a class="btn" href="#courses">Explore Courses</a>
        </div>
        <div class="hero-card"><div class="big">CGF</div><h3>Learn • Practice • Grow</h3><p>Practical learning for a brighter future.</p></div>
      </div>
    </section>
    <section class="section" id="courses">
      <div class="section-head"><span>What we offer</span><h2>Popular Courses</h2><p>Build useful skills through structured learning.</p></div>
      <div class="grid">
        <article class="course"><div class="icon">💻</div><h3>Basic Computer</h3><p>Computer fundamentals, typing, files and everyday digital skills.</p></article>
        <article class="course"><div class="icon">📊</div><h3>ADCA</h3><p>Advanced computer applications and office productivity skills.</p></article>
        <article class="course"><div class="icon">📚</div><h3>DCA</h3><p>Foundational computer applications for study and work.</p></article>
        <article class="course"><div class="icon">🧾</div><h3>Tally Prime</h3><p>Accounting basics, company setup, vouchers and reports.</p></article>
        <article class="course"><div class="icon">🌐</div><h3>Web Designing</h3><p>Learn the basics of HTML, CSS and JavaScript.</p></article>
        <article class="course"><div class="icon">⌨️</div><h3>Typing</h3><p>Improve typing speed, accuracy and computer confidence.</p></article>
      </div>
    </section>
    <section class="about" id="about"><div class="about-inner">
      <div><div class="eyebrow">About our institute</div><h2>Practical Learning for Everyone</h2><p>CGF Institute & Skill Development aims to make learning accessible and useful. Our focus is on clear concepts, hands-on practice and skills that learners can use in real life.</p>
        <div class="points"><div>Beginner-friendly learning</div><div>Practical skill development</div><div>Career-focused course options</div></div>
      </div>
      <div class="about-box"><strong>Learn with confidence</strong><p>Start with the basics, practice regularly and keep growing your skills—one step at a time.</p></div>
    </div></section>
    <section class="contact" id="contact"><h2>Get in Touch</h2><p>Contact the institute for course details, admission information and enquiries.</p><a class="btn" href="mailto:YOUR-EMAIL@example.com">Email Us</a></section>
  </main>
  <footer>© <span id="year"></span> CGF Institute & Skill Development. All rights reserved.</footer>
  <script>document.getElementById('year').textContent=new Date().getFullYear();</script>
</body>
</html>

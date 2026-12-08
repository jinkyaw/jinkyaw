From 67ac494b0d2ad11157e232162c5370b3be556932 Mon Sep 17 00:00:00 2001
From: Claude <noreply@anthropic.com>
Date: Tue, 8 Dec 2026 23:36:47 +0530
Subject: [PATCH] Rewrite profile README and portfolio site for AI engineering
 roles

- New single-page portfolio: hero, scale stats, what I do, experience,
  honest "building next" roadmap, skills, contact; dark/light, responsive
- Profile README aligned with resume facts; no claims for unshipped work
- Drop boxicons/scrollreveal dependencies

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01HBUDoaDAu9P4q1oWoccsro
---
 README.md  |  82 +++++-----
 index.html | 463 +++++++++++++++++++++++++++++++----------------------
 2 files changed, 312 insertions(+), 233 deletions(-)

diff --git a/README.md b/README.md
index 698ac06..6eab621 100644
--- a/README.md
+++ b/README.md
@@ -1,59 +1,57 @@
-### 👋&nbsp;&nbsp;Hey!
+# Ajinkya Wankhade
 
-I'm **Ajinkya Wankhade**, 
+**Staff Software Engineer | AI Agents and MCP | Multi-Tenant AI Platforms**
+Pune, India · 13+ years building enterprise platforms · now focused on production AI
 
-**[Profile](https://jinkyaw.github.io/ajinkya.wankhade/)**
+[Portfolio](https://jinkyaw.github.io/ajinkya.wankhade/) · [LinkedIn](https://www.linkedin.com/in/ajinkya-wankhade90) · [Medium](https://medium.com/@ajinkyawankhade) · [Email](mailto:ajinkyawankhade90@gmail.com)
 
-Currently, I live in India and work at **[Pattern](https://pattern.com/mena/)**. 
+---
 
-<p align="left"> <img src="https://komarev.com/ghpvc/?username=jinkyaw&label=Profile%20views&color=0e75b6&style=flat" alt="jinkyaw" /> </p>
+## What I do
 
-- 🔭 I’m currently working on ReactJs, NodeJS.
+I work on the full path from agent to screen: the tools an agent can call, who it may call them for, how answers stream, and the interface people actually use.
 
-- 🌱 I’m currently learning Kubernetes, AWS.
+At **Pattern Technologies** I owned the Python **FastMCP** tool server behind a multi-tenant conversational AI platform.
 
-- 👯 I’m looking to collaborate on open source projects.
+| | |
+|---|---|
+| **10K+** users | **25+** tenants |
+| **100K+** agent queries per week | **4+** apps in the frontend monorepo |
 
-- 💬 Ask me about ReactJs, NodeJs and JavaScript in general.
+- **MCP tool server:** the central tool registry the agents call.
+- **Scoped access:** per-request sessions with caller-specific credentials, privilege checks, and organization- and partner-scoped access.
+- **Agent-to-UI path:** Hono and Vercel AI SDK, SSE streaming, an Express BFF and React Router, returning chart-ready payloads.
+- **Outcome:** internal teams and brands get sales, history and forecast answers in chat, replacing manual cross-checking between Excel and the app.
+- **Quality:** stub-provider support for offline agent evaluation.
+- **Leadership:** frontend conventions adopted by 20+ engineers; mentored 7+.
 
-- 📫 How to reach me: **ajinkyawankhade90@gmail.com**
+Earlier: invoicing, international payments and corporate card workflows for a European digital bank (Globant).
 
-- 😄 Pronouns: he/him
+## Building next (Dec 2026 – Apr 2027)
 
-📝&nbsp;&nbsp;**[Blog](https://medium.com/@ajinkyawankhade)**
+Each project ships with tests, an evaluation suite, an architecture decision record, a threat model and a README that states its known limits. Status is updated as work lands.
 
-My Blog is where I share knowledge in text (Just started out though ;)).
+| Project | What it is | Status |
+|---|---|---|
+| **SupportOps Copilot** | Cited, streamed answers over a knowledge base with human approval before actions. Hybrid retrieval with rank fusion, FastAPI, Postgres/pgvector, Next.js, evals in CI, OpenTelemetry. | In progress |
+| **LLM gateway (Go)** | OpenAI-compatible gateway with per-tenant keys, rate limits, budgets, usage ledger, circuit breaker; Kubernetes and a vLLM benchmark. Built to learn and show depth, not to compete with LiteLLM. | Planned |
+| **ModelGauge** | Eval and release-control tooling: versioned datasets, Recall@k / MRR / nDCG, bootstrap statistics, calibrated judge, CI gate. | Planned |
 
+## Stack
 
-<h3 align="left">Languages & Tools:</h3>
+![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
+![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
+![Node.js](https://img.shields.io/badge/Node.js-43853D?style=flat-square&logo=node.js&logoColor=white)
+![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
+![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
+![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
+![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
+![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
+![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=flat-square&logo=mongodb&logoColor=white)
 
-<p align="left">
+**AI:** MCP / FastMCP · tool calling · Vercel AI SDK · SSE streaming · agent evaluation
+**Learning now:** AWS · Kubernetes · Go · LLM serving
 
-<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank"> 
-<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="javascript" /> </a> 
- <a href="https://www.typescriptlang.org/" target="_blank"> <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="typescript" /> </a> 
-<a href="https://reactjs.org/" target="_blank"> <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="react" /> </a>
-<a href="https://redux.js.org" target="_blank"> <img src="https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white" alt="redux" /> </a>
-<a href="https://nextjs.org/" target="_blank"> <img src="https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="nextjs" /></a> 
-<a href="https://www.w3.org/html/" target="_blank"> <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="html5" /> </a>
-<a href="https://www.w3schools.com/css/" target="_blank"> <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="css3" /> </a>
-<a href="https://www.styled-components.com" target="_blank"> <img src="https://img.shields.io/badge/styled--components-DB7093?style=for-the-badge&logo=styled-components&logoColor=white" alt="styled-components" /></a>
-<a href="https://material-ui.org/" target="_blank"> <img src="https://img.shields.io/badge/Material--UI-0081CB?style=for-the-badge&logo=material-ui&logoColor=white" alt="material-ui" /></a>
-<a href="https://nodejs.org" target="_blank"> <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" alt="nodejs" /> </a>
-<a href="https://www.expressjs.com" target="_blank"> <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="expressjs" /> </a>
-<a href="https://www.mongodb.com/" target="_blank"> <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" alt="mongodb" /> </a>
-<a href="https://www.postgresql.org" target="_blank"> <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="postgresql" /> </a>
-<a href="https://jestjs.io" target="_blank"> <img src="https://img.shields.io/badge/jest-92414E?style=for-the-badge&logo=jest&logoColor=white" alt="jest" /> </a>
-<a href="https://git-scm.com/" target="_blank"> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="git" /> </a>
-<a href="https://npmjs.com/" target="_blank"> <img src="https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white" alt="npm" /> </a>
-<a href="https://heroku.com" target="_blank"> <img src="https://img.shields.io/badge/Heroku-430098?style=for-the-badge&logo=heroku&logoColor=white" alt="heroku" /> </a>
-<a href="https://postman.com" target="_blank"> <img src="https://img.shields.io/badge/postman-E95723?style=for-the-badge&logo=postman&logoColor=white" alt="postman" /> </a>
-<a href="https://code.visualstudio.com" target="_blank"> <img src="https://img.shields.io/badge/VS_Code-0078D4?style=for-the-badge&logo=visual%20studio%20code&logoColor=white" alt="postman" /> </a>
-<a href="https://www.linux.org/" target="_blank"> <img src="https://img.shields.io/badge/linux-E79A00?style=for-the-badge&logo=linux&logoColor=black" alt="linux" /> </a>
-</p>
-
-<h3>You can find and connect with Me on -</h3>
-<p>
-<p><a href="https://github.com/jinkyaw" target="_blank"><img alt="Github" src="https://img.shields.io/badge/GitHub-%2312100E.svg?&style=for-the-badge&logo=Github&logoColor=white" /></a> <a href="https://www.linkedin.com/in/ajinkya-wankhade-a424a26a/" target="_blank"><img alt="LinkedIn" src="https://img.shields.io/badge/linkedin-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>
-</p>
+## Open to
 
+Staff-level **AI Engineer**, **Forward Deployed Engineer** and **AI Platform** roles. Based in Pune. The fastest way to reach me is email: **ajinkyawankhade90@gmail.com**
diff --git a/index.html b/index.html
index 8e18567..7dd5330 100644
--- a/index.html
+++ b/index.html
@@ -1,191 +1,272 @@
-<!DOCTYPE html>
-<html lang="en">
-    <head>
-        <meta charset="UTF-8">
-        <meta name="viewport" content="width=device-width, initial-scale=1.0">
-
-        <link rel="stylesheet" href="assets/css/styles.css">
-
-        <!-- =====BOX ICONS===== -->
-        <link href='https://cdn.jsdelivr.net/npm/boxicons@2.0.5/css/boxicons.min.css' rel='stylesheet'>
-
-        <title>Ajinkya Wankhade's Profile</title>
-    </head>
-    <body>
-        <!--===== HEADER =====-->
-        <header class="l-header">
-            <nav class="nav bd-grid">
-                <div>
-                    <a href="#" class="nav__logo">Ajinkya</a>
-                </div>
-
-                <div class="nav__menu" id="nav-menu">
-                    <ul class="nav__list">
-                        <li class="nav__item"><a href="#home" class="nav__link active">Home</a></li>
-                        <li class="nav__item"><a href="#about" class="nav__link">About</a></li>
-                        <li class="nav__item"><a href="#skills" class="nav__link">Skills</a></li>
-                        <!-- <li class="nav__item"><a href="#work" class="nav__link">Work</a></li>
-                        <li class="nav__item"><a href="#contact" class="nav__link">Contact</a></li> -->
-                    </ul>
-                </div>
-
-                <div class="nav__toggle" id="nav-toggle">
-                    <i class='bx bx-menu'></i>
-                </div>
-            </nav>
-        </header>
-
-        <main class="l-main">
-            <!--===== HOME =====-->
-            <section class="home bd-grid" id="home">
-                <div class="home__data">
-                    <h1 class="home__title">Hi,<br>I'am <span class="home__title-color">Ajinkya</span></h1>
-                    <!-- <br>Working as a Software Engineer -->
-
-                    <a href="https://www.linkedin.com/in/ajinkya-wankhade-a424a26a" target="_blank" class="button">Contact</a>
-                </div>
-
-                <div class="home__social">
-                    <a href="https://www.linkedin.com/in/ajinkya-wankhade-a424a26a" target="_blank" class="home__social-icon"><i class='bx bxl-linkedin'></i></a>
-                    <a href="https://github.com/jinkyaw" target="_blank" class="home__social-icon"><i class='bx bxl-github' ></i></a>
-                    <a href="https://medium.com/@ajinkyawankhade" target="_blank" class="home__social-icon"><i class='bx bxl-medium' ></i></a>
-                </div>
-
-                <div class="home__img">    
-                    <img src="assets/img/ajpic.png" alt="">
-                </div>
-            </section>
-
-            <!--===== ABOUT =====-->
-            <section class="about section " id="about">
-                <h2 class="section-title">About</h2>
-
-                <div class="about__container bd-grid">
-                    <div class="about__img">
-                        <img src="assets/img/ajpic.png" alt="">
-                    </div>
-                    
-                    <div>
-                        <h2 class="about__subtitle">I am Ajinkya Wankhade</h2>
-                        <p class="about__text">I'm a software engineer from India, currently specialising in development of SPAs with React.js, REST APIs in Node.js, and other web technologies.</p>           
-                    </div>                                   
-                </div>
-            </section>
-
-            <!--===== SKILLS =====-->
-            <section class="skills section" id="skills">
-                <h2 class="section-title">Skills</h2>
-
-                <div class="skills__container bd-grid">          
-                    <div>
-                        <h2 class="skills__subtitle">Profesional Skills</h2>
-                        <p class="skills__text">I've over 7+ years of IT experience involves analysis, design, development and implementation of standalone software and web applications for multiple database platforms.</p>
-                        <div class="skills__data">
-                            <div class="skills__names">
-                                <i class='bx bxl-react skills__icon'></i>
-                                <span class="skills__name">ReactJs</span>
-                            </div>
-                            <div class="skills__bar skills__html">
-
-                            </div>
-                        </div>
-                        <div class="skills__data">
-                            <div class="skills__names">
-                                <i class='bx bxl-javascript skills__icon'></i>
-                                <span class="skills__name">Javascript</span>
-                            </div>
-                            <div class="skills__bar skills__css">
-                                
-                            </div>
-                        </div>
-                        <div class="skills__data">
-                            <div class="skills__names">
-                                <i class='bx bxl-nodejs skills__icon' ></i>
-                                <span class="skills__name">NodeJs</span>
-                            </div>
-                            <div class="skills__bar skills__js">
-                                
-                            </div>
-                        </div>
-                        <div class="skills__data">
-                            <div class="skills__names">
-                                <i class='bx bxs-data skills__icon'></i>
-                                <span class="skills__name">Database (Mysql, MongoDB, Postgres)</span>
-                            </div>
-                            <div class="skills__bar skills__js">
-                                
-                            </div>
-                        </div>
-                    </div>
-                    
-                    <div>              
-                        <img src="assets/img/work3.jpg" alt="" class="skills__img">
-                    </div>
-                </div>
-            </section>
-
-            <!--===== WORK =====-->
-            <!-- <section class="work section" id="work">
-                <h2 class="section-title">Work</h2>
-
-                <div class="work__container bd-grid">
-                    <div class="work__img">
-                        <img src="assets/img/work1.jpg" alt="">
-                    </div>
-                    <div class="work__img">
-                        <img src="assets/img/work2.jpg" alt="">
-                    </div>
-                    <div class="work__img">
-                        <img src="assets/img/work3.jpg" alt="">
-                    </div>
-                    <div class="work__img">
-                        <img src="assets/img/work4.jpg" alt="">
-                    </div>
-                    <div class="work__img">
-                        <img src="assets/img/work5.jpg" alt="">
-                    </div>
-                    <div class="work__img">
-                        <img src="assets/img/work6.jpg" alt="">
-                    </div>
-                </div>
-            </section> -->
-
-            <!--===== CONTACT =====-->
-            <!-- <section class="contact section" id="contact">
-                <h2 class="section-title">Contact</h2>
-
-                <div class="contact__container bd-grid">
-                    <form action="" class="contact__form">
-                        <input type="text" placeholder="Name" class="contact__input">
-                        <input type="mail" placeholder="Email" class="contact__input">
-                        <textarea name="" id="" cols="0" rows="10" class="contact__input"></textarea>
-                        <input type="button" value="Enviar" class="contact__button button">
-                    </form>
-                </div>
-            </section>
-        </main> -->
-
-        <!--===== FOOTER =====-->
-        <footer class="footer">
-            <p class="footer__title">Ajinkya Wankhade</p>
-            <div class="footer__social">
-                <!-- <a href="#" class="footer__icon"><i class='bx bxl-facebook' ></i></a>
-                <a href="#" class="footer__icon"><i class='bx bxl-instagram' ></i></a>
-                <a href="#" class="footer__icon"><i class='bx bxl-twitter' ></i></a> -->
-
-                
-                <a href="https://www.linkedin.com/in/ajinkya-wankhade-a424a26a" target="_blank" class="footer__icon"><i class='bx bxl-linkedin'></i></a>
-                <a href="https://github.com/jinkyaw" target="_blank" class="footer__icon"><i class='bx bxl-github' ></i></a>
-                <a href="https://medium.com/@ajinkyawankhade" target="_blank" class="footer__icon"><i class='bx bxl-medium' ></i></a>
-            </div>
-            <p>&#169; <script>document.write(new Date().getFullYear())</script> copyright all right reserved</p>
-        </footer>
-
-
-        <!--===== SCROLL REVEAL =====-->
-        <script src="https://unpkg.com/scrollreveal"></script>
-
-        <!--===== MAIN JS =====-->
-        <script src="assets/js/main.js"></script>
-    </body>
-</html>
\ No newline at end of file
+<!DOCTYPE html>
+<html lang="en">
+<head>
+<meta charset="UTF-8">
+<meta name="viewport" content="width=device-width, initial-scale=1.0">
+<title>Ajinkya Wankhade | Staff Software Engineer, AI Agents and MCP</title>
+<meta name="description" content="Staff Software Engineer with 13+ years of experience. Builds production AI agents, MCP tool servers and multi-tenant AI platforms. Based in Pune, India.">
+<meta property="og:title" content="Ajinkya Wankhade | Staff Software Engineer, AI Agents and MCP">
+<meta property="og:description" content="Production AI agents, MCP tool servers and multi-tenant AI platforms. 13+ years building enterprise software.">
+<meta property="og:type" content="website">
+<meta property="og:image" content="assets/img/ajpic.png">
+<meta name="theme-color" content="#0b1220">
+<link rel="preconnect" href="https://fonts.googleapis.com">
+<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
+<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
+<style>
+:root{
+  --bg:#f7f8fb; --surface:#ffffff; --text:#0f172a; --muted:#52607a; --line:#e3e8f0;
+  --accent:#3b5bfd; --accent-soft:#e8edff; --ok:#0f9d6b;
+  --shadow:0 1px 2px rgba(15,23,42,.05),0 8px 24px rgba(15,23,42,.06);
+}
+@media (prefers-color-scheme: dark){
+  :root{
+    --bg:#0b1220; --surface:#111a2e; --text:#e8edf7; --muted:#9aa8c2; --line:#1f2b45;
+    --accent:#7c93ff; --accent-soft:#18224a; --ok:#35d39a;
+    --shadow:0 1px 2px rgba(0,0,0,.3),0 8px 24px rgba(0,0,0,.25);
+  }
+}
+*{box-sizing:border-box;margin:0;padding:0}
+html{scroll-behavior:smooth}
+body{font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,sans-serif;background:var(--bg);color:var(--text);line-height:1.65;-webkit-font-smoothing:antialiased}
+a{color:var(--accent);text-decoration:none}
+a:hover{text-decoration:underline}
+.wrap{max-width:1040px;margin:0 auto;padding:0 20px}
+.mono{font-family:"JetBrains Mono",ui-monospace,monospace}
+
+/* nav */
+header{position:sticky;top:0;z-index:10;background:color-mix(in srgb,var(--bg) 85%,transparent);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
+nav{display:flex;align-items:center;justify-content:space-between;height:60px}
+.logo{font-weight:800;color:var(--text);letter-spacing:-.02em}
+nav ul{display:flex;gap:22px;list-style:none}
+nav ul a{color:var(--muted);font-size:.92rem;font-weight:500}
+nav ul a:hover{color:var(--text);text-decoration:none}
+@media(max-width:640px){nav ul{gap:14px}nav ul li:nth-child(n+4){display:none}}
+
+/* hero */
+.hero{padding:72px 0 56px;display:grid;grid-template-columns:1.5fr 1fr;gap:48px;align-items:center}
+@media(max-width:820px){.hero{grid-template-columns:1fr;padding-top:40px}.hero-photo{order:-1;max-width:220px}}
+.status{display:inline-flex;align-items:center;gap:8px;font-size:.82rem;font-weight:600;color:var(--ok);background:color-mix(in srgb,var(--ok) 12%,transparent);padding:6px 12px;border-radius:999px;margin-bottom:20px}
+.status::before{content:"";width:8px;height:8px;border-radius:50%;background:var(--ok)}
+h1{font-size:clamp(2.2rem,5.5vw,3.6rem);line-height:1.08;letter-spacing:-.035em;font-weight:800}
+h1 span{color:var(--accent)}
+.lead{margin-top:18px;font-size:1.15rem;color:var(--muted);max-width:560px}
+.cta{display:flex;flex-wrap:wrap;gap:12px;margin-top:28px}
+.btn{display:inline-flex;align-items:center;gap:8px;padding:11px 20px;border-radius:10px;font-weight:600;font-size:.95rem;border:1px solid var(--line);color:var(--text);background:var(--surface)}
+.btn:hover{text-decoration:none;border-color:var(--accent)}
+.btn.primary{background:var(--accent);border-color:var(--accent);color:#fff}
+.meta{margin-top:22px;font-size:.88rem;color:var(--muted)}
+.hero-photo img{width:100%;aspect-ratio:4/5;object-fit:cover;object-position:50% 20%;border-radius:22px;box-shadow:var(--shadow);border:1px solid var(--line)}
+
+/* stats */
+.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-bottom:24px}
+@media(max-width:760px){.stats{grid-template-columns:repeat(2,1fr)}}
+.stat{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:18px 20px;box-shadow:var(--shadow)}
+.stat b{display:block;font-size:1.8rem;letter-spacing:-.03em;font-weight:800}
+.stat span{font-size:.85rem;color:var(--muted)}
+
+/* sections */
+section{padding:56px 0}
+.eyebrow{font-size:.78rem;letter-spacing:.14em;text-transform:uppercase;color:var(--accent);font-weight:700;margin-bottom:10px}
+h2{font-size:1.9rem;letter-spacing:-.025em;line-height:1.2;margin-bottom:10px}
+.sub{color:var(--muted);max-width:640px;margin-bottom:28px}
+.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(290px,1fr));gap:18px}
+.g2{grid-template-columns:repeat(auto-fit,minmax(380px,1fr))}
+@media(max-width:480px){.g2{grid-template-columns:1fr}}
+.card{background:var(--surface);border:1px solid var(--line);border-radius:16px;padding:24px;box-shadow:var(--shadow)}
+.card h3{font-size:1.1rem;margin-bottom:8px;letter-spacing:-.01em}
+.card p{color:var(--muted);font-size:.95rem}
+.card ul{margin:10px 0 0 18px;color:var(--muted);font-size:.93rem}
+.card li{margin-bottom:5px}
+.tag{display:inline-block;font-size:.72rem;font-weight:600;padding:3px 9px;border-radius:999px;background:var(--accent-soft);color:var(--accent);margin:0 6px 6px 0}
+.tag.soon{background:color-mix(in srgb,#f59e0b 16%,transparent);color:#b7791f}
+@media(prefers-color-scheme:dark){.tag.soon{color:#fbbf24}}
+
+/* timeline */
+.tl{border-left:2px solid var(--line);margin-left:6px;padding-left:26px}
+.job{position:relative;margin-bottom:34px}
+.job::before{content:"";position:absolute;left:-34px;top:7px;width:14px;height:14px;border-radius:50%;background:var(--accent);border:3px solid var(--bg)}
+.job h3{font-size:1.1rem}
+.job .when{font-size:.85rem;color:var(--muted);margin:2px 0 10px}
+.job ul{margin-left:18px;color:var(--muted);font-size:.95rem}
+.job li{margin-bottom:6px}
+.job li b{color:var(--text);font-weight:600}
+
+/* skills */
+.skillrow{display:grid;grid-template-columns:150px 1fr;gap:10px 18px;padding:14px 0;border-bottom:1px solid var(--line)}
+.skillrow:last-child{border-bottom:0}
+.skillrow h4{font-size:.9rem;color:var(--muted);font-weight:600}
+.skillrow div span{display:inline-block;margin:0 8px 6px 0;font-size:.9rem;padding:3px 11px;border:1px solid var(--line);border-radius:8px;background:var(--bg)}
+@media(max-width:560px){.skillrow{grid-template-columns:1fr}}
+
+.roadmap{counter-reset:r}
+.roadmap .card{position:relative}
+footer{padding:44px 0 60px;border-top:1px solid var(--line);text-align:center;color:var(--muted);font-size:.9rem}
+footer .links{display:flex;justify-content:center;gap:22px;margin-bottom:12px;flex-wrap:wrap}
+@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
+</style>
+</head>
+<body>
+
+<header>
+  <div class="wrap">
+    <nav aria-label="Primary">
+      <a class="logo" href="#top">Ajinkya Wankhade</a>
+      <ul>
+        <li><a href="#work">Work</a></li>
+        <li><a href="#experience">Experience</a></li>
+        <li><a href="#building">Building</a></li>
+        <li><a href="#skills">Skills</a></li>
+        <li><a href="#contact">Contact</a></li>
+      </ul>
+    </nav>
+  </div>
+</header>
+
+<main id="top">
+  <div class="wrap">
+
+    <div class="hero">
+      <div>
+        <div class="status">Open to Staff-level AI roles</div>
+        <h1>I build production <span>AI agents</span> and the platforms they run on.</h1>
+        <p class="lead">Staff Software Engineer with 13+ years across enterprise platforms. Currently focused on MCP tool servers, agent-to-UI streaming, and multi-tenant access control for conversational AI.</p>
+        <div class="cta">
+          <a class="btn primary" href="mailto:ajinkyawankhade90@gmail.com">Get in touch</a>
+          <a class="btn" href="https://www.linkedin.com/in/ajinkya-wankhade90" target="_blank" rel="noopener">LinkedIn</a>
+          <a class="btn" href="https://github.com/jinkyaw" target="_blank" rel="noopener">GitHub</a>
+        </div>
+        <p class="meta">Pune, India &nbsp;·&nbsp; AI Engineer, Forward Deployed Engineer, AI Platform Engineer</p>
+      </div>
+      <div class="hero-photo">
+        <img src="assets/img/ajpic.png" alt="Portrait of Ajinkya Wankhade">
+      </div>
+    </div>
+
+    <div class="stats" aria-label="Platform scale at Pattern Technologies">
+      <div class="stat"><b>10K+</b><span>users on the AI platform</span></div>
+      <div class="stat"><b>25+</b><span>tenants served</span></div>
+      <div class="stat"><b>100K+</b><span>agent queries per week</span></div>
+      <div class="stat"><b>13+</b><span>years of engineering</span></div>
+    </div>
+
+    <section id="work">
+      <div class="eyebrow">What I do</div>
+      <h2>The full path from agent to screen</h2>
+      <p class="sub">Most AI demos stop at the model call. The hard parts are the tools, the permissions, the streaming and the interface people actually use.</p>
+      <div class="grid g2">
+        <div class="card">
+          <h3>MCP tool servers</h3>
+          <p>Owned the Python FastMCP server that acts as the central tool registry for a multi-tenant conversational AI platform.</p>
+        </div>
+        <div class="card">
+          <h3>Scoped access for agents</h3>
+          <p>Per-request sessions with caller-specific credentials, privilege checks, and organization- and partner-scoped access, so each tenant sees only its own data.</p>
+        </div>
+        <div class="card">
+          <h3>Agent-to-UI streaming</h3>
+          <p>Hono and Vercel AI SDK with SSE, an Express BFF and React Router, returning chart-ready payloads instead of walls of text.</p>
+        </div>
+        <div class="card">
+          <h3>Offline evaluation</h3>
+          <p>Stub-provider support so agents can be built and evaluated offline, plus a contribution to the platform's token-budget controls.</p>
+        </div>
+      </div>
+    </section>
+
+    <section id="experience">
+      <div class="eyebrow">Experience</div>
+      <h2>Where I have worked</h2>
+      <div class="tl" style="margin-top:24px">
+        <div class="job">
+          <h3>Staff Software Engineer, Pattern Technologies</h3>
+          <div class="when">Pune &nbsp;·&nbsp; Mar 2021 – Dec 2026</div>
+          <ul>
+            <li><b>Conversational AI platform:</b> multi-tenant, in production, serving 10K+ users across 25+ tenants and 100K+ agent queries a week.</li>
+            <li><b>Excel replaced by chat:</b> internal teams and brands get sales, history and forecast answers in conversation instead of cross-checking Excel against the app.</li>
+            <li><b>Frontend architecture:</b> pnpm monorepo of 4+ apps; conventions adopted by 20+ engineers; mentored 7+.</li>
+          </ul>
+        </div>
+        <div class="job">
+          <h3>Senior Software Engineer, Globant</h3>
+          <div class="when">Pune &nbsp;·&nbsp; Oct 2017 – Mar 2021</div>
+          <ul>
+            <li>Built invoicing, international payments and corporate card workflows for a European digital bank.</li>
+            <li>Delivered platforms for up to ~10K users, a cloud console frontend, and performance improvements.</li>
+          </ul>
+        </div>
+        <div class="job">
+          <h3>Earlier roles</h3>
+          <div class="when">Full-stack and frontend engineering</div>
+          <ul>
+            <li>React, TypeScript, Node.js and Python/Django products. MCA and BCA.</li>
+          </ul>
+        </div>
+      </div>
+    </section>
+
+    <section id="building" class="roadmap">
+      <div class="eyebrow">Building in public</div>
+      <h2>What I am building next</h2>
+      <p class="sub">Dec 2026 to Apr 2027. Each project ships with tests, an evaluation suite, an architecture decision record and a README that states its known limits. Status below is updated as they land.</p>
+      <div class="grid">
+        <div class="card">
+          <span class="tag soon">In progress</span>
+          <h3>SupportOps Copilot</h3>
+          <p>Cited, streamed answers over a company's knowledge base, with a human-approval step before any action.</p>
+          <ul><li>Hybrid retrieval (BM25 + vectors, rank fusion)</li><li>FastAPI, Postgres/pgvector, Next.js</li><li>Evals in CI, OpenTelemetry</li></ul>
+        </div>
+        <div class="card">
+          <span class="tag soon">Planned</span>
+          <h3>LLM gateway in Go</h3>
+          <p>OpenAI-compatible gateway with per-tenant keys, rate limits, budgets and a usage ledger. Built to learn and to show depth, not to compete with LiteLLM.</p>
+          <ul><li>Streaming, retries, circuit breaker</li><li>Kubernetes, Helm, autoscaling</li><li>vLLM benchmark with a capacity model</li></ul>
+        </div>
+        <div class="card">
+          <span class="tag soon">Planned</span>
+          <h3>ModelGauge</h3>
+          <p>Evaluation and release-control tooling: versioned datasets, retrieval metrics, bootstrap statistics and a CI gate that blocks regressions.</p>
+          <ul><li>Recall@k, MRR, nDCG</li><li>Calibrated LLM judge</li><li>LoRA comparison</li></ul>
+        </div>
+      </div>
+    </section>
+
+    <section id="skills">
+      <div class="eyebrow">Skills</div>
+      <h2>Tools I use</h2>
+      <div class="card" style="margin-top:22px;padding:8px 24px">
+        <div class="skillrow"><h4>AI and agents</h4><div><span>MCP / FastMCP</span><span>Tool calling</span><span>Vercel AI SDK</span><span>Agent evaluation</span><span>Streaming (SSE)</span></div></div>
+        <div class="skillrow"><h4>Languages</h4><div><span>TypeScript</span><span>JavaScript</span><span>Node.js</span><span>Python</span></div></div>
+        <div class="skillrow"><h4>Backend and data</h4><div><span>FastAPI</span><span>Hono</span><span>Express</span><span>Django</span><span>PostgreSQL</span><span>MongoDB</span><span>MySQL</span></div></div>
+        <div class="skillrow"><h4>Frontend</h4><div><span>React</span><span>Next.js</span><span>React Router</span><span>Redux</span><span>pnpm monorepos</span></div></div>
+        <div class="skillrow"><h4>Learning now</h4><div><span>AWS</span><span>Kubernetes</span><span>Go</span><span>LLM serving</span></div></div>
+      </div>
+    </section>
+
+    <section id="contact">
+      <div class="eyebrow">Contact</div>
+      <h2>Let us talk</h2>
+      <p class="sub">I am looking for Staff-level AI Engineer, Forward Deployed Engineer and AI Platform roles. The fastest way to reach me is email.</p>
+      <div class="cta">
+        <a class="btn primary" href="mailto:ajinkyawankhade90@gmail.com">ajinkyawankhade90@gmail.com</a>
+        <a class="btn" href="https://www.linkedin.com/in/ajinkya-wankhade90" target="_blank" rel="noopener">LinkedIn</a>
+        <a class="btn" href="https://medium.com/@ajinkyawankhade" target="_blank" rel="noopener">Writing</a>
+      </div>
+    </section>
+
+  </div>
+</main>
+
+<footer>
+  <div class="wrap">
+    <div class="links">
+      <a href="https://github.com/jinkyaw" target="_blank" rel="noopener">GitHub</a>
+      <a href="https://www.linkedin.com/in/ajinkya-wankhade90" target="_blank" rel="noopener">LinkedIn</a>
+      <a href="https://medium.com/@ajinkyawankhade" target="_blank" rel="noopener">Medium</a>
+    </div>
+    <p>Ajinkya Wankhade · Pune, India</p>
+  </div>
+</footer>
+
+</body>
+</html>
-- 
2.43.0

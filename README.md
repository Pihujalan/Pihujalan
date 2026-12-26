<img src="assets/banner.svg" width="100%" alt="Pihu Jalan. I build backends and AI tools that run on their own. A timeline of what I've built, from July 2025 to December 2026.">

I'm lazy in a very specific way: if I have to do something twice, I'd rather build the thing that does it for me. MailPilot started because LinkedIn wouldn't let me message recruiters. Pulse is what pulled me into backend work, and I came to code in the first place through video editing in school.

I'm in my final year of B.Tech CSE (AI & ML) at Manipal University Jaipur. Before this I was a backend intern at **Physics Wallah**, turning recorded lectures into written solutions, and at **VOPAIS**, where I owned sign-in, roles and multi-tenancy.

Looking for SDE, backend and AI roles from 2027 &nbsp;·&nbsp; [portfolio](https://pihujalan-portfolio.netlify.app) &nbsp;·&nbsp; [linkedin](https://www.linkedin.com/in/pihu-jalan-8334931b1/) &nbsp;·&nbsp; [resume](https://pihujalan-portfolio.netlify.app/Pihu-Jalan-Resume.pdf)

<br>

<a href="https://railsamay.vercel.app"><img src="https://railsamay.vercel.app/api/card" width="100%" alt="Live from RailSamay: the latest real train run and its delay"></a>
<p align="center"><sub>This card is drawn by RailSamay's own API from the latest real train run it has stored.</sub></p>

<a href="https://railsamay.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-railsamay-dark.svg"><img src="assets/card-railsamay.svg" width="100%" alt="railsamay"></picture></a>

Tells you why your train is late, station by station, using real Indian Railways running data. A station master's one tap updates every station after it.<br>
<a href="https://railsamay.vercel.app"><b>open the app</b></a> &nbsp;·&nbsp; <a href="https://github.com/Pihujalan/railsamay">code</a>

<a href="https://rollsafe-pihu-hhd3a3dsgda5ddba.centralindia-01.azurewebsites.net/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-rollsafe-dark.svg"><img src="assets/card-rollsafe.svg" width="100%" alt="rollsafe"></picture></a>

Tests a MongoDB schema change against real sample documents, forward and rollback, and tells you SAFE, WARN or BLOCK before you ship it.<br>
<a href="play/rollsafe/r1s0.md"><b>play it</b></a> &nbsp;·&nbsp; <a href="https://rollsafe-pihu-hhd3a3dsgda5ddba.centralindia-01.azurewebsites.net/">open the app</a> &nbsp;·&nbsp; <a href="https://github.com/Pihujalan/RollSafe">code</a>

<a href="play/rollsafe/r1s0.md"><img src="play/rollsafe/art/play.svg" width="100%" alt="Play: will this break prod? A schema change and two sample documents. You guess, and RollSafe gives the real verdict."></a>

<a href="https://github.com/Pihujalan/witness"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-witness-dark.svg"><img src="assets/card-witness.svg" width="100%" alt="witness"></picture></a>

A gateway between an AI agent and a payment API. The agent can ask to move money, but fixed rules decide, a human approves anything risky, and every decision goes into a hash-chained log.<br>
<a href="play/witness/r1s0.md"><b>play it</b></a> &nbsp;·&nbsp; <a href="https://github.com/Pihujalan/witness">code</a>

<a href="play/witness/r1s0.md"><img src="play/witness/art/play.svg" width="100%" alt="Play: you're the gatekeeper. An AI agent wants to move money. You decide, and Witness tells you if you were right."></a>

<a href="https://mailpilot-nu-three.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-mailpilot-dark.svg"><img src="assets/card-mailpilot.svg" width="100%" alt="mailpilot"></picture></a>

Writes cold emails with AI, sends them from your own Gmail, and follows up after 3 days only with people who haven't replied.<br>
<a href="https://mailpilot-nu-three.vercel.app"><b>open the app</b></a> &nbsp;·&nbsp; <a href="https://github.com/Pihujalan/mailpilot">code</a>

<a href="https://pulse-three-mocha.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-pulse-dark.svg"><img src="assets/card-pulse.svg" width="100%" alt="pulse"></picture></a>

Goal sheets, manager approvals and quarterly check-ins for teams moving off spreadsheets. Built solo for the AtomQuest hackathon.<br>
<a href="https://pulse-three-mocha.vercel.app"><b>open the app</b></a> &nbsp;·&nbsp; <a href="https://github.com/Pihujalan/pulse">code</a>

<a href="https://pypi.org/project/authforge/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-authforge-dark.svg"><img src="assets/card-authforge.svg" width="100%" alt="authforge"></picture></a>

A sign-in library for FastAPI apps, published on PyPI: rotating refresh tokens, MFA, roles and separate tenants. I used it for the sign-in at VOPAIS.<br>
<a href="https://pypi.org/project/authforge/"><b>pypi</b></a> &nbsp;·&nbsp; <a href="https://github.com/Pihujalan/AuthForge">code</a>

<br>

<details>
<summary><b>Design notes</b>: one decision from each project, and why I made it</summary>
<br>

**RailSamay.** NTES and IRCTC have no public API, so every delay comes from RailRadar's crowd-sourced GPS data and nothing is made up. The free plan gives 500 calls a month, so the app polls two trains once an hour and stops itself at 450.

**RollSafe.** Each check runs on a private Mongoose instance that never connects to a database. The worst thing a bad schema can do is get a wrong verdict, never change real data.

**Witness.** The model never gets the final say. It can only make a decision stricter: an ALLOW can become a HOLD or a BLOCK, but nothing it says can turn a HOLD back into an ALLOW.

**MailPilot.** After Google sign-in, the browser gets a one-time code, not the login token. That keeps the token out of the URL and the browser history.

**AuthForge.** Refresh tokens rotate in families. If an old one is ever used again, the whole family is revoked, because that usually means someone stole it.

**Pulse.** Approving a goal sheet locks it with a Django signal, so nobody can quietly edit a goal after the manager signs off.

</details>

**Also here:** [lecture-to-notes](https://github.com/Pihujalan/lecture-to-notes), a public rebuild of the lecture pipeline from my Physics Wallah internship, and [AutoML Analyst](https://github.com/Pihujalan/AutoML_Analyst), my first real project, built with a friend.

**What I work with:** Python, FastAPI, Django REST, Node and Express, Celery, PostgreSQL, MongoDB, Redis, React, Next.js, TypeScript, Docker, AWS EC2, Azure, Vercel.

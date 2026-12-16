<h1 align="center">Lucky Gangwar</h1>

<p align="center">
  <b>Java Backend Developer</b><br>
  Distributed gateways, real-time messaging, secure APIs.
</p>

<p align="center">
  <kbd>Java</kbd> <kbd>Spring Boot</kbd> <kbd>Spring Security</kbd> <kbd>Redis</kbd> <kbd>PostgreSQL</kbd> <kbd>Docker</kbd>
</p>

<p align="center">
  <a href="https://luckygangwar26.github.io/Luckygangwar_Resume_Updated.pdf"><kbd>&nbsp;<b>Download Resume (PDF)</b>&nbsp;</kbd></a>
  &nbsp;
  <a href="https://luckygangwar26.github.io"><kbd>&nbsp;Portfolio&nbsp;</kbd></a>
  &nbsp;
  <a href="mailto:luckygangwar600@gmail.com"><kbd>&nbsp;Email&nbsp;</kbd></a>
</p>

<p align="center">
  <a href="#about">About</a> &nbsp;·&nbsp;
  <a href="#technical-skills">Skills</a> &nbsp;·&nbsp;
  <a href="#featured-projects">Projects</a> &nbsp;·&nbsp;
  <a href="#project-review">Review</a> &nbsp;·&nbsp;
  <a href="#github-statistics">Stats</a> &nbsp;·&nbsp;
  <a href="#experience-and-education">Experience</a> &nbsp;·&nbsp;
  <a href="#download-my-resume">Resume</a> &nbsp;·&nbsp;
  <a href="#connect-with-me">Contact</a>
</p>

## About

Computer Science undergraduate focused on **Java backend development**. I build with Spring Boot, Spring Security (JWT), JPA/Hibernate, Redis, and MySQL/PostgreSQL.

<table width="100%">
  <tr><td width="26%"><b>Focus</b></td><td>Java backend development: Spring Boot, REST APIs, security and data persistence</td></tr>
  <tr><td><b>Studying</b></td><td>B.Tech in Computer Science and Engineering · Invertis University · expected 2028</td></tr>
  <tr><td><b>Next step</b></td><td>Java Backend Developer</td></tr>
  <tr><td><b>Long-term goal</b></td><td>Cloud Security Engineer</td></tr>
</table>

<br>

I care about backend work being correct first, then clean, then fast: clear API contracts, well-modelled data, and authentication and authorization designed in from the start. My two main projects are where I put that into practice: SentinelGate protects an API under load, and Lumora handles secure, real-time communication. Cloud security is where I want to take the same mindset over the long term.

### What I'm Currently Working On

- **Lumora**: building the real-time messaging platform toward a first release (JWT auth, STOMP WebSockets, WebRTC calls)
- **Backend security and reliability**: Spring Security and JWT, rate limiting, circuit breakers, metrics with Prometheus and Grafana
- **Cloud foundations**: building on my AWS Foundations and cyber job simulation coursework, with cloud security as the long-term goal
- **Problem solving**: steady practice on LeetCode and GeeksforGeeks

## Technical Skills

<table width="100%">
  <tr>
    <td width="26%"><b>Languages</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=java,py,js,c,html,css&amp;theme=dark" alt="Language icons" height="44"><br>
      Java · Python · JavaScript · C · SQL · HTML / CSS
    </td>
  </tr>
  <tr>
    <td><b>Backend &amp; Security</b><br><sub>primary focus</sub></td>
    <td>
      <img src="https://skillicons.dev/icons?i=spring,hibernate&amp;theme=dark" alt="Spring and Hibernate icons" height="44"><br>
      Spring Boot · Spring Cloud Gateway · Spring Security (JWT) · JPA / Hibernate · REST APIs · WebSocket (STOMP) · WebRTC · Resilience4j · Flyway
    </td>
  </tr>
  <tr>
    <td><b>Data &amp; Caching</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=postgres,mysql,redis&amp;theme=dark" alt="Database icons" height="44"><br>
      PostgreSQL · MySQL · Redis (Lua scripting) · Caffeine
    </td>
  </tr>
  <tr>
    <td><b>Testing &amp; Tooling</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=maven,git,github,docker,prometheus,grafana,postman,aws&amp;theme=dark" alt="Tooling icons" height="44"><br>
      JUnit · Mockito · Testcontainers · Maven · Git &amp; GitHub · Docker &amp; Docker Compose · Prometheus · Grafana · Postman · AWS (foundational)
    </td>
  </tr>
</table>

<br>

**Fundamentals:** data structures and algorithms, OOP, DBMS, computer networks.

## Featured Projects

<table width="100%">
  <tr>
    <td>
      <h3>SentinelGate</h3>
      <sub>Distributed API rate-limiting gateway</sub>
      <p><b>Problem.</b> An API has to stop one client from using more than its share, with limits that differ by tier, path and method, and keep serving traffic if the limiter's data store fails.</p>
      <p><b>What it does</b></p>
      <ul>
        <li>A Spring Cloud Gateway filter validates the <code>X-API-Key</code> header, applies the highest-priority matching rule and answers HTTP 429 with <code>Retry-After</code> when a limit is exceeded.</li>
        <li>Token bucket and sliding window strategies run as atomic Redis Lua scripts; rules are managed through an admin REST API.</li>
        <li>A Resilience4j circuit breaker fails open on Redis errors; Prometheus metrics feed a Grafana dashboard; the stack runs with Docker Compose.</li>
        <li>Tested with JUnit 5, Mockito and Testcontainers.</li>
      </ul>
      <p><kbd>Java 17</kbd> <kbd>Spring Boot</kbd> <kbd>Spring Cloud Gateway</kbd> <kbd>Redis + Lua</kbd> <kbd>PostgreSQL</kbd> <kbd>Caffeine</kbd> <kbd>Resilience4j</kbd> <kbd>Prometheus</kbd> <kbd>Grafana</kbd> <kbd>Docker</kbd></p>
      <p>
        <a href="https://luckygangwar26.github.io/#projects"><kbd>&nbsp;Source code &amp; live demo on my portfolio&nbsp;</kbd></a>
        &nbsp;
        <a href="mailto:luckygangwar600@gmail.com?subject=Project%20review%3A%20SentinelGate"><kbd>&nbsp;<b>Project Review</b>&nbsp;</kbd></a>
      </p>
    </td>
  </tr>
</table>

<br>

<table width="100%">
  <tr>
    <td>
      <h3>Lumora</h3>
      <sub>Real-time messaging platform · 2026 – present</sub>
      <p><b>Problem.</b> Chat needs live delivery, verified signup, and control over who can message you and what happens to your account.</p>
      <p><b>Status.</b> In development.</p>
      <p><b>What it does</b></p>
      <ul>
        <li>Private and group chat over STOMP WebSockets, with WebRTC voice and video calls for private chats.</li>
        <li>JWT access and refresh tokens, BCrypt password hashing and email OTP verification over SMTP.</li>
        <li>MySQL schema built through 16 Flyway migrations; 52 JUnit/Mockito test classes cover authentication, messaging, WebSocket and security rules.</li>
        <li>Request rate limiting, an owner-only admin dashboard and account deletion with a 7-day grace period.</li>
      </ul>
      <p><kbd>Java 21</kbd> <kbd>Spring Boot</kbd> <kbd>Spring Security</kbd> <kbd>JWT</kbd> <kbd>JPA</kbd> <kbd>MySQL</kbd> <kbd>Flyway</kbd> <kbd>WebSocket (STOMP)</kbd> <kbd>WebRTC</kbd> <kbd>JavaScript</kbd></p>
      <p>
        <a href="https://github.com/luckygangwar26/lumora"><kbd>&nbsp;Source code&nbsp;</kbd></a>
        &nbsp;
        <a href="https://github.com/luckygangwar26/lumora/issues/new?title=Project+review&amp;body=Reviewed%3A%0AWorks+well%3A%0ASuggestions%3A%0A"><kbd>&nbsp;<b>Project Review</b>&nbsp;</kbd></a>
      </p>
    </td>
  </tr>
</table>

<!--
  NOT PUBLISHED YET. Uncomment only if accurate, then fill in the same way as the cards above.
  Real-Time Public Transport Tracker. Problem: commuters don't know how long they will be waiting.
  A web app that tracks transit routes and vehicle coordinates live.
  Stack: JavaScript, Express.js, REST APIs, HTML/CSS.
-->

## Project Review

Every project above is open for inspection and feedback. If you're a recruiter, engineer or mentor, this is the quickest way to look under the hood:

<table width="100%">
  <tr>
    <td width="33%" valign="top"><b>1 · Inspect</b><br>Open the source and read the README and package structure: controllers, services, repositories.</td>
    <td width="33%" valign="top"><b>2 · Run</b><br>Follow the setup steps in the project README to run it locally.</td>
    <td width="33%" valign="top"><b>3 · Review</b><br>Tell me what you looked at, what works well, and what could improve.</td>
  </tr>
</table>

<br>

<table width="100%">
  <thead>
    <tr><th align="left">Project</th><th align="left">Inspect</th><th align="left">Give feedback</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><b>SentinelGate</b></td>
      <td><a href="https://luckygangwar26.github.io/#projects">Source link on my portfolio</a></td>
      <td><a href="mailto:luckygangwar600@gmail.com?subject=Project%20review%3A%20SentinelGate">Send a review by email</a></td>
    </tr>
    <tr>
      <td><b>Lumora</b></td>
      <td><a href="https://github.com/luckygangwar26/lumora/tree/HEAD">Browse the source</a></td>
      <td><a href="https://github.com/luckygangwar26/lumora/issues/new?title=Project+review&amp;body=Reviewed%3A%0AWorks+well%3A%0ASuggestions%3A%0A">Open a review issue</a></td>
    </tr>
  </tbody>
</table>

## GitHub Statistics

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=luckygangwar26&amp;show_icons=true&amp;title_color=F5A524&amp;text_color=C9D1D9&amp;icon_color=2DD4BF&amp;bg_color=0D1117&amp;border_color=30363D&amp;border_radius=10">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=luckygangwar26&amp;show_icons=true&amp;title_color=B45309&amp;text_color=24292F&amp;icon_color=0F766E&amp;bg_color=FFFFFF&amp;border_color=D0D7DE&amp;border_radius=10">
    <img alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=luckygangwar26&amp;show_icons=true&amp;title_color=B45309&amp;text_color=24292F&amp;icon_color=0F766E&amp;bg_color=FFFFFF&amp;border_color=D0D7DE&amp;border_radius=10" height="170">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=luckygangwar26&amp;layout=compact&amp;langs_count=6&amp;title_color=F5A524&amp;text_color=C9D1D9&amp;bg_color=0D1117&amp;border_color=30363D&amp;border_radius=10">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=luckygangwar26&amp;layout=compact&amp;langs_count=6&amp;title_color=B45309&amp;text_color=24292F&amp;bg_color=FFFFFF&amp;border_color=D0D7DE&amp;border_radius=10">
    <img alt="Most used languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=luckygangwar26&amp;layout=compact&amp;langs_count=6&amp;title_color=B45309&amp;text_color=24292F&amp;bg_color=FFFFFF&amp;border_color=D0D7DE&amp;border_radius=10" height="170">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=luckygangwar26&amp;background=0D1117&amp;border=30363D&amp;stroke=30363D&amp;ring=F5A524&amp;fire=F5A524&amp;currStreakNum=C9D1D9&amp;sideNums=C9D1D9&amp;currStreakLabel=F5A524&amp;sideLabels=8B949E&amp;dates=8B949E">
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=luckygangwar26&amp;background=FFFFFF&amp;border=D0D7DE&amp;stroke=D0D7DE&amp;ring=B45309&amp;fire=B45309&amp;currStreakNum=24292F&amp;sideNums=24292F&amp;currStreakLabel=B45309&amp;sideLabels=57606A&amp;dates=57606A">
    <img alt="GitHub contribution streak" src="https://streak-stats.demolab.com/?user=luckygangwar26&amp;background=FFFFFF&amp;border=D0D7DE&amp;stroke=D0D7DE&amp;ring=B45309&amp;fire=B45309&amp;currStreakNum=24292F&amp;sideNums=24292F&amp;currStreakLabel=B45309&amp;sideLabels=57606A&amp;dates=57606A" height="170">
  </picture>
</p>

## Coding Profiles

- **GitHub**: [github.com/luckygangwar26](https://github.com/luckygangwar26)
- **Portfolio**: [luckygangwar26.github.io](https://luckygangwar26.github.io)
- **Problem solving**: 45+ LeetCode and 40+ GeeksforGeeks problems solved (easy and medium)

<!-- When you have the profile URLs, link them here so the numbers above can be checked:
- **LeetCode**: https://leetcode.com/u/YOUR_USERNAME
- **GeeksforGeeks**: https://www.geeksforgeeks.org/user/YOUR_USERNAME
-->

## Experience and Education

<table width="100%">
  <thead>
    <tr><th align="left">When</th><th align="left">What</th><th align="left">Where</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Expected 2028</td>
      <td><b>B.Tech, Computer Science and Engineering</b></td>
      <td>Invertis University, Bareilly</td>
    </tr>
    <tr>
      <td>Jan – Mar 2026</td>
      <td><b>Java Full Stack Developer</b> (virtual internship)<br><sub>Built and tested REST APIs in Java over a 10-week program; debugged and fixed defects; completed with Grade O (Outstanding), as stated on the program certificate.</sub></td>
      <td>EduSkills, supported by AICTE (Ministry of Education)</td>
    </tr>
    <!--
      NOT PUBLISHED YET. These came from your draft but are not on your resume or portfolio. Uncomment only if accurate.
    <tr>
      <td>Jan – Mar 2026</td>
      <td><b>Software Engineering Intern</b></td>
      <td>Imagine Edgenuity</td>
    </tr>
    <tr>
      <td>Completed Mar 2026</td>
      <td><b>Java and Python Full-Stack Virtual Internships</b></td>
      <td>EduSkills Foundation</td>
    </tr>
    -->
  </tbody>
</table>

<br>

**Certifications**

- AWS Foundations: Getting Started with the AWS Cloud Essentials (AWS Training and Certification), Mar 2026
- Cyber Job Simulation (Deloitte, via Forage), Mar 2026
- Getting Started with Artificial Intelligence (IBM SkillsBuild), Feb 2026

## Download My Resume

<table align="center">
  <tr>
    <td align="center">
      <br>
      <h3><a href="https://luckygangwar26.github.io/Luckygangwar_Resume_Updated.pdf">Download Resume (PDF)</a></h3>
      <sub>Education, projects, skills and certifications. Opens in your browser, from where you can save a copy.</sub>
      <br><br>
    </td>
  </tr>
</table>

## Connect With Me

Questions, feedback on my projects, or opportunities: I'd like to hear from you.

<p>
  <a href="mailto:luckygangwar600@gmail.com"><kbd>&nbsp;Email: luckygangwar600@gmail.com&nbsp;</kbd></a>
  &nbsp;
  <a href="https://github.com/luckygangwar26"><kbd>&nbsp;GitHub&nbsp;</kbd></a>
  &nbsp;
  <a href="https://luckygangwar26.github.io"><kbd>&nbsp;Portfolio&nbsp;</kbd></a>
</p>

<!-- Add LinkedIn here once you have the URL:
<a href="YOUR_LINKEDIN_URL"><kbd>&nbsp;LinkedIn&nbsp;</kbd></a>
-->

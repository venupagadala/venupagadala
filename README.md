<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/terminal-dark.svg">
  <img alt="Terminal: whoami prints Venu Pagadala, senior AI full stack engineer, frontend focused. now.txt lists building the HD Supply storefront in Next.js and Go, bringing LLMs into the product with RAG recommendations and AI in the UI, and open to a senior AI full stack role." src="assets/terminal-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://venupagadala.github.io/Portfolio/"><img alt="Typing: Senior AI Full Stack Engineer. LLMs and RAG in real products. React and Next.js up front, Go behind it. Shipping commerce at HD Supply / Home Depot." src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=2800&pause=900&color=58A6FF&center=true&vCenter=true&width=640&lines=Senior+AI+Full+Stack+Engineer;LLMs+%2B+RAG+in+real+products;React+%2B+Next.js+up+front%2C+Go+behind+it;Shipping+commerce+at+HD+Supply+%2F+Home+Depot"></a>
</p>

<p align="center">
  <a href="https://venupagadala.github.io/Portfolio/"><img alt="Portfolio" src="https://img.shields.io/badge/portfolio-venupagadala.github.io-1f6feb?style=flat-square&logo=githubpages&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/venu-pagadala-77ab3a251/"><img alt="LinkedIn" src="https://img.shields.io/badge/linkedin-venu--pagadala-0a66c2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:venupagadala.ui@gmail.com"><img alt="Email" src="https://img.shields.io/badge/email-venupagadala.ui%40gmail.com-238636?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

<p align="center">
  <sub><code>cd</code> &nbsp;
  <a href="#about"><code>./about</code></a> ·
  <a href="#ai"><code>./ai</code></a> ·
  <a href="#impact"><code>./impact</code></a> ·
  <a href="#career"><code>./career</code></a> ·
  <a href="#tools"><code>./tools</code></a> ·
  <a href="#activity"><code>./activity</code></a></sub>
</p>

<a name="about"></a>
### `about.ts`

```ts
const venu = {
  role: "Senior AI Full Stack Engineer",           // frontend-focused
  currently: "HD Supply / Home Depot",             // B2B storefront: homepage, search, PLP, PDP
  previously: ["AT&T", "Essilor"],
  yearsShipping: 5,
  ai: ["LLM integration", "RAG", "streaming AI UI", "Claude agentic workflows"],
  frontend: ["React 19", "Next.js (App Router, RSC)", "TypeScript", "Angular"],
  backend: ["Go", "Node.js", "Java / Spring Boot (earlier roles)", "GraphQL"],
  data: ["PostgreSQL", "Redis", "MongoDB"],
  cloud: ["AWS", "Docker", "Kubernetes", "GitHub Actions"],
  openTo: "senior AI full stack / frontend roles",
} as const;
```

<a name="ai"></a>
### `ls ./ai`

<details open>
<summary><code>llm-in-the-ui/</code> &nbsp;<sub>LLM features in a production Next.js storefront</sub></summary>
<br />

Model responses streamed into React components, with loading, fallback and error states, so AI features feel like part of the page and not a bolt-on.

</details>

<details>
<summary><code>rag-recommendations/</code> &nbsp;<sub>LLM-powered content recommendations</sub></summary>
<br />

Retrieval-augmented generation over product and CMS content, so the homepage suggests content that is actually relevant to the shopper.

</details>

<details>
<summary><code>agentic-sdlc/</code> &nbsp;<sub>Claude skills my team uses every day</sub></summary>
<br />

Reusable Claude skills that run code reviews and raise pull requests from a developer's own machine, built with our architect and adopted across the team.

</details>

<a name="impact"></a>
### `git diff impact`

```diff
+ 12%           homepage add-to-cart rate      personalized recommendations · HD Supply
+ <150ms        API response times             Go + PostgreSQL + Redis · HD Supply
+ 9%            digital autopay enrollment     rebuilt payment flow · AT&T
- 58%           frontend bundle size           code splitting, SSR, lazy loading · AT&T
- 4.2s → 1.8s   time to interactive            same project · AT&T
- 30%           partner order entry time       redesigned flow · Essilor
```

<a name="career"></a>
### `git log --career`

<details open>
<summary><code>* 2025-08 (HEAD -> hd-supply)</code> &nbsp;<b>Senior Full Stack Engineer</b> · HD Supply / Home Depot</summary>
<br />

- LLM features in the Next.js storefront and RAG-backed content recommendations
- Go REST microservices for the move off legacy WebSphere Commerce, with PostgreSQL and Redis
- Homepage recommendations (Buy It Again) behind a 12% add-to-cart lift
- Headless Next.js + Optimizely CMS 12 homepage, HATEOAS header search
- ★ Star Award, Nov 2026

</details>

<details>
<summary><code>* 2024-08 (att)</code> &nbsp;<b>Software Engineer</b> · AT&T Services (contract)</summary>
<br />

- React/Next.js app for 50K+ daily users: account, billing and orders
- Node.js BFF with OAuth2/JWT, real-time status over WebSockets, 99.98% uptime
- Bundle down 58%, Time-to-Interactive 4.2s → 1.8s

</details>

<details>
<summary><code>* 2024 (tag: ms-cs)</code> &nbsp;<b>M.S. Computer Science</b> · Kennesaw State University</summary>
<br />

B.Tech in Computer Science Engineering, Lakireddy Balireddy College of Engineering, before that.

</details>

<details>
<summary><code>* 2020-06 (essilor)</code> &nbsp;<b>Frontend Developer</b> · Essilor Group</summary>
<br />

- Angular + React partner portals on Java Spring Boot services
- Partner order entry 30% faster; WCAG 2.1 AA component library in Storybook

</details>

<a name="tools"></a>
### `ls ./tools`

<table>
  <tr><td valign="top"><code>ai/</code></td><td>
    <img alt="LLM integration" title="LLM integration" src="https://img.shields.io/badge/LLM%20integration-161b22?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2EzNzFmNyIgZD0iTTEyIDEuNWwyLjQgNi42IDYuNiAyLjQtNi42IDIuNEwxMiAxOS41bC0yLjQtNi42TDMgMTAuNWw2LjYtMi40ek0xOSAxNWwxIDIuOCAyLjggMS0yLjggMUwxOSAyMi42bC0xLTIuOC0yLjgtMSAyLjgtMXoiLz48L3N2Zz4%3D">
    <img alt="RAG" title="RAG" src="https://img.shields.io/badge/RAG-161b22?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2EzNzFmNyIgZD0iTTEyIDEuNWwyLjQgNi42IDYuNiAyLjQtNi42IDIuNEwxMiAxOS41bC0yLjQtNi42TDMgMTAuNWw2LjYtMi40ek0xOSAxNWwxIDIuOCAyLjggMS0yLjggMUwxOSAyMi42bC0xLTIuOC0yLjgtMSAyLjgtMXoiLz48L3N2Zz4%3D">
    <img alt="Streaming AI UI" title="Streaming AI UI" src="https://img.shields.io/badge/Streaming%20AI%20UI-161b22?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2EzNzFmNyIgZD0iTTEyIDEuNWwyLjQgNi42IDYuNiAyLjQtNi42IDIuNEwxMiAxOS41bC0yLjQtNi42TDMgMTAuNWw2LjYtMi40ek0xOSAxNWwxIDIuOCAyLjggMS0yLjggMUwxOSAyMi42bC0xLTIuOC0yLjgtMSAyLjgtMXoiLz48L3N2Zz4%3D">
    <img alt="Claude" title="Claude" src="https://img.shields.io/badge/Claude-161b22?style=for-the-badge&logo=claude&logoColor=D97757">
    <img alt="GitHub Copilot" title="GitHub Copilot" src="https://img.shields.io/badge/GitHub%20Copilot-161b22?style=for-the-badge&logo=githubcopilot&logoColor=ffffff">
    <img alt="Cursor" title="Cursor" src="https://img.shields.io/badge/Cursor-161b22?style=for-the-badge&logo=cursor&logoColor=ffffff">
  </td></tr>
  <tr><td valign="top"><code>frontend/</code></td><td>
    <img alt="React" title="React" src="https://img.shields.io/badge/React-161b22?style=for-the-badge&logo=react&logoColor=61DAFB">
    <img alt="Next.js" title="Next.js" src="https://img.shields.io/badge/Next.js-161b22?style=for-the-badge&logo=nextdotjs&logoColor=ffffff">
    <img alt="TypeScript" title="TypeScript" src="https://img.shields.io/badge/TypeScript-161b22?style=for-the-badge&logo=typescript&logoColor=3178C6">
    <img alt="JavaScript" title="JavaScript" src="https://img.shields.io/badge/JavaScript-161b22?style=for-the-badge&logo=javascript&logoColor=F7DF1E">
    <img alt="Redux Toolkit" title="Redux Toolkit" src="https://img.shields.io/badge/Redux%20Toolkit-161b22?style=for-the-badge&logo=redux&logoColor=764ABC">
    <img alt="TanStack Query" title="TanStack Query" src="https://img.shields.io/badge/TanStack%20Query-161b22?style=for-the-badge&logo=reactquery&logoColor=FF4154">
    <img alt="Tailwind CSS" title="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-161b22?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4">
    <img alt="HTML5" title="HTML5" src="https://img.shields.io/badge/HTML5-161b22?style=for-the-badge&logo=html5&logoColor=E34F26">
    <img alt="CSS" title="CSS" src="https://img.shields.io/badge/CSS-161b22?style=for-the-badge&logo=css&logoColor=1572B6">
    <img alt="Angular" title="Angular" src="https://img.shields.io/badge/Angular-161b22?style=for-the-badge&logo=angular&logoColor=DD0031">
  </td></tr>
  <tr><td valign="top"><code>backend/</code></td><td>
    <img alt="Go" title="Go" src="https://img.shields.io/badge/Go-161b22?style=for-the-badge&logo=go&logoColor=00ADD8">
    <img alt="Node.js" title="Node.js" src="https://img.shields.io/badge/Node.js-161b22?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E">
    <img alt="Express" title="Express" src="https://img.shields.io/badge/Express-161b22?style=for-the-badge&logo=express&logoColor=ffffff">
    <img alt="Java" title="Java" src="https://img.shields.io/badge/Java-161b22?style=for-the-badge&logo=openjdk&logoColor=ffffff">
    <img alt="Spring Boot" title="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-161b22?style=for-the-badge&logo=springboot&logoColor=6DB33F">
    <img alt="GraphQL" title="GraphQL" src="https://img.shields.io/badge/GraphQL-161b22?style=for-the-badge&logo=graphql&logoColor=E10098">
    <img alt="REST · BFF" title="REST · BFF" src="https://img.shields.io/badge/REST%20%C2%B7%20BFF-161b22?style=for-the-badge">
    <img alt="OAuth2 / JWT" title="OAuth2 / JWT" src="https://img.shields.io/badge/OAuth2%20%2F%20JWT-161b22?style=for-the-badge">
  </td></tr>
  <tr><td valign="top"><code>data/</code></td><td>
    <img alt="PostgreSQL" title="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-161b22?style=for-the-badge&logo=postgresql&logoColor=4169E1">
    <img alt="Redis" title="Redis" src="https://img.shields.io/badge/Redis-161b22?style=for-the-badge&logo=redis&logoColor=FF4438">
    <img alt="MongoDB" title="MongoDB" src="https://img.shields.io/badge/MongoDB-161b22?style=for-the-badge&logo=mongodb&logoColor=47A248">
  </td></tr>
  <tr><td valign="top"><code>cloud/</code></td><td>
    <img alt="AWS" title="AWS" src="https://img.shields.io/badge/AWS-161b22?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI0ZGOTkwMCIgZD0iTTYuNSAxOWE0LjUgNC41IDAgMDEtLjctOC45NUE2IDYgMCAwMTE3LjQgOC42IDUgNSAwIDAxMTggMTl6Ii8%2BPC9zdmc%2B">
    <img alt="Docker" title="Docker" src="https://img.shields.io/badge/Docker-161b22?style=for-the-badge&logo=docker&logoColor=2496ED">
    <img alt="Kubernetes" title="Kubernetes" src="https://img.shields.io/badge/Kubernetes-161b22?style=for-the-badge&logo=kubernetes&logoColor=326CE5">
    <img alt="GitHub Actions" title="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-161b22?style=for-the-badge&logo=githubactions&logoColor=2088FF">
    <img alt="Jenkins" title="Jenkins" src="https://img.shields.io/badge/Jenkins-161b22?style=for-the-badge&logo=jenkins&logoColor=D24939">
    <img alt="Cloudflare Workers" title="Cloudflare Workers" src="https://img.shields.io/badge/Cloudflare%20Workers-161b22?style=for-the-badge&logo=cloudflareworkers&logoColor=F38020">
  </td></tr>
  <tr><td valign="top"><code>quality/</code></td><td>
    <img alt="Jest" title="Jest" src="https://img.shields.io/badge/Jest-161b22?style=for-the-badge&logo=jest&logoColor=C21325">
    <img alt="Testing Library" title="Testing Library" src="https://img.shields.io/badge/Testing%20Library-161b22?style=for-the-badge&logo=testinglibrary&logoColor=E33332">
    <img alt="Storybook" title="Storybook" src="https://img.shields.io/badge/Storybook-161b22?style=for-the-badge&logo=storybook&logoColor=FF4785">
    <img alt="Splunk" title="Splunk" src="https://img.shields.io/badge/Splunk-161b22?style=for-the-badge&logo=splunk&logoColor=ffffff">
    <img alt="Lighthouse" title="Lighthouse" src="https://img.shields.io/badge/Lighthouse-161b22?style=for-the-badge&logo=lighthouse&logoColor=F44B21">
  </td></tr>
  <tr><td valign="top"><code>commerce/</code></td><td>
    <img alt="Optimizely CMS 12" title="Optimizely CMS 12" src="https://img.shields.io/badge/Optimizely%20CMS%2012-161b22?style=for-the-badge">
    <img alt="SAP" title="SAP" src="https://img.shields.io/badge/SAP-161b22?style=for-the-badge&logo=sap&logoColor=0FAAFF">
    <img alt="Nx" title="Nx" src="https://img.shields.io/badge/Nx-161b22?style=for-the-badge&logo=nx&logoColor=ffffff">
    <img alt="Jira" title="Jira" src="https://img.shields.io/badge/Jira-161b22?style=for-the-badge&logo=jira&logoColor=0052CC">
  </td></tr>
</table>

<sub><code>also:</code> AWS Lambda, S3 and RDS · SQL tuning and schema design · HATEOAS · JUnit · Mockito · Adobe Analytics</sub>

### `cat awards.log`

```text
[2026-11]  ★ Star Award, HD Supply      homepage release, code reviews, clearing launch bugs
[cert]     GitHub Copilot Certified Developer
```

<a name="activity"></a>
### `git log --graph`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/venupagadala/venupagadala/output/snake-dark.svg">
  <img alt="A snake eating Venu's GitHub contribution graph" src="https://raw.githubusercontent.com/venupagadala/venupagadala/output/snake-light.svg" width="100%">
</picture>

<p align="center"><sub><code>$ exit</code> · thanks for stopping by. If you're hiring, <a href="mailto:venupagadala.ui@gmail.com">say hello</a>.</sub></p>

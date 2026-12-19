<div align="center">
  <img alt="Areesh's Avatar" src="https://avatars.githubusercontent.com/u/148607236?v=4" height="200" />
</div>

# Hey, I'm **Areesh** 👋

### **Software Engineer · Node.js · React · AWS**

I build whole products: web and mobile apps, the APIs behind them and the cloud they run on. Self-taught since 2021.

[![Portfolio](https://img.shields.io/badge/-Portfolio-F08A4B?style=for-the-badge&logo=githubpages&logoColor=white)](https://areeshalam.github.io)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/areeshalam21)
[![Medium](https://img.shields.io/badge/-Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/code-sense)
[![YouTube](https://img.shields.io/badge/-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@wereform)
[![npm](https://img.shields.io/badge/-npm-CB3837?style=for-the-badge&logo=npm&logoColor=white)](https://www.npmjs.com/~areeshalam)
[![X](https://img.shields.io/badge/-X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/areeshalam21)
[![Email](https://img.shields.io/badge/-Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:areeshalam2@gmail.com)

---

## 🚀 Main projects

### 🎬 BEGENONE: video social network

Channels, video uploads, short text posts ("Wires"), search and paid creator subscriptions.

| | |
|---|---|
| **Scale** | 150,000+ lines of JavaScript and TypeScript across web, mobile and backend, mostly mine. Built by me and two other developers. |
| **Backend** | 8 Node.js and Express microservices (auth, user, channel, video, wire, subscription, search, AWS gateway) on MongoDB |
| **Web** | React microfrontends: a shell app plus mini apps for channel, video, wires and settings |
| **Mobile** | React Native and Expo for iOS and Android, built on 6 packages I published to npm |
| **Cloud** | Docker, ECS Fargate behind an Application Load Balancer, S3, CloudFront, GitHub Actions |
| **Uploads** | S3 multipart upload with presigned URLs, so large videos go straight from the browser to S3 |
| **Payments** | Stripe checkout with signature-verified webhooks that update subscriptions and billing history |
| **Auth** | JWT with refresh token rotation and role-based access control |
| **Status** | Ran live with real users. Paused. |

[Case study →](https://areeshalam.github.io/#begenone)

### 🧠 Neurotec: AI study planner

Upload course material (PDF, DOCX, XLSX or TXT) and get a study plan broken into sessions, with flashcards, quizzes and diagrams. It tests you before you move on. Shaped by an 86-response student survey. Live in beta at [neurotec.io](https://neurotec.io).

**Stack:** Next.js, TypeScript, MongoDB Atlas, OpenAI, Stripe, Docker, AWS Lightsail. Private repo.

Found a privilege escalation bug in my own API, fixed it and wrote a formal incident report.

[Case study →](https://areeshalam.github.io/#neurotec)

<details>
<summary><strong>Earlier work</strong></summary>

<br>

**RotFalken (e-commerce, remote, Germany):** hybrid WordPress backend with React storefront components and automated order and inventory flows. *WordPress · React · Node.js · Figma*

**Global Vaddo (nonprofit):** charity platform with a WordPress backend, a statically optimised Next.js frontend and a redesigned mobile-friendly UX. *WordPress · Next.js · Figma*

</details>

---

## 📂 Code you can read

Most of my code lives in [WereformCorp](https://github.com/WereformCorp).

| Repo | What it shows |
|---|---|
| [architectural-diagrams](https://github.com/WereformCorp/architectural-diagrams) | How the whole BEGENONE system fits together: auth, permissions, uploads, requests, dev and production flows |
| [begenone_subscription](https://github.com/WereformCorp/begenone_subscription) | Stripe checkout and webhooks microservice |
| [begenone_aws](https://github.com/WereformCorp/begenone_aws) | S3 multipart upload gateway |
| [begenone_auth](https://github.com/WereformCorp/begenone_auth) | Authentication microservice |
| [shell](https://github.com/WereformCorp/shell) | The microfrontend host app |
| [api-test-kit](https://github.com/WereformCorp/api-test-kit) | Reusable Jest and Mongoose integration tests |
| [BEGENONE-monolith-legacy](https://github.com/WereformCorp/BEGENONE-monolith-legacy) | The first version (Pug, Node.js, MongoDB) before the move to microservices |
| [tech-assist](https://github.com/areeshalam/tech-assist) | Technical help I've given in developer communities |

<details>
<summary><strong>BEGENONE npm packages</strong></summary>

<br>

Shared across the mobile app. All on [npm](https://www.npmjs.com/~areeshalam).

- [begenone-pkgm-api](https://github.com/WereformCorp/begenone-pkgm-api) (API client)
- [begenone-pkgm-video](https://github.com/WereformCorp/begenone-pkgm-video) (video UI)
- [begenone-pkgm-channel](https://github.com/WereformCorp/begenone-pkgm-channel) (channel UI)
- [begenone-pkgm-wire](https://github.com/WereformCorp/begenone-pkgm-wire) (Wires UI)
- [begenone-pkgm-settings](https://github.com/WereformCorp/begenone-pkgm-settings) (settings UI)
- [begenone-pkgm-shared](https://github.com/WereformCorp/begenone-pkgm-shared) (shared UI)

</details>

---

## ⚙️ Tech stack

**Used in real projects**

![JavaScript](https://skillicons.dev/icons?i=js)
![TypeScript](https://skillicons.dev/icons?i=ts)
![React](https://skillicons.dev/icons?i=react)
![Next.js](https://skillicons.dev/icons?i=nextjs)
![Node.js](https://skillicons.dev/icons?i=nodejs)
![Express](https://skillicons.dev/icons?i=express)
![MongoDB](https://skillicons.dev/icons?i=mongodb)
![Docker](https://skillicons.dev/icons?i=docker)
![AWS](https://skillicons.dev/icons?i=aws)
![GitHub Actions](https://skillicons.dev/icons?i=githubactions)
![Jest](https://skillicons.dev/icons?i=jest)
![Postman](https://skillicons.dev/icons?i=postman)
![HTML](https://skillicons.dev/icons?i=html)
![CSS](https://skillicons.dev/icons?i=css)

Also React Native, Expo, Stripe, WordPress, Figma.

**From courses, not yet used in production:** Python, SQL and PostgreSQL, C, Kubernetes basics, Tailwind, Sass.

**Security:** Splunk, Wireshark, pfSense, Linux, Nmap, from the TAFE Cyber Security diploma and Google Cybersecurity courses.

**Design and video**

![Photoshop](https://skillicons.dev/icons?i=ps)
![Illustrator](https://skillicons.dev/icons?i=ai)
![Premiere Pro](https://skillicons.dev/icons?i=pr)
![After Effects](https://skillicons.dev/icons?i=ae)
![Blender](https://skillicons.dev/icons?i=blender)

Plus DaVinci Resolve. I edited the BEGENONE launch video myself.

---

## 🎓 Education

- **TAFE NSW:** Diploma of Information Technology (Cyber Security and Advanced Networking), 2026, result pending
- **TAFE NSW:** Diploma of Leadership and Management, in progress
- **Blacktown Boys High School:** HSC, 2024

Plus 31 course certificates (604+ hours) from Udemy and Coursera. They're course completions, not exam certifications. [See them all →](https://areeshalam.github.io/#certificates)

---

## ✍️ Articles I wrote

<details>
<summary><strong>📚 20 articles on Medium</strong></summary>

<br>

**Building and debugging real systems**

- [My S3 Multipart Upload Was Lying to Me - Here's How I Caught It](https://medium.com/code-sense/my-s3-multipart-upload-was-lying-to-me-heres-how-i-caught-it-53eb27f065b0)
- [Why I Switched to S3 Multipart Uploads for Video in a Microservice Architecture](https://medium.com/code-sense/why-i-switched-to-s3-multipart-uploads-for-video-in-a-microservice-architecture-bae64d66f327)
- [RAW Debugging Expo Video Playback - Technical Timeline](https://medium.com/code-sense/raw-debugging-expo-video-playback-technical-timeline-ab6eb8501af4)
- [When Expo Go Refuses to Load: My Unexpected War with Wi-Fi](https://medium.com/code-sense/when-expo-go-refuses-to-load-my-unexpected-war-with-wi-fi-afb5c7ce8737)
- [How I Finally Got a React Native Monorepo Working (Turbo, PNPM, Expo Shell)](https://medium.com/code-sense/how-i-finally-got-a-react-native-monorepo-working-with-turbo-pnpm-and-an-expo-shell-after-c8afd85522ea)
- [The Signup System That Worked, But Locked Users Out](https://medium.com/code-sense/the-signup-system-that-worked-but-locked-users-out-f20cda5f18fa)

**Architecture and system design**

- [Designing a Subscription-Based Access System End-to-End](https://medium.com/code-sense/designing-a-subscription-based-access-system-end-to-end-36fb207b3394)
- [Only 1 Guide That Would Save Hours of Research on Microservice Dependency](https://medium.com/code-sense/only-1-guide-that-would-save-hours-of-research-on-microservice-dependency-330f0564606b)
- [How Microservices Work and How to Scale Teams and Codebases](https://medium.com/code-sense/how-microservices-work-and-how-to-scale-teams-and-codebases-cff60c05ae69)
- [Should You Really Use Microservices? The Easiest Guide for New Developers](https://medium.com/code-sense/should-you-really-use-microservices-the-easiest-guide-for-new-developers-474af76e4ecc)
- [Should We Really Use MicroFrontends? A Simple Guide for Developers](https://medium.com/code-sense/should-we-really-use-microfrontends-a-simple-guide-for-developers-2d7a87136991)
- [A Simple Practical Guide on How Authentication Works](https://medium.com/code-sense/a-simple-practical-guide-on-how-authentication-works-7a4d4ce1d3f1)
- [Dev vs Prod Is Not a Config Problem](https://medium.com/code-sense/dev-vs-prod-is-not-a-config-problem-a078e285fb14)

**Clean code**

- [4 Clean Code Habits That Instantly Make You a Better Developer (Part 2)](https://medium.com/code-sense/4-clean-code-habits-that-instantly-make-you-a-better-developer-part-2-b54be3b403b2)
- [5 Clean Code Principles That Save You Months of Pain Later](https://medium.com/code-sense/5-clean-code-principles-that-save-you-months-of-pain-later-744a5b468e0b)
- [After 100,000 Lines of Code, This Is What Clean Finally Means](https://medium.com/code-sense/after-100-000-lines-of-code-this-is-what-clean-finally-means-e328812528d5)

**Developer mindset**

- [Why Most Side Projects Die at the Deployment Stage](https://medium.com/code-sense/why-most-side-projects-die-at-the-deployment-stage-0dad66263e6c)
- [The Lie of "I'll Start When I'm Ready"](https://medium.com/code-sense/the-lie-of-ill-start-when-i-m-ready-and-why-it-destroys-ambitious-people-c3f0bf0d20ea)
- [The Skill You Actually Lack Isn't Coding, It's Focus](https://medium.com/code-sense/the-skill-you-actually-lack-isnt-coding-it-s-focus-9174347b8410)
- [You're Learning Everything About Tech, But You Still Don't Know What To Do With It](https://medium.com/code-sense/youre-learning-everything-about-tech-but-you-still-don-t-know-what-to-do-with-it-3248a2fdd7a9)

**All articles:** [medium.com/code-sense](https://medium.com/code-sense) · [medium.com/wereform](https://medium.com/wereform)

</details>

---

## 🧭 How I work

- **Start with the problem.** Define what needs solving and the trade-offs before writing code.
- **Build for change.** Readable, testable, modular code beats clever code.
- **Ship early.** Deploy, watch what breaks, fix it with real feedback.
- **Make systems visible.** Logs, diagrams and docs are part of the product.

---

## 📊 GitHub activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=areeshalam&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" height="180" />
  <img src="https://streak-stats.demolab.com?user=areeshalam&theme=tokyonight&hide_border=true" height="180" />
</p>

---

<p align="center">More at <a href="https://areeshalam.github.io">areeshalam.github.io</a></p>

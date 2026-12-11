<p align="center">
  <img src="assets/profile-hero.svg" alt="Sirajul Islam — SQA Engineer and Product Builder. Thoughtful products. Tested workflows." width="100%" />
</p>

<p align="center">
  <a href="https://siraajul.com"><strong>Portfolio ↗</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/siraajul/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://github.com/GeekSSort">GeekSSort</a> &nbsp;·&nbsp;
  <a href="#selected-work">Explore my work ↓</a>
</p>

I'm an **AI-native product engineer in Dhaka, Bangladesh**. I take web and mobile products from idea to real customers: e-commerce, POS and SaaS. I build with AI coding agents under written specs, ship LLM features (Gemini structured output in Daur; a tool-calling sales agent with vision and pgvector search in Jobab), and verify everything with automated tests. My QA background is why it doesn't break.

I care about the details that decide whether software feels dependable: clear interfaces, useful error messages, correct calculations, permissions, and what happens when a connection drops. I enjoy building the product and investigating how it behaves under real use.

## Selected work

A selection of public projects across quality engineering and product development. The repositories include their setup, scope, and supporting material.

At GeekSSort (Jun–Dec 2026): 2,400+ commits and 360+ merged pull requests across 30+ product repositories.

<table>
  <tr>
    <th width="50%" align="left">Quality engineering</th>
    <th width="50%" align="left">Product building</th>
  </tr>
  <tr>
    <td valign="top">
      <h3><a href="https://github.com/siraajul/nopCom_Automation">nopCommerce Automation ↗</a></h3>
      <p>Browser tests for registration, login, product search, carts, and checkout. Page objects, reusable fixtures, and screenshots, traces, and video for investigating failures.</p>
      <p><code>Playwright</code> <code>TypeScript</code> <code>E2E</code></p>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/siraajul/ledger">Ledger ↗</a></h3>
      <p>An expense tracker with a distinct visual identity, BLoC state management, Firebase sync, and offline support. Built around quick entry and a clear view of spending.</p>
      <p><code>Flutter</code> <code>Dart</code> <code>Firebase</code></p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3><a href="https://github.com/siraajul/testfolio">Testfolio ↗</a></h3>
      <p>A manual QA portfolio covering test planning, boundary analysis, case design, execution records, and structured bug reports.</p>
      <p><code>Test design</code> <code>BVA / EP</code> <code>Manual QA</code></p>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/siraajul/daur">Daur · দৌড় ↗</a></h3>
      <p>A fitness and meal-planning app built around Bangladeshi routines: local foods, daily tracking, training, and a focused onboarding journey.</p>
      <p><code>Flutter</code> <code>Firebase</code> <code>Product UX</code></p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3><a href="https://github.com/siraajul/K6Mastery">k6 Mastery ↗</a></h3>
      <p>API performance tests with authenticated flows, staged load, endpoint-specific thresholds, validation checks, and HTML reports.</p>
      <p><code>k6</code> <code>JavaScript</code> <code>API testing</code></p>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/siraajul/jobab">Jobab · জবাব ↗</a></h3>
      <p>An AI sales-agent prototype and merchant inbox for Bangladeshi social commerce, with Bangla, Banglish, and English conversations.</p>
      <p><code>Next.js</code> <code>NestJS</code> <code>PostgreSQL</code></p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3><a href="https://github.com/siraajul/testkart">TestKart ↗</a></h3>
      <p>A BDD automation framework for e-commerce search, pagination, and data extraction, using Cucumber scenarios and a Page Object Model.</p>
      <p><code>Playwright</code> <code>Cucumber</code> <code>JavaScript</code></p>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/siraajul/MeFolio">MeFolio ↗</a></h3>
      <p>The source behind my personal portfolio: a Next.js site with Sanity-managed content, responsive layouts, and motion.</p>
      <p><code>Next.js</code> <code>TypeScript</code> <code>Sanity</code></p>
    </td>
  </tr>
</table>

**Also worth a look:** [Postman API testing](https://github.com/siraajul/TheCatAPI) · [Jest unit tests](https://github.com/siraajul/jestwise) · [Testing scenarios](https://github.com/siraajul/scenario-log) · [My macOS toolkit](https://github.com/siraajul/toolkit)

## A glimpse of the work

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/siraajul/nopCom_Automation"><img src="assets/automation-preview.png" width="100%" alt="A documented nopCommerce Playwright test run, displayed in the Pulse report dashboard" /></a>
      <p><strong>Automation with evidence</strong><br /><sub>A documented Playwright run and its report. Historical results and setup are in the project.</sub></p>
    </td>
    <td width="25%" align="center" valign="top">
      <a href="https://github.com/siraajul/ledger"><img src="assets/ledger-preview.png" width="100%" alt="Ledger expense-tracker home screen with sample transactions" /></a>
      <p><strong>Ledger</strong><br /><sub>Expense-tracker app screenshot.</sub></p>
    </td>
    <td width="25%" align="center" valign="top">
      <a href="https://github.com/siraajul/daur"><img src="assets/daur-preview.png" width="100%" alt="Daur daily fitness and meal-tracking interface design preview" /></a>
      <p><strong>Daur</strong><br /><sub>Daily tracking design preview.</sub></p>
    </td>
  </tr>
</table>

## How I approach the work

- **Start with the journey.** Understand what the person is trying to finish before choosing a tool or designing a test.
- **Investigate failures.** Reproduce the problem, trace the state and data, and keep evidence that explains the cause.
- **Keep automation readable.** Use clear scenarios, reusable fixtures, and reports that help someone debug the next failure.
- **Review the actual experience.** Check keyboard use, navigation, viewport behavior, empty states, and recovery paths in the app.

## What I work with

| Area | Tools and technologies |
| --- | --- |
| **Quality engineering** | Playwright · Cypress · Selenium · Postman · k6 · Jest · Cucumber |
| **Web and backend** | TypeScript · JavaScript · React · Next.js · Astro · Node.js · NestJS |
| **Mobile and desktop** | Flutter · Dart · SwiftUI · Electron |
| **Data and delivery** | PostgreSQL · SQLite · Firebase · Docker · GitHub Actions |

## On my desk

- Desktop POS and back-office workflows, with attention to offline behavior, printing, keyboard checkout, and onboarding.
- Product UX that helps people finish everyday tasks quickly.
- Sharpening my system-design and testing judgment through practical projects and failure analysis.

## Let's connect

I'm happy to talk about **software quality, test automation, product UX, and building useful apps**.

**[siraajul.com](https://siraajul.com)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/siraajul/)** &nbsp;·&nbsp; **[GeekSSort](https://github.com/GeekSSort)**

<details>
<summary>Elsewhere & support</summary>
<br />

[Daily.dev](https://app.daily.dev/siraajul) · [WakaTime](https://wakatime.com/@e1175194-8cfe-478b-bb21-f1b614745b66) · [Buy me a coffee](https://www.buymeacoffee.com/sirajul) · [Ko-fi](https://ko-fi.com/sirajul)

</details>

---

<p align="center"><sub>From Dhaka, Bangladesh · Building, testing, and learning in public.</sub></p>

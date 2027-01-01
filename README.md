<img src="assets/banner.svg" width="100%" alt="Muhammad Bilal — Full Stack Developer"/>

<p align="center">
  <a href="https://github.com/mxbilal">
    <img src="https://img.shields.io/github/followers/mxbilal?label=Follow&style=social" alt="GitHub Followers"/>
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/mxbilal0">
    <img src="https://img.shields.io/badge/LinkedIn-mxbilal0-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  &nbsp;&nbsp;&nbsp;
  <img src="https://komarev.com/ghpvc/?username=mxbilal&color=1F6FEB&style=flat&label=visitors" alt="Profile Views"/>
</p>

<br/>

> **Full Stack Developer** building scalable web applications with modern JavaScript ecosystems.
> Currently architecting micro-frontend & SSO solutions at **Irtiqa Business Solutions**.
> BS Computer Science — COMSATS University, Islamabad.

<br/>

## Stack

**Languages & Runtime**

<kbd>JavaScript</kbd> &nbsp; <kbd>TypeScript</kbd> &nbsp; <kbd>HTML5</kbd> &nbsp; <kbd>CSS3</kbd> &nbsp; <kbd>GraphQL</kbd>

**Frameworks**

<kbd>React</kbd> &nbsp; <kbd>Next.js</kbd> &nbsp; <kbd>Node.js</kbd> &nbsp; <kbd>Express.js</kbd> &nbsp; <kbd>NestJS</kbd> &nbsp; <kbd>MongoDB</kbd> &nbsp; <kbd>Supabase</kbd>

**UI & Design Systems**

<kbd>Tailwind CSS</kbd> &nbsp; <kbd>SCSS</kbd> &nbsp; <kbd>Material UI</kbd> &nbsp; <kbd>Shadcn/ui</kbd> &nbsp; <kbd>Ant Design</kbd> &nbsp; <kbd>NextUI</kbd> &nbsp; <kbd>Storybook</kbd>

**Cloud & Tooling**

<kbd>AWS</kbd> &nbsp; <kbd>GCP</kbd> &nbsp; <kbd>Vercel</kbd> &nbsp; <kbd>Docker</kbd> &nbsp; <kbd>Stripe</kbd> &nbsp; <kbd>Git</kbd> &nbsp; <kbd>Postman</kbd> &nbsp; <kbd>Swagger</kbd>

<br/>

## Experience

**Irtiqa Business Solutions** — Full Stack Developer &nbsp; `Sep 2023 – Present`
<br/><sub>Micro-frontend & micro-services architecture · SSO with React · REST APIs with NestJS · AWS & Vercel deployments</sub>

**Xint Solutions** — Frontend Developer &nbsp; `Mar 2023 – Aug 2023`
<br/><sub>React/Next.js feature development · Google Maps integration · Clean, standards-driven code</sub>

**Selteq IT Solutions** — Full Stack Developer &nbsp; `Mar 2021 – Mar 2023`
<br/><sub>Booking system APIs with Node.js · Admin dashboards · Reusable component architecture</sub>

<br/>

## Featured Projects

<table>
<tr>
<td width="100%" valign="top">

### <a href="https://beta.traderos.ai">TraderOS</a> &nbsp; <sup>🔥 Active</sup> &nbsp; <sub><i>FinTech / AI Trading Platform</i></sub>
<sub>React · TypeScript · Vite · FastAPI · NestJS · Supabase</sub>

AI trading workspace for chat-driven research, market reports, a TradingView extension, and journal workflows. Primary frontend engineer on the product — shipped the live React app (Harness workspace & chat, reports, TradingView extension) and the NestJS billing/auth surfaces running on [beta.traderos.ai](https://beta.traderos.ai).

</td>
</tr>
<tr>
<td width="100%" valign="top">

### <a href="https://eventooz.com">Eventooz</a> &nbsp; <sub><i>Events / SaaS</i></sub>
<sub>Next.js · TypeScript · NestJS · Supabase · Razorpay · Tailwind CSS · AWS · Terraform</sub>

Event platform for India — attendees discover local events, organizers run registrations, paid tickets, QR passes and check-in. Built the attendee & organizer web app, the NestJS API and the AWS deployment: event discovery, Razorpay checkout, QR passes, the organizer dashboard, and production hosting on [eventooz.com](https://eventooz.com).

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

### LYCA Audit Tool
<sub>TypeScript · React · NestJS · MongoDB · Redux · RTK Query</sub>

Full-stack audit platform — NestJS APIs powering React frontend for audit workflows, client management, and engagement tracking.

</td>
<td width="50%" valign="top">

### Plexaar CRM
<sub>JavaScript · React · Node.js · MongoDB · Storybook</sub>

VoIP-powered CRM — REST APIs for booking & staff management, React frontend with Redux state management.

</td>
</tr>
</table>

<br/>

## Open Source

**[calcom/cal.diy](https://github.com/calcom/cal.diy)** <sub>(50k+ ★ scheduling platform)</sub> — Six authored PRs, each adding the module's first unit tests (42 cases total, every regression verified to fail without the fix):

- [#30676](https://github.com/calcom/cal.diy/pull/30676) — made the booking page's duration picker keyboard-accessible (WCAG)
- [#30677](https://github.com/calcom/cal.diy/pull/30677) — private links expired at midnight UTC instead of the host's end of day
- [#30833](https://github.com/calcom/cal.diy/pull/30833) — business-day helpers returned non-business days at week boundaries
- [#30835](https://github.com/calcom/cal.diy/pull/30835) — `Switch` silently discarded a caller's `id`, leaving 13 call sites' labels pointing at nothing
- [#30836](https://github.com/calcom/cal.diy/pull/30836) — an `aria-hidden` wrapper hid the entire booking confirmation from screen readers
- [#30837](https://github.com/calcom/cal.diy/pull/30837) — localized email dates read "montag, märz 1, 2027"; replaced a misuse of the translation function with `Intl.DateTimeFormat`, fixing all 44 locales

**[storybookjs/storybook](https://github.com/storybookjs/storybook)** <sub>(89k+ ★ UI workshop)</sub> — Found and reported [#38568](https://github.com/storybookjs/storybook/issues/38568) by auditing the CLI's import rewriter, then fixed it in [PR #38569](https://github.com/storybookjs/storybook/pull/38569) — **merged** the same day, triaged `sev:S2` and shipped in a patch release. A greedy regex let a match escape its own string literal, so three automigrations silently left a stale package import behind and still reported success. Four tests added; three fail without the fix.

  Followed up with [#38594](https://github.com/storybookjs/storybook/issues/38594) / [PR #38595](https://github.com/storybookjs/storybook/pull/38595): `%ENV_VAR%` placeholders in the preview and manager templates passed the value to `String.replace` as a *replacement string*, so a `$` in any `.env` value was expanded instead of written — `pa$$word` became `pa$word`, and a `` $` `` injected the preceding document into the generated HTML. First interpolation tests for that module.

  And [#38597](https://github.com/storybookjs/storybook/issues/38597) / [PR #38598](https://github.com/storybookjs/storybook/pull/38598): the same defect in the Svelte renderer, where a `$` in a story arg corrupted the source snippet shown in the Docs panel — `$&` leaked the `{...args}` placeholder back into the code users copy.

**[excalidraw/excalidraw](https://github.com/excalidraw/excalidraw)** <sub>(100k+ ★ whiteboard)</sub> — Authored [PR #12591](https://github.com/excalidraw/excalidraw/pull/12591): restored hints on mobile (lost in a layout redesign) with a touch-specific multi-point hint, scoped to the bottom bar and covered by new tests. Investigation shared on [#1007](https://github.com/excalidraw/excalidraw/issues/1007).

**[medusajs/medusa](https://github.com/medusajs/medusa)** <sub>(37k ★ commerce platform)</sub> — Reported [#17755](https://github.com/medusajs/medusa/issues/17755): the admin user-edit form silently swallowed server errors. Traced the root cause through the form, mutation hook and query client; the analysis was adopted upstream and the fix merged the same day ([#17756](https://github.com/medusajs/medusa/pull/17756)). Followed up with [#17771](https://github.com/medusajs/medusa/issues/17771), the same failure pattern across six more admin forms — also fixed upstream the same day.

<br/>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=mxbilal&show_icons=true&hide_border=true&count_private=true&bg_color=0D1117&title_color=58A6FF&icon_color=1F6FEB&text_color=8B949E&ring_color=1F6FEB">
    <img width="49%" src="https://github-readme-stats.vercel.app/api?username=mxbilal&show_icons=true&hide_border=true&count_private=true&bg_color=FFFFFF&title_color=1F6FEB&icon_color=1F6FEB&text_color=57606A&ring_color=1F6FEB" alt="GitHub Stats"/>
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=mxbilal&layout=compact&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=8B949E&langs_count=8">
    <img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mxbilal&layout=compact&hide_border=true&bg_color=FFFFFF&title_color=1F6FEB&text_color=57606A&langs_count=8" alt="Top Languages"/>
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=mxbilal&hide_border=true&background=0D1117&ring=1F6FEB&fire=58A6FF&currStreakLabel=58A6FF&sideLabels=8B949E&currStreakNum=E6EDF3&sideNums=E6EDF3&dates=484F58">
    <img width="55%" src="https://streak-stats.demolab.com?user=mxbilal&hide_border=true&background=FFFFFF&ring=1F6FEB&fire=1F6FEB&currStreakLabel=1F6FEB&sideLabels=57606A&currStreakNum=24292F&sideNums=24292F&dates=8B949E" alt="GitHub Streak"/>
  </picture>
</p>

---

<p align="center">
  <sub>Building things that matter, one commit at a time.</sub>
</p>

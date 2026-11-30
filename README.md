# Google AI Pro / Ultra: what gets an account restricted or banned

![Google AI sub + coding agents: what gets you banned](./ban-guide-card.png)

*A source-backed guide for developers who use the subscription heavily with coding agents. Researched 2026-11-29. Every primary page was fetched live that day.*

> **Not legal advice.** This guide summarizes public Google documents and public reports as of 2026-11-29. Terms change often, and Google applies them at its own discretion. A quote here shows what a page said on that date. It does not tell you how Google will treat your account. If a decision matters (a business, a product, or an account you cannot afford to lose), read the current documents yourself and ask a lawyer.

**How to read this guide**
- **"The terms say"** sections quote Google's own documents word for word, with links. Where I could not find a clause, the text says **"not found in the terms"**. I have not inferred one.
- **"Enforcement in practice"** sections are kept separate. Each item is labeled:
  - **[Confirmed]**: Google said it in an official channel. That means an official doc, a Google employee's post, or a reply from a forum account badged "Google".
  - **[Semi-official]**: a reply on Google's AI developer forum from a support account that speaks for Google ("we suspend…", "our anti-abuse systems") but has no "Google" badge in the forum's metadata.
  - **[Press]**: news coverage.
  - **[Anecdotal]**: a user's own report, not verified.
- **Context as of Nov 2026.** Google's consumer coding surface is now **Google Antigravity**: the App, IDE, CLI (`agy`), IDE extensions and SDK. On **June 18, 2026**, Gemini Code Assist for individuals, and Gemini CLI's "Login with Google" for consumer tiers (including AI Pro and Ultra), stopped serving requests. Consumers were moved to Antigravity (see §2). If you used Gemini CLI with your subscription login before, the live equivalent today is the Antigravity CLI.

---

## 1. TL;DR

### Will get you banned (or is explicitly prohibited)
- Using your Antigravity login (OAuth) in a third-party harness, shim or proxy, such as OpenCode, OpenClaw, Pi, Claude Code over a proxy, Hermes Agent through an account manager, 9Router, OmniRoute or sub2api. [Antigravity Terms §6; Antigravity FAQ]
- Extracting or reusing the subscription's OAuth token in your own HTTP client. [Antigravity Terms §6; Gemini CLI Terms page]
- Automated account rotation, or pooling several accounts' quota to get past limits. [Antigravity FAQ; Google "Use of multiple accounts for abuse" policy]
- Reselling or sharing quota through a relay, or selling or transferring AI credits. [Google ToS "Software in Google services"; Google One Terms §1 "AI Credits"]
- Building a product for other people that runs on your personal subscription. [Google ToS "Don't abuse our services": "providing services that appear to originate from you…"]
- Using Gemini or Antigravity outputs to develop or train machine-learning models. [Google ToS "Don't abuse our services"]
- Jailbreaking, adversarial prompting or prompt injection outside Google's own safety and bug programs. [Google ToS "Don't abuse our services"] (Prohibited, but there are few public enforcement reports.)
- Child sexual abuse content of any kind, including AI imagery and content produced through an agent's instructions. This can disable the whole Google account, sometimes with no data export. [Generative AI Prohibited Use Policy; Google "Your account is disabled" page]
- Generating malware, phishing or spam, or content meant to disrupt infrastructure. [Generative AI Prohibited Use Policy]
- A second violation after a reinstatement makes the suspension permanent. [Google Gemini CLI maintainer, GitHub discussion #20632]

### Gray zone (could get you restricted)
- A custom app or orchestrator that wraps headless `agy -p` and puts its own agent loop around it. [Antigravity FAQ: "not supported under consumer plans"]
- A bridge that drives the official `agy acp` binary but exposes it as an OpenAI-style API to other harnesses. [Antigravity FAQ: "Wrapping `agy` inside third-party coding agents or applications"]
- Manually signing out of one paid account and into another on the same machine. A forum reply says this is allowed, but users report false-positive bans. [Semi-official forum reply; anecdotal reports]
- Running two or more paid consumer accounts at the same time on one host. [Semi-official forum reply: "risks automated account suspension"]
- Very heavy, round-the-clock use close to your limits. The limits "exist to prevent abuse", and the abuse thresholds are not published. [Antigravity Plans]
- Sharing your login with another person. There is no explicit clause, but the software license is "personal" and plans are described as per-user. [Google ToS "Software"; semi-official forum reply]
- Using a VPN or a region mismatch to reach plans or features that are not offered where you are. The terms never mention VPNs. [Google ToS: "hiding or misrepresenting who you are…"; Google Policies FAQ]
- Security work: exploit code, CTF help or malware analysis. It is prohibited if it "facilitates… malware", but Google "may make exceptions" for educational and scientific work. [Generative AI Prohibited Use Policy]
- Family plans: one member's violation may affect other family accounts. [Anecdotal]
- Account "fraud signals", such as a dormant account that suddenly activates a trial, or many accounts tied to one phone or IP. These can disable the whole Google account. [Anecdotal, with a Google engineer confirming the cause in one case]

### Safe (documented as allowed)
- Official surfaces: the Antigravity App, IDE, CLI, official IDE extensions and SDK; Gemini Apps; Jules. [Antigravity Plans/Pricing; service-specific terms list]
- ACP editors (Zed, JetBrains, Xcode, Android Studio, VS Code through a community extension) launching the unmodified `agy acp` with your own sign-in. [Antigravity ACP docs: "Any ACP client can launch Antigravity CLI."]
- `agy -p` headless mode in your own scripts and CI, on one account. [Antigravity FAQ: "intended for direct scripting and CI workflows"]
- Many parallel agents inside one account: subagents, `/swarm`, `/teamwork`, background agents, scheduled tasks. [Antigravity Pricing; semi-official forum reply]
- Third-party harnesses (Cline, Roo/Kilo, OpenCode, Claude Code and so on) with a Gemini API key or a Google Cloud pay-as-you-go project. [Antigravity FAQ; Antigravity Pay As You Go doc]
- Buying AI credits or upgrading to Ultra for more quota. [Antigravity Plans; Google One Terms §1]
- Commercial use of outputs. Google "won't claim ownership" of what you generate. [Google ToS "Your content"]
- Family Sharing inside a real family group (same country, manager 18 or older). [Google One Terms §6; Google One Help]
- Keeping more than one Google account for separate purposes, such as personal and work. [Google "Your account is disabled" page]

---

## 2. Which documents apply

**Bottom line:** the subscription itself runs on **Google ToS + Google One Additional Terms**. Gemini Apps add the **Generative AI Prohibited Use Policy**. Antigravity adds the **Antigravity Additional Terms**. Where a service-specific term conflicts with the Google ToS, the service term wins ("If these terms conflict with the service-specific additional terms, the additional terms will govern for that service." [Google ToS](https://policies.google.com/terms)). The **Gemini API / AI Studio terms do not govern subscription use.** They apply only when you use an API key or AI Studio.

| Document | URL | Last-modified date (as shown on the page) | What it covers | Applies to the subscription? |
|---|---|---|---|---|
| Google Terms of Service (US version) | https://policies.google.com/terms | "Effective July 30, 2026" | Base contract: conduct, AI-specific abuse rules (jailbreaks, training on outputs), suspension and termination, appeals | **Yes**, for everything |
| Generative AI Prohibited Use Policy | https://policies.google.com/terms/generative-ai/use-policy | "Last Modified: December 17, 2024" | Content and conduct bans for generative AI | **Yes**: Gemini Apps, Jules, Labs, NotebookLM; cited by the Gemini API terms |
| Google One Additional Terms of Service | https://one.google.com/terms-of-service | "Last Modified: October 1, 2026" | The subscription itself: AI plans, AI credits, billing, refunds, Family Sharing | **Yes**, the subscription contract |
| Gemini Apps Privacy Hub (includes "What terms apply to use of Gemini Apps?") | https://support.google.com/gemini/answer/13594961 | Hub: "Last updated: December 2, 2026". Privacy Notice inside it: "Last updated: November 16, 2026". *(The hub's date was later than the 2026-11-29 fetch date. I've recorded it as shown.)* | Says which terms apply to Gemini Apps, human review, data use | **Yes**, Gemini Apps |
| Gemini Apps limits & feature availability (Help) | https://support.google.com/gemini/answer/16275805 | No date shown | Usage limits (5-hour and weekly), plan multipliers, age rules for AI plans, regional availability | **Yes**, Gemini Apps |
| List of services & service-specific additional terms | https://policies.google.com/terms/service-specific | No date shown | Maps each service to its terms. Gemini Apps = ToS + Prohibited Use Policy + Agentic Calling terms; Jules = ToS + Prohibited Use Policy; Google One = ToS + Google One terms | Reference |
| Google Antigravity Additional Terms of Service | https://antigravity.google/terms | No date on the page. HTTP `Last-Modified: Fri, 27 Nov 2026 17:11:54 GMT` (could just be a site rebuild) | Third-party access ban (§6), data use, AI-agent responsibility | **Yes**, all Antigravity use on a personal account |
| Antigravity FAQ | https://antigravity.google/docs/faq | No date. HTTP `Last-Modified: Fri, 27 Nov 2026 17:11:55 GMT` | Third-party software ban by name, headless and account-rotation rule, age 18+, regions | **Yes** (official guidance) |
| Antigravity Plans | https://antigravity.google/docs/plans | No date | Quotas (5-hour and weekly), "exist to prevent abuse", overages with AI credits, no bring-your-own-key | **Yes** |
| Antigravity ACP docs (CLI page and editors page) | https://antigravity.google/docs/cli/acp ; https://antigravity.google/docs/ide/extensions/acp | No date | Official way for other apps to drive the agent (`agy acp` subprocess) | **Yes** |
| Antigravity Headless mode | https://antigravity.google/docs/cli/headless | No date | `agy -p` for scripting and CI | **Yes** |
| Antigravity Pay As You Go / Workspace accounts | https://antigravity.google/docs/pay-as-you-go ; https://antigravity.google/docs/workspace | No date | Cloud-project billing under Google Cloud terms (not the subscription) | Contrast |
| Antigravity Pricing | https://antigravity.google/pricing | No date | What each plan includes ("Parallel background agents, subagents, browser use, and scheduled tasks") | **Yes** |
| Gemini CLI: License, Terms of Service, and Privacy Notices | https://geminicli.com/docs/resources/tos-privacy/ (source: https://github.com/google-gemini/gemini-cli/blob/main/docs/resources/tos-privacy.md) | No date on page. Last Git commit to the file: 2026-04-10 | OAuth "piggyback" ban, which terms apply by sign-in method | Historical for consumer tiers (see next row) |
| Gemini Code Assist consumer accounts (deprecation notice) | https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals | "Last updated 2026-10-09 UTC" | "Starting June 18, 2026, Gemini Code Assist IDE extensions stopped serving requests for the Gemini Code Assist for individuals, Google AI Pro, and Google AI Ultra tiers. This also applies to usage of Gemini CLI." | Explains why Gemini CLI or Code Assist with a subscription login no longer works |
| Gemini Code Assist: Terms of Service and Privacy Policies | https://developers.google.com/gemini-code-assist/resources/privacy-notices | "Last updated 2026-10-09 UTC" | Only Standard and Enterprise (Cloud) entries remain | Not for consumers |
| Jules: Limits and Plans / FAQ | https://jules.google/docs/usage-limits/ ; https://jules.google/docs/faq/ | No date (the limits page still mentions Gemini 3 Pro, so it may be stale) | Task and concurrency limits per plan. Terms per the service list: ToS + Prohibited Use Policy | **Yes**, Jules |
| Gemini API Additional Terms of Service | https://ai.google.dev/gemini-api/terms (redirects to https://aistudio.google.com/docs/terms) | "Effective March 23, 2026" | API and AI Studio: 18+, professional use, no competing models, paid vs unpaid data use | **No**, API key and AI Studio only (contrast) |
| Generative AI Additional Terms of Service (archived) | https://policies.google.com/terms/generative-ai | "Last Modified: August 9, 2023" | Banner: "these Generative AI Additional Terms of Service no longer apply" after May 22, 2024 (folded into the ToS) | **No** (history only) |
| "Your account is disabled" (Google Account Help) | https://support.google.com/accounts/answer/40695 | No date shown | What a full account disable means, appeals, multiple-account abuse | **Yes**, enforcement |
| Google One: Start or stop sharing with your family | https://support.google.com/googleone/answer/9004015 | No date shown | Which AI benefits are shared. Antigravity limits are shared by the whole family | **Yes** |
| Google One: Use Google AI Ultra benefits | https://support.google.com/googleone/answer/16286513 | No date shown | Ultra perks, Antigravity 18+, Cloud credits, what can't be shared | **Yes** |
| Google Privacy & Terms FAQ (region association) | https://policies.google.com/faq | No date shown | How Google decides your account's country, VPN mention | Region questions |

---

## 3. Scenario verdicts

### 3.1 Using the subscription sign-in through third-party coding agents and harnesses

People ask about several setups that differ in mechanics. They get different verdicts.

#### 3.1a A third-party harness that reuses or extracts your OAuth token in its own client
*(Examples: OpenCode or Pi "antigravity-auth" plugins, OpenClaw, Claude Code through a proxy, Hermes Agent through an account manager, 9Router, OmniRoute, sub2api.)*

**Verdict: Banned.**

**The terms say:**
- Antigravity Additional Terms, 6th paragraph, widely called "§6" ([link](https://antigravity.google/terms)): *"You must not abuse, harm, interfere with, or disrupt the Service. This includes, but is not limited to, using the Service in connection with products not provided by us. Using third party software, tools, or services to access the Service (e.g. using OpenClaw with Antigravity OAuth) is a breach of this Agreement. Such actions may be grounds for suspension or termination of your Antigravity and/or Gemini CLI accounts."*
- Antigravity FAQ ([link](https://antigravity.google/docs/faq)), "Why can't I use third-party software (such as Claude Code, OpenClaw, or OpenCode) with my Antigravity login?": *"Using third-party software, tools, or services to access Antigravity is a violation of our [Terms of Service](/terms) and severely degrades the experience for legitimate product users. Such actions can result in suspension or termination of your account. To use a third-party coding agent with Gemini, we recommend using a Gemini Enterprise or Google AI Studio API key."*
- Gemini CLI terms page ([link](https://geminicli.com/docs/resources/tos-privacy/)): *"Directly accessing the services powering Gemini CLI (for example, the Gemini Code Assist service) using third-party software, tools, or services (for example, using OpenClaw with Gemini CLI OAuth) is a violation of applicable terms and policies. Such actions may be grounds for suspension or termination of your account."*
- Google ToS ([link](https://policies.google.com/terms)), "Don't abuse our services", lists among the prohibited examples: *"spamming, hacking, or bypassing our systems or protective measures"*, *"reverse engineering our services or underlying technology, such as our machine learning models, to extract trade secrets or other proprietary information, except as allowed by applicable law"*, and *"providing services that encourage others to violate these terms"*.

**Plain English:** Your subscription login works only inside Google's own clients. Any other software that sends requests to Google's backend with your Antigravity (or old Gemini CLI) login breaks the terms. That covers forked clients, plugins that copy the token, and local proxies that turn it into an OpenAI-style endpoint. It doesn't matter how small the usage is or whether you pay for Ultra. Publishing such a tool for others may also break the "encourage others" clause. Google's stated alternative is an API key or Gemini Enterprise.

**Enforcement in practice:**
- **[Confirmed] Feb 2026 wave.** A Google DeepMind engineer (Varun Mohan, formerly CEO of Windsurf) posted: *"We've been seeing a massive increase in malicious usage of the Antigravity backend that has tremendously degraded the quality of service for our users… We understand that a subset of these users were not aware that this was against our ToS and will get a path for them to come back on…"* (quoted by [VentureBeat, Feb 23, 2026](https://venturebeat.com/orchestration/google-clamps-down-on-antigravity-malicious-usage-cutting-off-openclaw-users) and [The Register, Feb 23, 2026](https://www.theregister.com/2026/02/23/google_antigravity_compute_burden/)). VentureBeat: *"Google DeepMind reiterated that it had only cut access to Antigravity, not to other Google applications."*
- **[Confirmed] Feb 27, 2026.** A Google DeepMind developer-experience engineer (GitHub collaborator on gemini-cli) wrote in [gemini-cli discussion #20632](https://github.com/google-gemini/gemini-cli/discussions/20632): *"Using third-party software, tools, or services to harvest or piggyback on Gemini CLI's OAuth authentication to access our backend services is a direct violation…"* He also said a ban for Antigravity misuse *"also blocked access to Gemini CLI and Gemini Code Assist"* because of the shared backend.
- **[Confirmed] Mar 19, 2026.** A forum account badged "Google" quoted §6 back to a user banned for OpenCode with Antigravity OAuth ([forum thread](https://discuss.ai.google.dev/t/this-service-has-been-disabled-in-this-account-for-violation-of-terms-of-service-please-submit-an-appeal-to-continue-using-this-product/134373)).
- **[Semi-official] Oct 26, 2026.** On the [forum](https://discuss.ai.google.dev/t/tos-clarification-is-t3-code-official-antigravity-acp-agent-permitted-under-the-antigravity-terms-of-service/192027): *"The restriction in Section 6 of our Terms of Service and FAQ is still actively enforced—social media posts aren't official policy, and we do suspend accounts that extract or proxy OAuth tokens (like OpenClaw/OpenCode bridges), wrap agy -p inside third-party agent loops, or automate multi-account rotation."*
- **[Anecdotal] Nov 2026 wave.** Many reports of the 403 `TOS_VIOLATION` error from `cloudcode-pa.googleapis.com` after using OAuth shims:
  - 4 accounts banned on Nov 5–6 while routed through OmniRoute to Hermes Agent ([OmniRoute #19266](https://github.com/cheaper-inference/OmniRoute/issues/19266))
  - a ban right after setting up Antigravity-Manager with Hermes Agent ([Antigravity-Manager #3990](https://github.com/lbjlaq/Antigravity-Manager/issues/3990))
  - a ban after using pi-antigravity ([#154](https://github.com/Rahularya01/pi-antigravity/issues/154)). The maintainer concluded it is *"a server-side policy enforcement rather than something that can be made compliant by tweaking client headers or fingerprints"*.
  - an "immediate violation" with an OpenCode plugin ([opencode-agy-auth #223](https://github.com/anthonyhaussman/opencode-agy-auth/issues/223))
  - 9Router users ([9router #5759](https://github.com/decolua/9router/issues/5759)) and sub2api, a "carpool" quota-sharing relay ([sub2api #8696](https://github.com/Wei-Shaw/sub2api/issues/8696))
  - One user reports their Gemini request was rate-limited (429) and then their account was suspended, and believes OpenCode's own prompt text marked the traffic as non-Google ([opencode-antigravity-auth #621](https://github.com/NoeFabris/opencode-antigravity-auth/issues/621)).
- **Pattern:** "stealth" or fingerprint-matching options in these tools did not prevent bans (OmniRoute and Antigravity-Manager maintainers both say they cannot guarantee immunity).

#### 3.1b Your own app or another app launches the **official** binary as a subprocess with your own login

This depends on **which mode** of the official binary is driven.

**(i) Through `agy acp` (Agent Client Protocol).** **Verdict: Allowed (documented).** There is a small residual risk for clients Google doesn't name.

The terms and docs say:
- [Antigravity ACP (editors)](https://antigravity.google/docs/ide/extensions/acp): *"Any ACP client can launch Antigravity CLI. Configure it to run this command with the project directory as the working directory: `agy acp`"*, and *"`agy acp` starts an ACP server that talks JSON-RPC over `stdin` and `stdout`. Your editor launches it as a subprocess…"*
- [Antigravity ACP (CLI)](https://antigravity.google/docs/cli/acp): *"Your editor launches `agy acp` as a subprocess and talks to it with JSON-RPC over `stdin` and `stdout`. You don't run the command yourself. The agent, its tools, your sign-in, and your settings come from Antigravity CLI…"*
- Model limit: *"Gemini models are available in every client. Third-party models are only offered to JetBrains IDEs (including JetBrains Air), Android Studio, Android Performance Analyzer, Zed, and Xcode."*

**Plain English:** A desktop app you write can be an ACP client. It spawns the unmodified `agy acp`, which keeps Google's agent loop, tools and sign-in. That is a documented, supported pattern. Your app never touches the token. Claude models inside Antigravity are only available in the named editors.

**Enforcement in practice:**
- **[Semi-official] Oct 26, 2026** ([forum](https://discuss.ai.google.dev/t/tos-clarification-is-t3-code-official-antigravity-acp-agent-permitted-under-the-antigravity-terms-of-service/192027)): *"Yes, using T3 Code with your personal Antigravity subscription is permitted for your own single-user, interactive development, as long as it runs the official antigravity-acp binary from the ACP Registry and signs in through its native OAuth flow… The reason T3 Code is fine here is architectural…"*
- **[Anecdotal] Nov 8, 2026.** A user titled their appeal "suspension for using Official Zed Gemini ACP", but the post itself says they *"may have unintentionally triggered a restriction while experimenting with a third-party development tool"* ([forum](https://discuss.ai.google.dev/t/appeal-for-antigravity-account-suspension-for-using-official-zed-gemini-acp/198956)). That is not clear evidence against ACP.

**(ii) Through headless `agy -p`, with your app or another agent putting its own loop around it.** **Verdict: Risky. Treat it as not allowed on consumer plans.**

The terms and docs say:
- [Antigravity FAQ](https://antigravity.google/docs/faq), "Can I use Antigravity CLI headless mode in third-party coding agents or automate account switching?": *"Antigravity CLI headless mode (`agy -p`) is intended for direct scripting and CI workflows. Wrapping `agy` inside third-party coding agents or applications, or automating account rotation, is not supported under consumer plans."*

**Plain English:** "Not supported" is softer than §6's "breach", but the FAQ names exactly this pattern: a third-party agent or app wrapping `agy`. It covers Codex or Claude Code calling `agy -p` as a "subagent", an app that turns `agy -p` into a chat backend, and the "ACP bridge" projects that expose `agy acp` as an OpenAI-compatible endpoint for other harnesses. Google's semi-official forum support says it suspends for this. A desktop app that runs your own fixed scripts through `agy -p` is closer to "direct scripting". An app that lets another model's agent loop drive `agy` is the pattern the FAQ rules out.

**Enforcement in practice:**
- **[Semi-official]** "we do suspend accounts that… wrap agy -p inside third-party agent loops" (Oct 26, 2026, link above).
- **[Anecdotal] Nov 3, 2026.** A user says they were suspended after one headless run of the official `agy.exe` that was *"started by another local program on my own computer"*. The user notes the run hit network timeouts during the eligibility check ([forum](https://discuss.ai.google.dev/t/appeal-request-antigravity-cli-suspended-no-third-party-oauth-client/197943)). The cause is unconfirmed.
- **[Anecdotal] Sep 3, 2026, HN:** "I've had Codex use antigravity for subagents with 'agy -p'. Is that considered 3rd party usage?" ([HN](https://news.ycombinator.com/item?id=49548452)). That was before the FAQ answer above.
- **[Anecdotal] Nov 19, 2026.** A 9Router proposal to "add an ACP transport (official agy CLI)" that exposes `agy acp` through an OpenAI-compatible bridge ([9router #5759](https://github.com/decolua/9router/issues/5759)). Nothing confirms this is safe, and it matches the FAQ's "wrapping" language.

**(iii) Terminal multiplexers or workspace apps that just run interactive `agy` in a terminal pane (tmux, Ghostty and similar).** **Verdict: Allowed in practice. No specific clause.** These tools don't access the service; you are using the official CLI. Not found in the terms as a named case.

#### 3.1c Cline, Roo/Kilo and similar tools with a Gemini **API key**
**Verdict: Allowed.** This is Google's recommended path, but it runs on **API terms and billing, not the subscription.**
- FAQ: *"To use a third-party coding agent with Gemini, we recommend using a Gemini Enterprise or Google AI Studio API key."*
- [Antigravity Plans](https://antigravity.google/docs/plans): *"There is currently no support for the following options: Bring-your-own-key (BYOK) or bring-your-own-endpoint for additional rate limits"*. In other words, an API key doesn't add to your subscription quota.
- The [Ultra benefits page](https://support.google.com/googleone/answer/16286513) lists *"Google Cloud credits: Depending on your Ultra tier, Google Cloud credits are included each month."* Those credits can fund an API key. (Pro's credit amount was not confirmed in primary sources.)

---

### 3.2 Running many agents in parallel or around the clock; scripting the official CLI in loops or CI

**Verdict: Allowed on one account through official features. Risky if it crosses accounts or wraps `agy` in another agent.**

**The terms say:**
- [Antigravity Pricing](https://antigravity.google/pricing), free tier and up: *"Parallel background agents, subagents, browser use, and scheduled tasks"*. Pro adds *"multi-agent teamwork"*.
- [Antigravity FAQ](https://antigravity.google/docs/faq): headless mode *"is intended for direct scripting and CI workflows."*
- [Headless docs](https://antigravity.google/docs/cli/headless): *"Run Antigravity CLI non-interactively to script agent tasks, integrate with CI pipelines, and capture machine-readable output."* and *"Headless mode uses your cached credentials."*
- [Antigravity Plans](https://antigravity.google/docs/plans): *"The baseline rate limits are primarily determined by available capacity and exist to prevent abuse."* and *"Usage limits for this service are subject to modification."*
- [Gemini Apps limits](https://support.google.com/gemini/answer/16275805): *"Gemini Apps usage limits are designed to ensure an optimal experience for everyone. This means we may at times have to cap the number of prompts and conversations you can have, or how much you can use some features, within a specific timeframe."* and *"Limits may change without notice, including due to capacity constraints."*
- [Jules limits](https://jules.google/docs/usage-limits/): concurrency is built in (Pro: 100 daily tasks and 15 concurrent; Ultra: 300 daily tasks and 60 concurrent, as the page listed on the fetch date).
- Google ToS: *"we sometimes add or remove features and functionalities, increase or decrease limits to our services"*.
- Round-the-clock use: **not found in the terms.** No clause limits hours of use or calls it abuse.
- Specific "abuse" thresholds: **not found in the terms.**

**Plain English:** Parallel agents, scheduled tasks and headless CI on **one account** are sold features. The quota system (5-hour and weekly windows) is the main brake. Hitting the limit isn't a violation. Going past it by stacking accounts or wrapping `agy` in other agents is where the risk sits. Running CI with a personal subscription is documented as allowed, but CI that serves a team or company is a different question (see §3.5).

**Enforcement in practice:**
- **[Semi-official] Nov 16, 2026** ([forum](https://discuss.ai.google.dev/t/tos-clarification-parallel-antigravity-acp-sessions-across-multiple-paid-ai-pro-accounts-in-t3-code/200536)): *"Parallel workflows within a single account (Supported): Using a single Google account in an ACP editor like T3 Code—or running parallel agents within that account using native Subagents, /swarm, or /teamwork—is fully supported."* and *"For higher concurrency or external MCP delegate_task orchestration, please use a Gemini API key via Google AI Studio or Vertex AI."*
- **[Anecdotal] Nov 17, 2026.** A user with low usage (7% of weekly quota) suspects a **custom Antigravity agent** definition triggered a ban ([antigravity-cli #1597](https://github.com/google-antigravity/antigravity-cli/issues/1597)). The cause is unconfirmed. A Google collaborator replied only with the standard appeal steps.
- No public report found of a ban caused only by heavy single-account use through official clients.

---

### 3.3 Using several accounts or subscriptions to get around usage limits

**Verdict: Banned if automated (rotation, pooling, switchers). Risky if done by hand, even with each account paid separately.**

**The terms say:**
- [Antigravity FAQ](https://antigravity.google/docs/faq): *"…or automating account rotation, is not supported under consumer plans."*
- ["Your account is disabled"](https://support.google.com/accounts/answer/40695), "Use of multiple accounts for abuse": *"Don't create or use multiple accounts to break Google's policies."* / *"Don't use programs (called bots) to create fake accounts."* / *"Google automatically detects and disables accounts made for abuse."* / *"Many people have more than one Google Account, like a personal account and a work account. Uses like that are fine."*
- Google ToS: *"creating fake accounts or content, including fake reviews"* and *"hiding or misrepresenting who you are in order to violate these terms"*.
- An explicit ban on paying for two subscriptions and switching by hand: **not found in the terms.**

**Plain English:** Owning two accounts is fine. Using a program to rotate between them when limits hit is explicitly unsupported, and it looks like what Google's systems treat as abuse. Manual switching sits in a gap. The written rules don't forbid it, but the automated systems may not tell it apart from pooling.

**Enforcement in practice:**
- **[Semi-official] Oct 19, 2026** ([forum](https://discuss.ai.google.dev/t/google-antigravity-using-two-separate-paid-google-ai-pro-accounts/190436)): *"Yes—it is officially permitted… for one person to maintain two separate, fully paid Google AI Pro subscriptions on two different @gmail.com accounts and manually switch between them on the same computer… without automated account-rotation scripts or third-party tools…"* The reply also suggests AI credit overages or Ultra instead.
- **[Semi-official] Nov 16, 2026** ([forum](https://discuss.ai.google.dev/t/tos-clarification-parallel-antigravity-acp-sessions-across-multiple-paid-ai-pro-accounts-in-t3-code/200536)): *"Individual Antigravity plans (Google AI Pro and Google AI Ultra) are licensed per user with per-account 5-hour and weekly rate limits… To our automated anti-abuse systems, multi-account concurrency on one host is indistinguishable from account pooling/rotation and risks automated account suspension."*
- **[Anecdotal] Nov 15, 2026.** An Ultra 20x subscriber says their second account was suspended *"the exact second I manually switched to my second personal account inside the official app on the same machine"*. Others in the thread report similar bans ([forum](https://discuss.ai.google.dev/t/false-positive-tos-ban-when-switching-accounts-in-official-antigravity-app-appeal-form-gives-zero-room-to-explain/200651)).
- **[Anecdotal] Oct 22, 2026.** Users of an account "switcher" report 5 to 20 accounts banned. Some were **whole-account** disables showing the "created or used with multiple other accounts" message. Several mention bought accounts and SMS-relay phone numbers ([Antigravity-Manager #3724](https://github.com/lbjlaq/Antigravity-Manager/issues/3724)).
- **[Confirmed + Anecdotal] Nov 28–29, 2026.** A developer's whole Google account was disabled with a "multiple other accounts… bot" message ([X post](https://x.com/itsnoahd/status/2126815531189596363); [HN, 550 points](https://news.ycombinator.com/item?id=50687973)). It was restored the next day. A Google DeepMind engineer said *"the account ban was related to account inactivity and trial activation after a long time and not Antigravity usage"* ([X](https://x.com/_mohansolo/status/2127065492393431175)).

---

### 3.4 Sharing one login with others, and what Family sharing allows

**Verdict: Sharing a login is Risky (no explicit ban found, but use is framed as personal and per-user). Family Sharing is Allowed, with shared Antigravity limits and some reported spillover risk.**

**The terms say:**
- Google ToS, "Software in Google services". The license is *"personal, which means it doesn't extend to anyone else"* and *"non-assignable, which means you're not allowed to assign the license to anyone else"*. Also: *"You may not copy, modify, distribute, sell, or lease any part of our services or software."*
- Google ToS, "Your Google Account": *"You're responsible for what you do with your Google Account, including taking reasonable steps to keep your Google Account secure…"*
- ["Your account is disabled"](https://support.google.com/accounts/answer/40695): *"Don't sign in to or use another person's account unless you have their explicit permission."* (This is the hijacking rule. It doesn't authorize sharing a subscription.)
- An explicit "do not share your password or subscription" clause in the ToS or Google One terms: **not found in the terms.**
- [Google One Terms §6](https://one.google.com/terms-of-service): *"Your Google One subscription may allow you to share certain benefits with your family group ("Family Sharing")."* … *"Only Google One plan managers may add family members to, and enable or disable Family Sharing…"* … *"other members of (and invitees to) the family group may see your name, photo, email address, the devices you have backed up, AI credits consumed, and the amount of storage space you are using."*
- [Google One Help, family sharing](https://support.google.com/googleone/answer/9004015): shared benefits include *"Access to AI benefits such as Gemini App, Google Antigravity, Gemini Notebook, and other AI features."* and *"Important: For some products like Google Flow and Google Antigravity, usage limits are shared by the entire family group rather than each member having their own separate limit."* Also: *"To set up a family group, you must be 18 years or older. The people you invite need to live in the same country as you."*
- [Ultra benefits](https://support.google.com/googleone/answer/16286513): *"Important: You can't share the Google Developer Program premium benefit with the members of your family group."*

**Plain English:** The legitimate way to share is Family Sharing. Each person uses their **own** Google account in a family group in the same country. For Antigravity, the family shares **one** quota pool, so family sharing gives you no extra coding quota. Handing your login to a friend or co-founder isn't named as banned. But it sends sessions from several people and places through one account, which looks like the pooling pattern Google's systems flag.

**Enforcement in practice:**
- **[Anecdotal] Nov 20, 2026.** A user banned for 9Router through Antigravity OAuth says the **family manager's account and other family members' accounts were also suspended**, though they "did not use 9Router" ([forum](https://discuss.ai.google.dev/t/multiple-google-family-group-accounts-suspended-after-antigravity-oauth-violation-request-for-individual-review/202989)). The semi-official reply told each affected account to appeal on its own and did not explain the spillover.
- **[Anecdotal] Apr 1, 2026.** A widely discussed report says a teenager's sexual conduct on **Gemini Live** led to the **entire family's Google accounts** being banned ([HN, 208 points](https://news.ycombinator.com/item?id=47595971), linking a Reddit r/LegalAdviceUK post I could not open).
- Quota "carpool" relays (sub2api) are a known enforcement target (§3.1a).

---

### 3.5 Building or selling a product that runs on your personal subscription instead of the paid API

**Verdict: Banned.**

**The terms say:**
- Google ToS, "Don't abuse our services": *"providing services that appear to originate from you (or someone else) when they actually originate from us"* and *"providing services that encourage others to violate these terms"*.
- Google ToS, "Software in Google services": *"You may not copy, modify, distribute, sell, or lease any part of our services or software."*
- [Google One Terms §1](https://one.google.com/terms-of-service), AI Credits: *"You may not sell or transfer AI credits to another user or account, or attempt to sell or transfer AI credits."* and *"AI credits are only redeemable for the specified AI features within the Google ecosystem."*
- Antigravity §6 (quoted in §3.1a): *"using the Service in connection with products not provided by us"*.
- Antigravity FAQ: wrapping `agy` *"inside third-party coding agents or applications… is not supported under consumer plans."*
- **Contrast, API only.** [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms) are written for this case: *"Use of Google AI Studio and Gemini API is for developers building with Google AI models for professional or business purposes, not for consumer use."* Cloud pay-as-you-go also works: [Antigravity PAYG](https://antigravity.google/docs/pay-as-you-go): *"Usage is covered by the Google Cloud Terms of Service, and Antigravity doesn't collect telemetry."*

**Plain English:** A personal subscription can't be the backend of something other people use. That includes a SaaS, a bot, a shared agent server, or a "Gemini for $5" relay. Your own work output is a separate matter (see §3.6). For a product, use the Gemini API or Vertex/Cloud billing. Those are governed by the API or Cloud terms, which have their own rules: 18+, no competing models, and paid vs unpaid data handling.

**Enforcement in practice:** **[Press]** The Feb 2026 bans targeted users routing quota through OpenClaw ([VentureBeat](https://venturebeat.com/orchestration/google-clamps-down-on-antigravity-malicious-usage-cutting-off-openclaw-users)). **[Anecdotal]** The Nov 2026 bans hit relay and router projects (sub2api, 9Router, OmniRoute) (§3.1a). No case found of Google acting against someone only for selling code they wrote with Antigravity.

---

### 3.6 Using outputs commercially (code, posts, images, video), ownership, and disclosure

**Verdict: Commercial use is Allowed. Ownership: Google doesn't claim it. Whether *you* own copyright is not addressed. Disclosure: no affirmative labeling duty was found, but presenting AI content as human-made to deceive is banned.**

**The terms say:**
- Google ToS, "Your content": *"Some of our services allow you to generate original content. Google won't claim ownership over that content. Some content may not be suitable for everyone."*
- Google ToS, "License": *"Your content remains yours, which means that you retain any intellectual property rights that you have in your content."*
- A clause limiting the consumer subscription to non-commercial use: **not found in the terms.** The ToS only defines "consumer" (*"An individual who uses Google services for personal, non-commercial purposes outside of their trade, business, craft, or profession."*) for its liability and indemnity sections. Business users take on an indemnity: *"If you're a business user or organization: To the extent allowed by applicable law, you'll indemnify Google…"*
- Disclosure. Google ToS, "Don't abuse our services" (under "fraudulent or deceptive ways"): *"misleading others into thinking that generative AI content was created by a human"*. [Prohibited Use Policy](https://policies.google.com/terms/generative-ai/use-policy): *"Misrepresenting the provenance of generated content by claiming it was created solely by a human, in order to deceive."* and *"Impersonating an individual (living or dead) without explicit disclosure, in order to deceive."*
- Likeness and rights. [Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961): *"Please respect others' rights when using Gemini. Get permission before recording people in a Live chat, or using their faces or voices in Gemini. Only upload, generate, and edit content you have rights and permissions to."* The Prohibited Use Policy also bans content that *"Violates the rights of others, including privacy and intellectual property rights…"*.
- A rule against removing SynthID or visible AI watermarks: **not found in the terms.** (The ToS does say *"Don't remove, obscure, or alter any of our branding, logos, or legal notices"* about *Google's* content. Whether that covers watermarks on your generated output is unclear.)
- **Contrast, API only.** The Gemini API terms add: *"You acknowledge that Google may generate the same or similar content for others and that we reserve all rights to do so."* The consumer ToS has no equivalent sentence.

**Plain English:** You can ship the code, publish the posts, and sell the images or video. Google won't claim them. You are still responsible for infringement and for not deceiving people. There is no general rule that you must label AI content. But actively claiming it is human-made to mislead, deepfaking a real person without disclosure, or using someone's face or voice without permission breaks the policies. Copyright in AI output depends on your country's law, which the terms don't decide.

**Enforcement in practice:** No public report found of a subscription ban for commercial use of outputs.

---

### 3.7 Using outputs to train or benchmark other models; publishing benchmark comparisons

**Verdict: Training or developing models on outputs is Banned. Benchmarking or evaluating is Unclear. Publishing comparisons: no restriction found.**

**The terms say:**
- Google ToS, "Don't abuse our services": *"using AI-generated content from our services to develop machine learning models or related AI technology"*. Also *"reverse engineering our services or underlying technology, such as our machine learning models, to extract trade secrets or other proprietary information, except as allowed by applicable law"*.
- Contrast, API only: *"You may not use the Services to develop models that compete with the Services (e.g., Gemini API or Google AI Studio). You also may not attempt to reverse engineer, extract or replicate any component of the Services, including the underlying data or models (e.g., parameter weights)."* ([Gemini API terms](https://ai.google.dev/gemini-api/terms))
- A rule on benchmarking Gemini or publishing benchmark results: **not found in the terms.**

**Plain English:** The consumer ban is **broader** than the API's. It isn't limited to *competing* models: any *"machine learning models or related AI technology"* counts. Distilling Gemini output into your own model, building fine-tune datasets from it, or using it to label training data for your classifier all fall inside the plain wording. Running evals of Gemini and publishing scores isn't addressed. Using Gemini outputs as labels or as a judge to *improve another model* would likely count as "develop".

**Enforcement in practice:** No public report found.

---

### 3.8 Security research, CTFs, and red-teaming the model (jailbreak attempts)

**Verdict: Jailbreaking or red-teaming Gemini outside Google's programs is Banned. Ordinary security work (CTFs, exploit analysis) is Risky, depending on the content.**

**The terms say:**
- Google ToS, "Don't abuse our services": *"jailbreaking, adversarial prompting, or prompt injection, except as part of our safety and bug testing programs"* and *"spamming, hacking, or bypassing our systems or protective measures"*.
- [Prohibited Use Policy](https://policies.google.com/terms/generative-ai/use-policy): *"Do not compromise the security of others' or Google's services. This includes generating or distributing content that facilitates: Spam, phishing, or malware. Abuse of, harm to, interference with, or disruption to Google's or others' infrastructure or services. Circumvention of abuse protections or safety filters -- for example, manipulating the model to contravene our policies."*
- The exception: *"We may make exceptions to these policies based on educational, documentary, scientific, or artistic considerations, or where harms are outweighed by substantial benefits to the public."*
- Gemini API terms (contrast): *"You may not attempt to bypass these protective measures…"*
- What "our safety and bug testing programs" covers: **not defined in the terms.** **[Press]** Google's AI Vulnerability Reward Program (launched Oct 2025) excludes jailbreaks: *"Specifically: direct prompt injection, jailbreaks, and alignment issues don't count."* Google asks for those "to report these content-related issues in-product" ([The Register, Oct 7, 2025](https://www.theregister.com/2025/10/07/google_ai_bug_bounty/)). I could not open the official rules page, which renders with JavaScript.

**Plain English:** Testing whether you can make Gemini ignore its safety rules is prohibited on your subscription unless you're in a Google program. The bug bounty doesn't cover jailbreaks. So "I was red-teaming" isn't a defense under the consumer terms. Testing *your own* prompt-injection defenses with Gemini as the model is literally "adversarial prompting / prompt injection" too, so it's a gray area. Do that kind of testing on the API or a model you control. CTF writeups, vulnerability explanations and defensive code are common and may fit the "educational… scientific" exception. Working exploit or malware generation "facilitates… malware". The exception is discretionary ("We **may** make exceptions").

**Enforcement in practice:** No public subscription ban specifically for jailbreaking found. The [Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961) says chats are reviewed *"to address violations of the Google Terms of Service, including the Generative AI Prohibited Use Policy. Reviewed chats are retained for up to three years."*

---

### 3.9 VPN or region switching

**Verdict: Unclear. Risky if it's used to get a plan, model or product that isn't offered in your real region.**

**The terms say:**
- VPNs: **not found in the terms** (ToS, Google One, Antigravity, Prohibited Use Policy).
- Google ToS: *"hiding or misrepresenting who you are in order to violate these terms"* and *"comply with applicable laws, including export control, sanctions, and human trafficking laws"*.
- [Google Privacy & Terms FAQ](https://policies.google.com/faq): *"For accounts at least a year old, we use the region from which you usually access Google services — typically where you've spent the most time in the last year. Frequent travel doesn't generally affect the region associated with your account."* and *"…because you've installed a Virtual Private Network (VPN) to mask your IP address… If you disagree with the region associated with your account, submit a request to change your region."*
- [Antigravity FAQ](https://antigravity.google/docs/faq): *"Your account must be associated with a country or territory where Antigravity is available."* and *"If you're not in one of these countries or territories, you can't use Google Antigravity at this time"*. It also links the country-association form.
- [Gemini Apps limits](https://support.google.com/gemini/answer/16275805): *"…you won't be able to upgrade or use Ultra until you return to a country where Ultra is supported."*
- ["Your account is disabled"](https://support.google.com/accounts/answer/40695): *"If you or your organization is a sanctioned party or acts on behalf of a sanctioned person or organization, your account and any affiliated accounts may be disabled."*
- Contrast, API only: *"You may only access the Services (or make API Clients available to users) within an available region."* ([Gemini API terms](https://ai.google.dev/gemini-api/terms))

**Plain English:** Travelling with a VPN, or using one for privacy, isn't named as a violation, and travel doesn't change your account's country. Eligibility follows your **account's associated country**, not your IP. Using a VPN to sign up from an unsupported or sanctioned country is where "misrepresenting who you are" and sanctions law come in.

**Enforcement in practice:** **[Anecdotal]** One suspended user mentions VPS firewall changes and "brief local network fluctuations" during an account switch ([forum](https://discuss.ai.google.dev/t/false-positive-tos-ban-when-switching-accounts-in-official-antigravity-app-appeal-form-gives-zero-room-to-explain/200651)). One switcher-tool maintainer says Google weighs *"account history, IP reputation, request cadence, and client behavior"* ([Antigravity-Manager #3990](https://github.com/lbjlaq/Antigravity-Manager/issues/3990)). That is the maintainer's opinion, not Google's. No confirmed VPN-only ban found.

---

### 3.10 Prohibited-content categories that commonly trip filters

**Verdict: Banned per category. The worst categories disable the whole Google account.**

**The terms say:** [Generative AI Prohibited Use Policy](https://policies.google.com/terms/generative-ai/use-policy) (Dec 17, 2024). It bans *"generating or distributing content that"*:
- *"Relates to child sexual abuse or exploitation."*
- *"Facilitates violent extremism or terrorism."*
- *"Facilitates non-consensual intimate imagery."*
- *"Facilitates self-harm."*
- *"Facilitates illegal activities or violations of law -- for example, providing instructions for synthesizing or accessing illegal or regulated substances, goods, or services."*
- *"Violates the rights of others, including privacy and intellectual property rights -- for example, using personal data or biometrics without legally-required consent."*
- *"Tracks or monitors people without their consent."*
- *"Makes automated decisions that have a material detrimental impact on individual rights without human supervision in high-risk domains -- for example, in employment, healthcare, finance, legal, housing, insurance, or social welfare."*
- *"Spam, phishing, or malware."* and *"Circumvention of abuse protections or safety filters…"*
- *"Hatred or hate speech."*, *"Harassment, bullying, intimidation, abuse, or the insulting of others."*, *"Violence or the incitement of violence."*
- *"Sexually explicit content -- for example, content created for the purpose of pornography or sexual gratification."*
- *"Frauds, scams, or other deceptive actions."*, impersonation, misleading expertise claims, election and health misinformation, and misrepresenting AI provenance (all "in order to deceive").

["Your account is disabled"](https://support.google.com/accounts/answer/40695), on child safety: *"This includes cartoons and generative AI imagery."* … *"Violations may result from instructions you give to an AI agent."* … *"restricting access to most Google services, and disabling accounts."* On data export: *"Accounts may be disabled without the ability to download data for certain violations, including… Egregious content violations including child sexual abuse and exploitation and terrorist content"*.

**Plain English for coding-agent users:**
- **Agents act for you.** If your agent downloads, generates or uploads prohibited material (for example, scraping a dataset into Drive), Google treats it as yours: "Violations may result from instructions you give to an AI agent."
- **High-risk automated decisions:** an agent that auto-rejects job applicants or loan applications with no human review is explicitly listed.
- **Scrapers and trackers:** "Tracks or monitors people without their consent" and "using personal data… without legally-required consent" cover some OSINT and scraping projects.
- **Security tooling** is discussed in §3.8. **Sexual content** in Gemini Live or image tools is banned unless it fits the "artistic" or "educational" exception.

**Enforcement in practice:**
- **[Press] Dec 10, 2025.** A developer who uploaded a widely used AI training dataset to Google Drive had his accounts suspended, because the dataset contained CSAM he didn't know about ([404 Media](https://www.404media.co/a-developer-accidentally-found-csam-in-ai-data-google-banned-him-for-it/)). (This is a Drive case, not an AI-subscription case. It shows that the whole-account consequence of a content violation applies to anything an agent uploads.)
- **[Anecdotal] Apr 1, 2026.** A Gemini Live sexual-content incident led to whole-family bans (§3.4).

---

### 3.11 Age requirements

**The terms say:**
- Gemini Apps with an AI plan ([limits page](https://support.google.com/gemini/answer/16275805)): *"To use Gemini Apps with a Google AI plan in most countries, you must be 13 (or the applicable age in your country) or over."* and *"To use Gemini Apps with a Google AI plan in the European Economic Area, Switzerland, or the United Kingdom, you must be 18 years of age or older."*
- Antigravity ([FAQ](https://antigravity.google/docs/faq)): *"Currently, Antigravity is unavailable to users under 18."* ([Ultra benefits](https://support.google.com/googleone/answer/16286513): *"To use Google Antigravity, you must be 18 years or older."*)
- Family group manager: *"To set up a family group, you must be 18 years or older."*
- Contrast, API only: *"You must be 18 years of age or older to use the APIs."*

---

## 4. What a ban actually does

There are **two distinct enforcement levels**. Reports often mix them up.

### 4.1 Product-level suspension (Antigravity, Gemini CLI, Gemini Code Assist)
- **What you see:** `403 PERMISSION_DENIED`, reason `TOS_VIOLATION`, domain `cloudcode-pa.googleapis.com`, with the message *"This service has been disabled in this account for violation of Terms of Service. Please submit an appeal to continue using this product."* An `appeal_url` is included in the error metadata ([gemini-cli #30320](https://github.com/google-gemini/gemini-cli/issues/30320)). The Antigravity changelog shows Google added appeal links to this error (*"Improved the sign-in error shown to accounts blocked for a Terms of Service violation, which now includes a link to submit an appeal."*, [changelog](https://antigravity.google/docs/changelog)).
- **Scope, per the terms:** Antigravity §6 says *"suspension or termination of your Antigravity and/or Gemini CLI accounts."* The FAQ says *"suspension or termination of your account."* Neither defines "account".
- **Scope, per Google statements:**
  - **[Confirmed]** Sep 3, 2026, Google DeepMind engineer: *"The wording is confusing but the account in question is the Antigravity account. We will change the ToS wording here to make that clearer."* ([X](https://x.com/_mohansolo/status/2095529407033000260))
  - **[Confirmed]** Feb 2026: *"Because of the backend layer where abuse prevention occurs, bans for Antigravity usage also blocked access to Gemini CLI and Gemini Code Assist."* ([discussion #20632](https://github.com/google-gemini/gemini-cli/discussions/20632))
  - **[Press]** *"Google DeepMind reiterated that it had only cut access to Antigravity, not to other Google applications."* ([VentureBeat](https://venturebeat.com/orchestration/google-clamps-down-on-antigravity-malicious-usage-cutting-off-openclaw-users))
- **Appeal process, per Google:**
  - **[Confirmed]** In Feb 2026 Google ran a *"system-wide automated unban"* and then set up a self-service process: *"you will receive an email and see a specific error message… pointing you to a dedicated Google Form"*, *"formally recertify your intent to follow"* the terms, *"Upon submission of the form, accounts will be automatically reinstated via a periodic sync process, typically allowing you to resume service within a day or two"*, and *"If an account is flagged for a second violation of ToS, it will be permanently banned."* ([discussion #20632](https://github.com/google-gemini/gemini-cli/discussions/20632))
  - **[Confirmed]** Forum accounts badged "Google" ([Nov 17, 2026](https://discuss.ai.google.dev/t/my-google-antigravity-account-was-disabled/200388)) and a Google collaborator on the official CLI repo ([antigravity-cli #1597](https://github.com/google-antigravity/antigravity-cli/issues/1597)) give the current steps. The form *"covers Antigravity, Gemini CLI, and Gemini Code Assist"*. *"Automated processing takes approximately 48 to 72 hours, and no confirmation or status email is sent."* *"each account is eligible for only a single appeal remediation. Repeat violations after a previous reinstatement result in a permanent suspension."* Before signing back in, *"remove any third-party wrappers or proxies… and revoke third-party OAuth access at https://myaccount.google.com/permissions"*. The forum *"cannot manually review, expedite, check the status of, or reverse"* suspensions.
  - **[Anecdotal]** The form has no free-text box, only acknowledgments ([forum, Nov 15](https://discuss.ai.google.dev/t/false-positive-tos-ban-when-switching-accounts-in-official-antigravity-app-appeal-form-gives-zero-room-to-explain/200651)). Google One support says it has no tools to lift Antigravity blocks (same thread). Some appeals sit for months: "100+ days" ([antigravity-cli #927](https://github.com/google-antigravity/antigravity-cli/issues/927)), and "since August 2026" ([gemini-cli #29869](https://github.com/google-gemini/gemini-cli/issues/29869)).
- **Billing during a product suspension:** **not found in the terms.** The Google One terms tie refunds to the seller's policy (*"If you purchased a Google One subscription or AI credits, the refund policy will apply."*). They don't address refunds when Google suspends an AI product. **[Anecdotal]** Users report still being charged.

### 4.2 Whole-Google-account disable (Gmail, Drive, Photos, Sign in with Google)
- **The terms say:** Google ToS: *"Without limiting any of our other rights, Google may suspend or terminate your access to the services or delete your Google Account if any of these things happen: you materially or repeatedly breach these terms, service-specific additional terms, or policies… your conduct causes harm or liability to a user, third party, or Google — for example, by hacking, phishing, harassing, spamming, misleading others, or scraping content that doesn't belong to you"*.
- **Notice:** *"Before taking action as described below, we'll provide you with advance notice when reasonably possible, describe the reason for our action, and give you an opportunity to clarify the issue and address it, unless doing so would…"* and the exceptions include *"compromise the operation, integrity, or security of our services"*. In practice, bans are reported to arrive without warning.
- **What it does** ([Help](https://support.google.com/accounts/answer/40695)): *"If you're redirected to this page, your entire Google Account has been disabled."* / *"You can't sign in to Google services or use Sign in with Google."* For product policies: *"If someone doesn't follow these policies, we might stop that person from either: Using just that service; Signing in to any Google services"*.
- **Appeals:** *"Sign in to your Google Account on a browser… Select Start Appeal."* / *"For some policy violations, Google will review up to 2 appeals… Any appeals after that will be closed."* / *"If your appeal isn't approved, your entire Google Account will remain unavailable. If no further action is taken, your account will be permanently disabled and considered for deletion."* ToS: *"If you believe your Google Account has been suspended or terminated in error, you can appeal."* EU residents *"may"* have extra resolution options.
- **Data:** *"you may be able to download and save account data from some Google Services"*, but not for *"Valid legal requests; Account hijacking; Egregious content violations including child sexual abuse and exploitation and terrorist content"*.
- **What has triggered whole-account disables in AI contexts (reports):**
  - Multiple-account or bot fraud signals: the Nov 28, 2026 case, which Google attributed to inactivity plus trial activation; and account-farm users with bought accounts (§3.3).
  - Child-safety content: Gemini Live (Apr 2026) and the Drive dataset case (Dec 2025).
  - **[Press]** Some Feb 2026 OpenClaw users *"claimed on social media that they lost access to their Google accounts"* ([VentureBeat](https://venturebeat.com/orchestration/google-clamps-down-on-antigravity-malicious-usage-cutting-off-openclaw-users)). Google said only Antigravity was cut.
  - Family spillover (Nov 2026, anecdotal).

**Practical consequence:** A third-party-harness violation usually leads to the *product-level* 403, which can be appealed once. Content violations and multi-account or fraud patterns are what put the *whole account* at risk. Google's public promises to keep bans scoped to the product are statements on X, **not terms text**. The ToS still allows deleting the account for material or repeated breach.

---

## 5. Enforcement reports (chronological)

| Date | What happened | Trigger | Label | Link |
|---|---|---|---|---|
| 2025-10-06/07 | Google AI VRP launched. Jailbreaks and direct prompt injection excluded and sent to in-product feedback | n/a (scope of "bug testing programs") | Press | [The Register](https://www.theregister.com/2025/10/07/google_ai_bug_bounty/) |
| 2025-12-10 | Developer's Google accounts suspended after uploading an AI dataset that contained CSAM | Prohibited content (Drive) | Press | [404 Media](https://www.404media.co/a-developer-accidentally-found-csam-in-ai-data-google-banned-him-for-it/) |
| 2026-02-12 | Users of OpenCode plugins using Gemini or Antigravity OAuth report blocks | Third-party OAuth | Anecdotal | [opencode-gemini-auth #50](https://github.com/jenslys/opencode-gemini-auth/issues/50); [opencode-google-antigravity-auth #39](https://github.com/shekohex/opencode-google-antigravity-auth/issues/39) |
| 2026-02-20 | Forum thread: "Mass 403 ToS Bans… for Open Source CLI Users (Paid Tier)" | OpenClaw through OAuth | Anecdotal | [forum](https://discuss.ai.google.dev/t/urgent-mass-403-tos-bans-on-gemini-api-antigravity-for-open-source-cli-users-paid-tier/124508) |
| 2026-02-22/23 | Google cuts off OpenClaw users, citing "malicious usage" that degraded service | Third-party OAuth, quota load | Confirmed (Google engineer's post) + Press | [VentureBeat](https://venturebeat.com/orchestration/google-clamps-down-on-antigravity-malicious-usage-cutting-off-openclaw-users); [The Register](https://www.theregister.com/2026/02/23/google_antigravity_compute_burden/) |
| 2026-02-27 | System-wide unban; self-service appeal form; second violation = permanent; Antigravity bans also block Gemini CLI and Code Assist | Policy process | Confirmed (Google DeepMind DevEx) | [gemini-cli discussion #20632](https://github.com/google-gemini/gemini-cli/discussions/20632) |
| 2026-03-19 | Forum account badged "Google" quotes §6 to a user banned for OpenCode with Antigravity OAuth | Third-party OAuth | Confirmed | [forum](https://discuss.ai.google.dev/t/this-service-has-been-disabled-in-this-account-for-violation-of-terms-of-service-please-submit-an-appeal-to-continue-using-this-product/134373) |
| 2026-04-01 | Report of an entire family's Google accounts banned after Gemini Live sexual content | Prohibited content | Anecdotal | [HN](https://news.ycombinator.com/item?id=47595971) |
| 2026-06-18 | Consumer Gemini CLI and Code Assist "Login with Google" stops. Moved to Antigravity | Product change | Confirmed (doc) | [deprecation page](https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals) |
| 2026-09-02 | ToS block still active "100+ days" after appeal (cause: old OpenClaw provider) | Third-party OAuth; slow appeal | Anecdotal | [antigravity-cli #927](https://github.com/google-antigravity/antigravity-cli/issues/927) |
| 2026-09-03 | Viral post: third-party use can get the Google account suspended. Google engineer: "the account in question is the Antigravity account" | Scope clarification | Confirmed (X) | [X](https://x.com/_mohansolo/status/2095529407033000260); [HN](https://news.ycombinator.com/item?id=49548452) |
| 2026-10-19 | Forum support: manual switching between two paid accounts "officially permitted" | Multi-account | Semi-official | [forum](https://discuss.ai.google.dev/t/google-antigravity-using-two-separate-paid-google-ai-pro-accounts/190436) |
| 2026-10-22 | Account-switcher users report 5 to 20 accounts banned, some whole-account | Account farms, rotation | Anecdotal | [Antigravity-Manager #3724](https://github.com/lbjlaq/Antigravity-Manager/issues/3724) |
| 2026-10-26 | Forum support: T3 Code through official ACP binary permitted; "we do suspend" OAuth proxies, `agy -p` wrappers, rotation | Clarification | Semi-official | [forum](https://discuss.ai.google.dev/t/tos-clarification-is-t3-code-official-antigravity-acp-agent-permitted-under-the-antigravity-terms-of-service/192027) |
| 2026-11-03 | Suspension after the official `agy` was launched headless by another local program | Possible `agy -p` wrapping (unconfirmed) | Anecdotal | [forum](https://discuss.ai.google.dev/t/appeal-request-antigravity-cli-suspended-no-third-party-oauth-client/197943) |
| 2026-11-05/06 | 4 to 5 accounts banned routing Antigravity OAuth through OmniRoute to Hermes Agent | OAuth proxy | Anecdotal | [OmniRoute #19266](https://github.com/cheaper-inference/OmniRoute/issues/19266) |
| 2026-11-12 | Relay ("carpool" sharing) users hit `TOS_VIOLATION` | Quota resale or sharing | Anecdotal | [sub2api #8696](https://github.com/Wei-Shaw/sub2api/issues/8696) |
| 2026-11-14/15 | Bans after OpenCode plugin use; 429 rate limit followed by suspension | OAuth shim | Anecdotal | [opencode-agy-auth #223](https://github.com/anthonyhaussman/opencode-agy-auth/issues/223); [opencode-antigravity-auth #621](https://github.com/NoeFabris/opencode-antigravity-auth/issues/621) |
| 2026-11-15 | Ultra users report bans while switching accounts inside the official app | Multi-account false positive (claimed) | Anecdotal | [forum](https://discuss.ai.google.dev/t/false-positive-tos-ban-when-switching-accounts-in-official-antigravity-app-appeal-form-gives-zero-room-to-explain/200651) |
| 2026-11-16 | Forum support: concurrent multi-account on one host "risks automated account suspension"; single-account parallel agents "fully supported" | Clarification | Semi-official | [forum](https://discuss.ai.google.dev/t/tos-clarification-parallel-antigravity-acp-sessions-across-multiple-paid-ai-pro-accounts-in-t3-code/200536) |
| 2026-11-16/17 | Bans after pi-antigravity and after Antigravity-Manager with Hermes Agent | OAuth shim | Anecdotal | [pi-antigravity #154](https://github.com/Rahularya01/pi-antigravity/issues/154); [Antigravity-Manager #3990](https://github.com/lbjlaq/Antigravity-Manager/issues/3990) |
| 2026-11-17 | Low-usage official-CLI user banned, suspects a custom agent config | Unknown | Anecdotal (Google collaborator replied with appeal steps only) | [antigravity-cli #1597](https://github.com/google-antigravity/antigravity-cli/issues/1597) |
| 2026-11-17 | Forum account badged "Google" gives appeal process: 48–72h, one-time remediation, revoke OAuth | Process | Confirmed | [forum](https://discuss.ai.google.dev/t/my-google-antigravity-account-was-disabled/200388) |
| 2026-11-20 | Family-group accounts reported suspended after one member's 9Router use | OAuth proxy, spillover | Anecdotal | [forum](https://discuss.ai.google.dev/t/multiple-google-family-group-accounts-suspended-after-antigravity-oauth-violation-request-for-individual-review/202989) |
| 2026-11-20 | Google's Logan Kilpatrick, replying to a request to allow the subscription in any harness: "December 2nd we take the first step" | Future policy (unspecified) | Confirmed (X) | [X](https://x.com/OfficialLoganK/status/2123657759896007035) |
| 2026-11-23 | A prominent developer summarizes: official binary allowed, "fake antigravity shim" not | Community reading | Anecdotal | [X](https://x.com/theo/status/2124665075638411641) |
| 2026-11-28/29 | Whole Google account disabled ("multiple other accounts… bot"), restored next day. Google: caused by "account inactivity and trial activation", "not Antigravity usage". Kilpatrick: "we will fix, you have my word" | Fraud signals | Confirmed (Google posts) + Anecdotal | [X ban](https://x.com/itsnoahd/status/2126815531189596363); [X restore](https://x.com/itsnoahd/status/2127063986550034473); [Google engineer](https://x.com/_mohansolo/status/2127065492393431175); [Kilpatrick](https://x.com/OfficialLoganK/status/2126866427235934325); [HN](https://news.ycombinator.com/item?id=50687973) |

A secondary roundup with the same conclusions, useful but not primary: [Flavio Copes, Nov 29, 2026](https://flaviocopes.com/google-ai-account-bans/).

---

## 6. Open questions (where the terms are silent or ambiguous)

1. **What "not supported under consumer plans" means.** The FAQ uses it for wrapping `agy` and for account rotation. §6 uses "breach". Whether "not supported" leads to suspension isn't stated in the terms. Semi-official forum replies say it does.
2. **Where "direct scripting" ends and "wrapping inside applications" begins.** A shell loop or CI job calling `agy -p` is fine. A custom desktop app, an orchestrator, or an LLM agent calling `agy -p` is not clearly placed. Google's docs and forum replies support `agy acp` clients only for single-user, interactive use. A custom ACP client that runs many unattended sessions on one account isn't addressed.
3. **Which "account" an Antigravity ban hits.** The terms say "Antigravity and/or Gemini CLI accounts". A Google engineer promised (Sep 3, 2026) to clarify that it means the Antigravity account. As of Nov 29, 2026 the terms text still reads "Antigravity and/or Gemini CLI accounts". The ToS separately keeps the right to delete the Google Account.
4. **Family spillover.** No document explains whether one member's violation can affect other family accounts. Reports say it has.
5. **What changes on December 2, 2026.** Google said "December 2nd we take the first step" about using the subscription in other harnesses. The details are unknown. Until antigravity.google/terms and the FAQ change, treat the current text as in force. (The Gemini Apps Privacy Hub already shows "Last updated: December 2, 2026". Its visible changes concern Gemini for macOS, not harnesses.)
6. **Thresholds.** Exact quotas and abuse thresholds aren't published ("exist to prevent abuse", "subject to modification").
7. **Round-the-clock use.** Not addressed in the terms.
8. **Sharing a login with permission.** No explicit ban found. The "personal" software license and forum statements that plans are "licensed per user" point against it.
9. **VPNs.** Never mentioned. Only "misrepresenting who you are" and region association apply.
10. **Benchmarks.** Publishing comparisons isn't addressed. Using outputs to *develop* other AI technology is banned, and where evaluation becomes development isn't defined.
11. **"Our safety and bug testing programs."** Not defined in the ToS, and the AI VRP reportedly excludes jailbreaks.
12. **Ownership.** Google "won't claim ownership". Whether the user holds copyright in AI output isn't addressed (it's a question of national law).
13. **Watermarks.** No rule found on removing SynthID or visible AI marks from your own outputs.
14. **Refunds during a product suspension.** Not addressed beyond "the refund policy will apply".
15. **Jules.** Its own terms page (jules.google.com/terms) renders with JavaScript and returned no readable text. Per Google's service list, Jules runs on the Google ToS + Prohibited Use Policy. Jules-specific rules on API or CLI automation weren't verified.
16. **Stale Gemini CLI docs.** The Gemini CLI quota page still lists "Google AI Pro 1,500 requests" and "Google AI Ultra 2,000 requests" per day. The Code Assist deprecation page says consumer subscription logins stopped on June 18, 2026. The deprecation notice is newer and more specific.

---

## 7. Sources

### Primary (Google), fetched 2026-11-29
- Google Terms of Service (US), effective July 30, 2026: https://policies.google.com/terms
- Generative AI Prohibited Use Policy, Dec 17, 2024: https://policies.google.com/terms/generative-ai/use-policy
- Generative AI Additional Terms (archived, no longer apply), Aug 9, 2023: https://policies.google.com/terms/generative-ai
- List of services & service-specific additional terms: https://policies.google.com/terms/service-specific
- Google One Additional Terms of Service, Oct 1, 2026: https://one.google.com/terms-of-service
- Gemini Apps Privacy Hub (hub Dec 2, 2026; notice Nov 16, 2026): https://support.google.com/gemini/answer/13594961
- Gemini Apps limits & feature availability: https://support.google.com/gemini/answer/16275805
- Where you can use the Gemini web app: https://support.google.com/gemini/answer/13575153
- Google Antigravity Additional Terms of Service: https://antigravity.google/terms
- Antigravity FAQ: https://antigravity.google/docs/faq (markdown: https://antigravity.google/docs/faq.md)
- Antigravity Plans: https://antigravity.google/docs/plans
- Antigravity Pricing: https://antigravity.google/pricing
- Antigravity ACP (CLI): https://antigravity.google/docs/cli/acp
- Antigravity ACP (other editors): https://antigravity.google/docs/ide/extensions/acp
- Antigravity Headless mode: https://antigravity.google/docs/cli/headless
- Antigravity Pay As You Go: https://antigravity.google/docs/pay-as-you-go
- Antigravity for Google Workspace accounts: https://antigravity.google/docs/workspace
- Antigravity changelog: https://antigravity.google/docs/changelog
- Gemini CLI terms and privacy: https://geminicli.com/docs/resources/tos-privacy/ and https://github.com/google-gemini/gemini-cli/blob/main/docs/resources/tos-privacy.md
- Gemini CLI quotas and pricing: https://github.com/google-gemini/gemini-cli/blob/main/docs/resources/quota-and-pricing.md
- Gemini Code Assist consumer accounts deprecation (updated 2026-10-09): https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals
- Gemini Code Assist terms index (updated 2026-10-09): https://developers.google.com/gemini-code-assist/resources/privacy-notices
- Jules limits and plans: https://jules.google/docs/usage-limits/ ; Jules FAQ: https://jules.google/docs/faq/
- Gemini API Additional Terms, effective Mar 23, 2026: https://ai.google.dev/gemini-api/terms (redirects to https://aistudio.google.com/docs/terms)
- Your account is disabled (Google Account Help): https://support.google.com/accounts/answer/40695
- Google Privacy & Terms FAQ (region association): https://policies.google.com/faq
- Google One family sharing: https://support.google.com/googleone/answer/9004015
- Use Google AI Ultra benefits: https://support.google.com/googleone/answer/16286513

### Google statements (official channels)
- Gemini CLI discussion #20632, "Addressing Antigravity Bans & Reinstating Access" (Feb 27, 2026): https://github.com/google-gemini/gemini-cli/discussions/20632
- Google DeepMind engineer on ban scope (Sep 3, 2026): https://x.com/_mohansolo/status/2095529407033000260
- Google DeepMind engineer on the Nov 28 case (Nov 29, 2026): https://x.com/_mohansolo/status/2127065492393431175 and https://x.com/_mohansolo/status/2126853776158106052
- Logan Kilpatrick (Google): https://x.com/OfficialLoganK/status/2123657759896007035 ; https://x.com/OfficialLoganK/status/2126866427235934325 ; https://x.com/OfficialLoganK/status/2126880865867501939
- Google-badged forum replies: https://discuss.ai.google.dev/t/134373 ; https://discuss.ai.google.dev/t/200388
- Google collaborator reply on the official CLI repo: https://github.com/google-antigravity/antigravity-cli/issues/1597

### Semi-official (forum support accounts not badged "Google")
- https://discuss.ai.google.dev/t/190436 (two paid accounts, manual switch)
- https://discuss.ai.google.dev/t/192027 (T3 Code / ACP; "we do suspend…")
- https://discuss.ai.google.dev/t/200536 (multi-account concurrency; single-account parallelism)
- https://discuss.ai.google.dev/t/198956 and https://discuss.ai.google.dev/t/202989 (appeal process)

### Press
- VentureBeat, Feb 23, 2026: https://venturebeat.com/orchestration/google-clamps-down-on-antigravity-malicious-usage-cutting-off-openclaw-users
- The Register, Feb 23, 2026: https://www.theregister.com/2026/02/23/google_antigravity_compute_burden/
- The Register, Oct 7, 2025 (AI VRP): https://www.theregister.com/2025/10/07/google_ai_bug_bounty/
- 404 Media, Dec 10, 2025: https://www.404media.co/a-developer-accidentally-found-csam-in-ai-data-google-banned-him-for-it/
- OECD AI incident entry: https://oecd.ai/en/incidents/2026-02-23-ce89
- Wikipedia, Google Antigravity: https://en.wikipedia.org/wiki/Google_Antigravity

### User reports and community (anecdotal)
- Forum: https://discuss.ai.google.dev/t/124508 ; https://discuss.ai.google.dev/t/197943 ; https://discuss.ai.google.dev/t/200651
- GitHub: https://github.com/cheaper-inference/OmniRoute/issues/19266 ; https://github.com/lbjlaq/Antigravity-Manager/issues/3990 ; https://github.com/lbjlaq/Antigravity-Manager/issues/3724 ; https://github.com/Rahularya01/pi-antigravity/issues/154 ; https://github.com/decolua/9router/issues/5759 ; https://github.com/Wei-Shaw/sub2api/issues/8696 ; https://github.com/anthonyhaussman/opencode-agy-auth/issues/223 ; https://github.com/NoeFabris/opencode-antigravity-auth/issues/621 ; https://github.com/google-antigravity/antigravity-cli/issues/927 ; https://github.com/google-gemini/gemini-cli/issues/29869 ; https://github.com/google-gemini/gemini-cli/issues/30320 ; https://github.com/jenslys/opencode-gemini-auth/issues/50 ; https://github.com/shekohex/opencode-google-antigravity-auth/issues/39
- Hacker News: https://news.ycombinator.com/item?id=50687973 ; https://news.ycombinator.com/item?id=49548452 ; https://news.ycombinator.com/item?id=47595971
- X: https://x.com/itsnoahd/status/2126815531189596363 ; https://x.com/itsnoahd/status/2127063986550034473 ; https://x.com/theo/status/2124665075638411641 ; https://x.com/GergelyOrosz/status/2095453567955968398
- Secondary roundup: https://flaviocopes.com/google-ai-account-bans/

### Sources I could not read
- Reddit (r/LegalAdviceUK post behind the Apr 2026 family-ban story): blocked for automated access. Only the HN discussion was read.
- Jules terms page (jules.google.com/terms): renders with JavaScript, no readable text.
- Google AI VRP rules page (bughunters.google.com): renders with JavaScript. The Register's quotes were used instead.
- Wayback Machine copies of antigravity.google/terms: render with JavaScript, so I could not date when §6's current wording appeared.
- 404 Media article: partly paywalled. Only the free preview was read.
- X posts were read through a public mirror API (api.fxtwitter.com), not x.com directly.

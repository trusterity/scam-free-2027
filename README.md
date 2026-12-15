<p align="center">
  <a href="https://trusterity.io/?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027&utm_content=header-logo"><img src="assets/brand/trusterity-logo.png" width="72" alt="Trusterity"></a>
</p>

<h1 align="center">Scam-Free 2027</h1>

<p align="center">
  <b>Five small gifts and one big one, from the <a href="https://trusterity.io/?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027&utm_content=header">Trusterity</a> team.</b><br>
  Free scam checks for your AI agent. Stay scam-free all year.
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/hnbgfnkbjmblajmfifcpkdlnmddokpki?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027"><img src="https://img.shields.io/badge/%F0%9F%8E%81%20Main%20gift-T-Frame%20for%20Chrome-d93036?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Get T-Frame for Chrome"></a>
  <a href="#the-five-small-gifts"><img src="https://img.shields.io/badge/Small%20gifts-5%20agent%20skills-141414?style=for-the-badge" alt="5 agent skills"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-405ff5?style=for-the-badge" alt="Apache 2.0"></a>
</p>

<p align="center">
  <img src="assets/banners/00-gift-pack-landscape.png" alt="Scam-Free 2027 from the Trusterity team: five small gift boxes and one big red-wrapped gift, T-Frame for Chrome" width="100%">
</p>

---

## 🎁 The main gift: T-Frame for Chrome

<table>
<tr>
<td width="55%">

**T-Frame** checks every email, link and message right where it arrives, in your browser, and explains in plain language when something's wrong: a lookalike sender, a fake login page, a "new bank details" request.

It's the full check. The five small gifts below are about 5% of it.

**Install it for yourself, then for the people who forward you messages asking "is this real?"**: grandparents, parents, kids, your partner, anyone you care for.

<a href="https://chromewebstore.google.com/detail/hnbgfnkbjmblajmfifcpkdlnmddokpki?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027"><b>→ Add T-Frame to Chrome (free)</b></a> · <a href="https://trusterity.io/t-frame?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027&utm_content=main-gift">Learn more</a>

</td>
<td width="45%">
<a href="https://chromewebstore.google.com/detail/hnbgfnkbjmblajmfifcpkdlnmddokpki?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027"><img src="assets/banners/06-main-gift-square.png" alt="The main gift: T-Frame for Chrome" width="100%"></a>
</td>
</tr>
</table>

## The five small gifts

Open-source [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills): plain-text instructions that teach an AI agent (Claude Code and others) how to run a scam check for you. Public data only. **No sign-up, no tracking, nothing calls our servers.**

| | Gift | What it does | Try asking |
|---|---|---|---|
| 1 | **[Domain Twins](skills/lookalike-domain-check/SKILL.md)** | Finds registered lookalikes of your domain (typos, homoglyphs, `xn--` tricks) and flags the new, mail-ready ones | *"Check lookalike domains for example.com"* |
| 2 | **[Inbox Sweep](skills/inbox-phish-sweep/SKILL.md)** | Read-only check of your own mailbox for fake "new bank details", login lures and lookalike senders | *"Sweep my inbox for fake bank-detail emails, last 30 days"* |
| 3 | **[Spoof Test](skills/email-spoofability-check/SKILL.md)** | Grades your SPF, DKIM and DMARC from A to F and writes the fixes | *"Can example.com be spoofed?"* |
| 4 | **[Link X-Ray](skills/link-xray/SKILL.md)** | Shows where a link really goes, without ever opening it | *"Where does this link really go?"* |
| 5 | **[Scam or Not?](skills/scam-message-coach/SKILL.md)** | A calm, plain-language second opinion on odd texts, DMs and calls | *"My dad got this text, is it a scam?"* |

<details>
<summary><b>See what each gift looks like</b></summary>
<br>
<p>
<img src="assets/banners/01-domain-twins-square.png" width="32%" alt="Domain Twins">
<img src="assets/banners/02-inbox-sweep-square.png" width="32%" alt="Inbox Sweep">
<img src="assets/banners/03-spoof-test-square.png" width="32%" alt="Spoof Test">
<img src="assets/banners/04-link-xray-square.png" width="32%" alt="Link X-Ray">
<img src="assets/banners/05-scam-or-not-square.png" width="32%" alt="Scam or Not?">
<img src="assets/banners/07-happy-new-year-square.png" width="32%" alt="Stay scam-free in 2027">
</p>
</details>

## Install in one minute

**Claude Code**

```bash
git clone https://github.com/trusterity/scam-free-2027
cp -r scam-free-2027/skills/* ~/.claude/skills/
```

Then just ask your agent one of the questions above.

**Other agents:** each skill is a single `SKILL.md` file in `skills/<name>/`. Copy it wherever your agent loads skills or instructions from.

## Share the gift

Send it to a colleague, a client, or the family group chat:

<p>
  <a href="https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Ftrusterity%2Fscam-free-2027"><img src="https://img.shields.io/badge/Share%20on-LinkedIn-0a66c2?style=flat-square&logo=linkedin&logoColor=white" alt="Share on LinkedIn"></a>
  <a href="https://twitter.com/intent/tweet?text=Five+free+scam+checks+for+your+AI+agent%2C+a+holiday+gift+from+Trusterity+%F0%9F%8E%81+Plus+the+main+gift%3A+T-Frame+for+Chrome.&url=https%3A%2F%2Fgithub.com%2Ftrusterity%2Fscam-free-2027"><img src="https://img.shields.io/badge/Share%20on-X-141414?style=flat-square&logo=x&logoColor=white" alt="Share on X"></a>
  <a href="https://wa.me/?text=Five%20free%20scam%20checks%20for%20your%20AI%20agent%2C%20a%20holiday%20gift%20from%20Trusterity%20%F0%9F%8E%81%20Plus%20the%20main%20gift%3A%20T-Frame%20for%20Chrome.%20https%3A//github.com/trusterity/scam-free-2027"><img src="https://img.shields.io/badge/Send%20on-WhatsApp-25d366?style=flat-square&logo=whatsapp&logoColor=white" alt="Send on WhatsApp"></a>
  <a href="mailto:?subject=A%20small%20holiday%20gift%3A%20five%20free%20scam%20checks&body=Thought%20you%27d%20like%20this%3A%20five%20free%20scam%20checks%20for%20your%20AI%20agent%2C%20from%20the%20Trusterity%20team.%0A%0Ahttps%3A%2F%2Fgithub.com%2Ftrusterity%2Fscam-free-2027%0A%0AAnd%20for%20family%20who%20don%27t%20use%20AI%20agents%2C%20the%20main%20gift%20is%20T-Frame%20for%20Chrome%3A%0Ahttps%3A%2F%2Fchromewebstore.google.com%2Fdetail%2Fhnbgfnkbjmblajmfifcpkdlnmddokpki%3Futm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Dscamfree2027"><img src="https://img.shields.io/badge/Send%20by-email-ffbc25?style=flat-square&logo=maildotru&logoColor=141414" alt="Send by email"></a>
</p>

Banners for posts are in [`assets/banners/`](assets/banners): square for LinkedIn and Instagram, landscape for X and link previews.

## Privacy

- Skills only **read**. They never send, delete, click or pay.
- Email content stays inside your own agent session. Only **domain names** go out, to public DNS, RDAP and certificate-transparency services.
- Inbox Sweep works only with a mailbox you have connected yourself.

Responsible use: check your own brand, domain and mailbox, or ones you're authorised to protect. See [ACCEPTABLE_USE.md](ACCEPTABLE_USE.md). Found a problem? See [SECURITY.md](SECURITY.md).

## About Trusterity

**[Trusterity](https://trusterity.io/?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027&utm_content=about) secures trust in an AI-driven world.** We protect people, brands and operations from AI-driven fraud, impersonation and disinformation, across email, messengers, the web and voice. Our roots are in more than a decade of digital investigations and OSINT.

| | |
|---|---|
| **[T-Frame](https://trusterity.io/t-frame?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027&utm_content=about)**: prevent | Real-time protection at the point of interaction: messages, links, media and sender identity |
| **Monitor**: detect | Continuous monitoring of brand abuse, fraud campaigns and disinformation across social media, messengers and the web |
| **Investigate**: investigate | Deep digital investigations that connect fragmented signals into full cases |
| **[TrustDefender](https://trusterity.io/trust-defender?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027&utm_content=about)** | Impersonation and scam defence for financial services |

**Free for your company:** [See your real fraud exposure](https://trusterity.io/fraud-exposure-snapshot?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027&utm_content=about): brand impersonation, active scams and leaked credentials tied to your domain, from public sources.

[Website](https://trusterity.io/?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027&utm_content=footer) · [Blog](https://trusterity.io/blog?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027&utm_content=footer) · [Contact us](https://trusterity.io/?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027&utm_content=contact)

---

<p align="center">
  <sub>Apache-2.0. "Trusterity" and "T-Frame" are trademarks of Trusterity; this licence gives no rights to the names or logos.</sub><br>
  <b>Happy holidays, and stay scam-free in 2027. 🎄</b><br>
  <i>The Trusterity team</i>
</p>

# 🎁 Scam-Free 2027

**Five small gifts and one big one, from the Trusterity team.**

> 🎁 **The main gift: [T-Frame for Chrome](https://chromewebstore.google.com/detail/hnbgfnkbjmblajmfifcpkdlnmddokpki?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027).** The full check on every email, link and message, right where it arrives. Install it for yourself, and give it to the people you care for.
>
> 🎁 **The five small gifts** are below: free scam checks for your AI agent.

![Scam-Free 2027](assets/banners/00-gift-pack-landscape.png)

These are open-source [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills): plain-text instructions that teach an AI agent (Claude Code and others) how to run a scam check for you. They use public data only. No sign-up, no tracking, and nothing calls our servers.

| | Small gift | What it does |
|---|---|---|
| 1 | **Domain Twins** · `lookalike-domain-check` | Finds registered lookalikes of your domain (typos, homoglyphs, `xn--` tricks) and flags the new, mail-ready ones |
| 2 | **Inbox Sweep** · `inbox-phish-sweep` | Read-only check of your own mailbox for fake "new bank details", login lures and lookalike senders |
| 3 | **Spoof Test** · `email-spoofability-check` | Grades your SPF, DKIM and DMARC and writes the fixes |
| 4 | **Link X-Ray** · `link-xray` | Shows where a link really goes, without ever opening it |
| 5 | **Scam or Not?** · `scam-message-coach` | A calm, plain-language second opinion on odd texts, DMs and calls |

## Small gifts, not our product

These skills are a small slice, **about 5%**, of what T-Frame checks. We think even 5% saves people from a lot of bad days, so we're giving it away.

The main gift, the full 100%, is **[T-Frame for Chrome](https://chromewebstore.google.com/detail/hnbgfnkbjmblajmfifcpkdlnmddokpki?utm_source=github&utm_medium=readme&utm_campaign=scamfree2027)**. It checks every email, link and message right where it arrives, using many more signals checked together. Install it for yourself, and for the people who ask you to "just have a look at this message": parents, grandparents, kids, partners, anyone you care for.

## Install

Copy a skill's folder into your agent's skills directory:

```bash
git clone https://github.com/trusterity/scam-free-2027 scam-free-2027
cp -r scam-free-2027/skills/* ~/.claude/skills/
```

Then just ask:
- "Check lookalike domains for example.com"
- "Sweep my inbox for fake bank-detail emails from the last 30 days"
- "Can example.com be spoofed?"
- "Where does this link really go? hxxps://…"
- "My dad got this text, is it a scam? …"

## Privacy

- Skills only read. They never send, delete, click or pay.
- Email content stays inside your agent session. Only **domain names** go out, to public DNS, RDAP and certificate-transparency services.
- Inbox Sweep works only with a mailbox you have connected yourself.

## Acceptable use

Check your own brand, domain and mailbox, or ones you're authorised to protect. Don't use these skills to find domains to register for impersonation. See [ACCEPTABLE_USE.md](ACCEPTABLE_USE.md).

## Licence

Apache-2.0. "Trusterity" and "T-Frame" are trademarks of Trusterity. This licence gives no rights to the names or logos.

---

Happy holidays, and stay scam-free in 2027. 🎄 *The Trusterity team*

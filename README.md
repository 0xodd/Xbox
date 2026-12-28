<p align="center">
  <a href="https://xbox.party"><img src="images/banner.png" alt="xbox.party: Xbox gamertag and XUID lookup" width="800"></a>
</p>

<h1 align="center">xbox.party</h1>

<p align="center">
  <strong>Free Xbox gamertag and XUID lookup, with leaderboards, stats and tools.</strong><br>
  Over 300 million Xbox profiles. No account needed.
</p>

<p align="center">
  <a href="https://xbox.party"><strong>Open the site</strong></a> ·
  <a href="https://xbox.party/tools">Tools</a> ·
  <a href="https://xbox.party/guides">Guides</a> ·
  <a href="https://xbox.party/articles">Articles</a> ·
  <a href="https://discord.gg/Hy8mdZQZqd">Discord</a> ·
  <a href="https://www.youtube.com/@XboxLookup">YouTube</a>
</p>

---

## Contents

- [What is xbox.party?](#what-is-xboxparty)
- [Look up a player](#look-up-a-player)
- [Tools](#tools)
- [Leaderboards and stats](#leaderboards-and-stats)
- [Discord bot](#discord-bot)
- [Guides and articles](#guides-and-articles)
- [Privacy](#privacy)
- [Fair use](#fair-use)
- [Common questions](#common-questions)
- [Contact](#contact)

## What is xbox.party?

[xbox.party](https://xbox.party) finds the XUID behind a gamertag, and the gamertag behind a XUID. It also shows how an account compares with every other profile we track.

- **Free:** no sign-up and no ads.
- **Private:** no analytics, no tracking scripts and no cookies of our own.
- **Light:** the site works without JavaScript, on a phone or a computer, in a dark or a light theme.

This repository is the project's public page. It does not contain the source code of the website.

## Look up a player

Type any of these into the search box on [xbox.party](https://xbox.party):

| You have | Example |
|---|---|
| A classic gamertag | `Some Name` |
| A modern gamertag with its number | `Name#1234` |
| A XUID | `2535427361208410` |
| A XUID in hex | `0x000901F52F37F85A` |
| A Floodgate UUID | `00000000-0000-0000-0009-01F52F37F85A` |

The profile shows:

- the gamertag (classic and modern) and the gamerpic
- the XUID in decimal and hex, and as a Floodgate UUID, each with a copy button
- gamerscore, followers and following
- account tier and years on Xbox
- the account's rank among all the profiles we track

## Tools

| Tool | What it does |
|---|---|
| [Gamerscore percentile & goals](https://xbox.party/tools/gamerscore-percentile) | See what share of Xbox players a score beats and how far it is to the next goal |
| [Rarity calculator](https://xbox.party/tools/rarity-calculator) | See how rare a gamerscore, a follower count or years on Xbox are, as 1 in N players |
| [Head-to-head](https://xbox.party/compare) | Put two players side by side, or a squad of up to four |
| [Higher or lower](https://xbox.party/tools/higher-or-lower) | A quick guessing game with Xbox stats and top players |
| [Gamertag generator](https://xbox.party/tools/gamertag-generator) | Get ten gamertag ideas at a time, by style, length or a word of your own |
| [Gamertag checker](https://xbox.party/tools/gamertag-checker) | See whether a name fits Xbox's rules and whether someone already has it |
| [XUID converter](https://xbox.party/tools/xuid-converter) | Convert a XUID between decimal, hex and Floodgate UUID |
| [Bedrock allowlist generator](https://xbox.party/tools/bedrock-allowlist) | Turn up to ten gamertags into an `allowlist.json` for a Minecraft Bedrock server |

<p align="center">
  <img src="images/rarity-calculator.png" alt="The rarity calculator, with boxes for gamerscore, followers and years on Xbox" width="49%">
  <img src="images/gamertag-generator.png" alt="The gamertag generator, with a choice of styles and a list of ideas" width="49%">
</p>

## Leaderboards and stats

- [Highest gamerscore](https://xbox.party/leaderboard/gamerscore)
- [Most followers](https://xbox.party/leaderboard/followers)
- [Most years on Xbox](https://xbox.party/leaderboard/years-on-xbox)
- [Xbox in numbers](https://xbox.party/xbox-stats): statistics over every profile we track

You may quote our statistics. All we ask is a credit and a link back to xbox.party.

## Discord bot

The bot brings the same lookups to Discord. Only the person who runs a command sees the reply.

**[Add the bot to your server](https://discord.com/oauth2/authorize?client_id=1431511891892637706&scope=bot+applications.commands&permissions=0)** (it asks for no special permissions) or [try it in our Discord](https://discord.gg/Hy8mdZQZqd).

<details>
<summary><strong>All commands</strong></summary>

`<q>` can be a gamertag, a XUID in decimal or hex, or a Floodgate UUID.

| Command | What it shows |
|---|---|
| `/xbox profile <q>` | Gamerscore, followers, following, years on Xbox, ranks and XUID |
| `/xbox gamerscore <q>` | Gamerscore with its rank, tier and the next milestone |
| `/xbox rank <q>` | Ranks for gamerscore, followers and years on Xbox |
| `/xbox percentile <q or score>` | The share of players a gamerscore beats |
| `/xbox followers <q>` | Followers, following and follower rank |
| `/xbox tenure <q>` | Years on Xbox, rank and estimated join year |
| `/xbox tier <q>` | Account tier: Gold or Silver |
| `/xbox gamerpic <q>` | The full-size gamerpic |
| `/xbox rarity <q>` | How rare the account is, as 1 in N players |
| `/xbox milestone <q>` | Progress to the next gamerscore milestone |
| `/xbox badges <q>` | The gamerscore clubs the account has earned |
| `/xbox xuid <q>` | Gamertag to XUID and back, in decimal, hex and Floodgate UUID |
| `/xbox uuid <q>` | The Minecraft Floodgate UUID for a gamertag |
| `/xbox compare <a> <b>` | Two players head to head |
| `/xbox leaderboard <board> [page]` | The top players on a board |
| `/xbox top` | The number one player on every board |
| `/xbox stats` | Statistics over every profile we track |
| `/xbox help` | The full list of commands |

</details>

## Guides and articles

**XUIDs and Minecraft**

- [What is a XUID and how do I find mine?](https://xbox.party/guides/what-is-a-xuid)
- [XUID to gamertag](https://xbox.party/guides/xuid-to-gamertag)
- [XUIDs for Minecraft Bedrock and Geyser servers](https://xbox.party/guides/minecraft-bedrock-xuid)
- [XUID formats: decimal, hex and Floodgate UUID](https://xbox.party/guides/xuid-formats)

**Gamertags**

- [How to change your Xbox gamertag](https://xbox.party/guides/how-to-change-your-xbox-gamertag)
- [How to check if a gamertag is taken](https://xbox.party/guides/is-this-gamertag-taken)
- [Classic vs modern gamertags and the # suffix](https://xbox.party/guides/classic-vs-modern-gamertags)
- [Do Xbox gamertags expire after inactivity?](https://xbox.party/articles/do-xbox-gamertags-expire)

**Gamerscore and profiles**

- [What is a good gamerscore?](https://xbox.party/guides/what-is-a-good-gamerscore)
- [How rare is 100,000 gamerscore?](https://xbox.party/articles/how-rare-is-100000-gamerscore)
- [How old is your Xbox account?](https://xbox.party/guides/how-old-is-my-xbox-account)
- [How to make your Xbox profile private](https://xbox.party/guides/xbox-privacy-settings)

See [all guides](https://xbox.party/guides) and [all articles](https://xbox.party/articles).

<p align="center">
  <img src="images/xuid-formats.png" alt="A guide that shows one XUID in decimal, in hex and as a Floodgate UUID" width="70%">
</p>

## Privacy

- We only show **public** Xbox profile information. We do not hold anyone's email address, real name, location, friends list, messages or purchase history.
- We do not log what you search for.
- Your IP address is used only to enforce limits and block abuse, and is kept for about a day at most. Our reverse proxy may also keep standard access logs, only for as long as security and troubleshooting need them.
- Gamerpics load from Microsoft's servers, which may set cookies of their own.
- **You can have your profile removed.** Once we confirm that the account is yours, it is hidden from search, profile pages and leaderboards. See [how to ask for it](https://xbox.party/privacy#removal).

Read the full [privacy policy](https://xbox.party/privacy).

## Fair use

The site is for personal lookups. Each connection has a daily allowance of searches, and bots and scrapers are not allowed. This keeps the site fast and free for everyone, and stops profile data from being copied in bulk.

Read the full [terms of use](https://xbox.party/terms).

## Common questions

<details>
<summary><strong>What is a XUID?</strong></summary>

A XUID (Xbox User ID) is the permanent number Microsoft gives every Xbox account. A gamertag can change, but the XUID never does. Apps, games and servers use it to recognise a player.
</details>

<details>
<summary><strong>How do I find my XUID?</strong></summary>

Search for your gamertag on [xbox.party](https://xbox.party). Your profile page shows your XUID in decimal and hex, and the Floodgate UUID used by Minecraft servers.
</details>

<details>
<summary><strong>Is it safe to share my XUID?</strong></summary>

A XUID is an identifier, not a password. Nobody can use it to sign in to your account.
</details>

<details>
<summary><strong>Can xbox.party find someone's IP address or real name?</strong></summary>

No. The site only has public profile information, such as gamertag, XUID, gamerscore and followers.
</details>

<details>
<summary><strong>Why can't I find a gamertag?</strong></summary>

It may be misspelled, have changed recently or need its number, like `Name#1234`. Our data is a snapshot that we refresh from time to time, so very new accounts and names may be missing. A search by XUID finds any account we have, whatever its current name.
</details>

## Contact

- **Email:** [privacy@xbox.party](mailto:privacy@xbox.party)
- **Discord:** [discord.gg/Hy8mdZQZqd](https://discord.gg/Hy8mdZQZqd)

To have a profile removed, please send an email. Do not post your gamertag or XUID in a public issue.

---

<sub>xbox.party is an independent fan project. It is not affiliated with, endorsed or sponsored by Microsoft or Xbox. Xbox, Xbox Live and related marks are trademarks of Microsoft Corporation. Gamertags and profile information belong to their owners. The design of the site belongs to xbox.party.</sub>

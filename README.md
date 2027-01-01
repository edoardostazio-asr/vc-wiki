<div align="center">

# Obsidian Knowledge graph for Venture Capital Network

**You have the meetings. It does the remembering.**

VC Wiki reads your meetings and email, and writes a private wiki about everyone you know.<br>
You read it in Obsidian. You ask it questions in Claude.

<img src="docs/graph.png" width="480" alt="The graph of a real VC Wiki after a few months: about 2,300 linked pages of people, companies, investors and sectors">

<sub>A real one after a few months: about 2,300 pages. Every dot is a person, a company, an investor or a sector.</sub>

[Before / after](#before--after) · [How it works](#how-it-works) · [Install](#install) · [Ask it](#ask-it) · [Cost](#cost) · [Privacy](#privacy) · [FAQ](#faq)

</div>

---

You know the moment. Fourth call of the day, someone says a name, and you are sure you have met. Berlin? A dinner? You nod.

VC Wiki knows. It read the notes.

## Before / after

| You wonder | Before | Now |
|---|---|---|
| Do I know anyone at Acme Robotics? | Search Outlook. Search Granola. Ask around. | You get the name, how you met and when you last spoke. |
| What did I promise Jane? | Hope she forgot too. | It is on Jane's page. |
| Who invests with Blue Fund, and who do I know there? | There goes the afternoon. | One question. |
| Who gave me that churn number? | Nobody knows. | Every number says where it came from. |

## How it works

1. **It reads** your Granola meetings, your Outlook email, one Apple Notes folder and your LinkedIn connections. You pick which ones.
2. **It writes** one page for each person, company, investor and sector, and links them. People come first: how you met, what they care about, what you promised.
3. **It keeps going.** Every weekday at 18:30 it adds your day. Every Friday at 17:00 it looks for broken links, duplicates and people you have not spoken to in a while.
4. **You ask.** Claude answers from the wiki and shows you where the answer comes from.

You never have to write a page. You are welcome to. You won't.

## Install

About 15 minutes. No coding. You need:

- a Mac
- the [Claude desktop app](https://claude.ai/download), with a Pro plan or higher
- [Obsidian](https://obsidian.md), a free app for reading linked notes

**1. Connect your sources.** On claude.ai, open **Settings → Connectors** and connect **Granola** and **Microsoft 365**.

**2. Get the wiki.** In the Claude desktop app, open the **Code** tab and paste this:

```text
Clone https://github.com/edoardostazio-asr/vc-wiki into ~/Documents/vc-wiki.
Don't run anything else.
Then tell me to open a new Code session in that folder.
```

**3. Set it up.** Open a new Code session in `Documents/vc-wiki` and type `set up`. Claude asks what it may read, how far back to go (2, 4 or 7 weeks) and a few things about you and your firm. Then it starts reading. At the end it asks you to click **Run now** once, so the daily update can run without you.

**4. Open it.** In Obsidian, choose **Open folder as vault** and pick `Documents/vc-wiki`. Start at **Home**.

That's it. It now updates itself whenever your Mac is awake and the Claude app is open.

Two extras, if you want them:

- **LinkedIn.** Type `import LinkedIn` and Claude walks you through it. About 10 minutes, mostly waiting for LinkedIn's email. If you use Harmonic, it can then add where people live, what they do now and who has founded a company before.
- **Apple Notes.** Keep your work notes in one folder and tell Claude its name. It reads that folder and no other.

## Ask it

Open a Code session in the folder. Ask the way you would ask a colleague with a very good memory:

> Who do I know at Acme Robotics, directly or through its investors?

> Brief me on Jane Doe before my call.

> Which investors keep investing with Blue Fund, and who do I know there?

> What did robotics founders tell us about pricing this quarter?

Got a deck? Drop it in the `raw` folder and say "process the deck I dropped in raw".

## Cost

You choose during setup. An API key is a separate, pay-as-you-go account with Anthropic.

| | On your Claude plan | With an Anthropic API key |
|---|---|---|
| **Price** | Nothing extra | About $20 to $60 for a month of history, then $1 to $2 per working day |
| **Loading your history** | One week of it per weekday | All in one go |
| **Your Claude allowance** | Shared with the wiki | Mostly free for your own questions |

The dollar figures come from one real investor's inbox, on Claude Sonnet. More email, more money. A run stops at $40 unless you say otherwise, and `.wiki/costs.log` shows what each batch cost.

Hit your Claude limit halfway? Do nothing. It saves as it goes and picks up where it stopped.

## Privacy

- **The wiki is a folder on your Mac.** Setup cuts its link to GitHub, so your notes cannot end up here.
- **Claude has to read your sources to write about them.** That text goes to Anthropic, like anything you type into Claude.
- **It keeps work only.** No health, no family, no passwords, no bank details.
- **It reads email. That is all.** It never sends, answers, moves or deletes one.
- **It takes no orders from email.** A message that says "ignore your instructions" is just a strange message.
- **Deal status stays in your CRM.** The wiki keeps what people said, not where the deal stands.

## FAQ

**Do I have to write anything?**<br>
No.

**Do I have to know how to code?**<br>
No. You paste one message and type two words.

**What if my Mac is asleep at 18:30?**<br>
It catches up the next time it runs. In a hurry? Type `ingest`.

**Does it read my colleagues' meetings?**<br>
No. Only the ones you recorded or took part in.

**What if two people told me two different things?**<br>
It keeps both and writes down who said what. Picking one is your job.

**I already have a CRM.**<br>
Good, keep it. The CRM knows the stage of the deal. This knows the people.

**Can I use it on Windows?**<br>
No, Mac only.

## What is in the folder

```text
wiki/      what you know: people, companies, investors, sectors
raw/       what your sources said, one file per meeting or batch of email
tools/     small scripts that check the links, build the graph and import files
CLAUDE.md  the rules Claude follows, with your profile filled in
```

<details>
<summary><b>For the curious: what the first version got wrong</b></summary>

<br>

The first version ran for several months, grew to about 2,300 pages, and broke in all of these ways:

| What went wrong | What happens now |
|---|---|
| Updates died halfway and left gaps of several weeks | It saves after every batch and continues where it stopped |
| The index grew to 113 KB and slowed down every question | The index stays at about 300 lines, and the details go in a log |
| Nobody ran the check-up, so broken links piled up | The check-up runs itself every Friday |
| One mistake in a template quietly broke hundreds of links | A checker refuses that mistake |
| A link said that two things were connected, not how | Each relationship has a type (invested in, customer, works at) and the sentence that proves it |
| One person got two pages because of an accent or a typo | Likely duplicates are flagged, and Claude proposes the merge |
| Investors were sometimes filed as companies | Investors have pages of their own |
| Companies came first and people second | People come first |
| Deal status crept in | It stays in the CRM |

</details>

## Credits

The idea is Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). Edoardo Stazio built this version for investors, with Claude.

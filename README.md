<p align="center">
  <img src="images/mascot.png" width="150" alt="Ranni, the MyBenchSpace mascot">
</p>

<h1 align="center">MyBenchSpace</h1>
<p align="center"><b>Lab software I designed and built myself, as a researcher with no programming background, using AI as my development partner.</b></p>
<p align="center"><a href="README.it.md">🇮🇹 Versione italiana</a> · <a href="https://mybenchspace.app">mybenchspace.app</a></p>

---

## Why I built this

I work at the bench. Paper notebooks, Excel sheets for master mixes, freezer boxes tracked in tables
that nobody updates. Off-the-shelf tools were too expensive, too generic or too slow for my daily work.

So I built the tools I needed. I had never written an app before. In **about three months** (September to December 2026)
I learned enough to design, build, test and ship a suite of three connected apps, working with AI
coding assistants (mainly [Claude Code](https://claude.com/claude-code); the first MyLIMS prototype used Gemini and Bolt).

The AI wrote most of the code. **I** decided what to build, how it should behave, what was safe and what was
correct, and I checked it against real lab work.

## The suite

```mermaid
flowchart LR
    B["<b>MyBlot</b><br/>Western blot companion<br/>iOS · Android · Web"]
    N["<b>MyBenchBook</b><br/>Electronic lab notebook<br/>iOS · Android · macOS · Windows"]
    L["<b>MyLIMS</b><br/>Lab inventory & management<br/>Web, on-premise server"]
    B -- "experiment package (.mywb)" --> N
    N -- "inventory cards, live" --> L
    N -- "lab notebooks, delivered as PDF + text" --> L
```

<table>
<tr>
<td width="33%" valign="top" align="center">
<img src="images/mybenchbook-logo.png" height="90" alt="MyBenchBook logo"><br>
<b>MyBenchBook</b><br><sub>electronic lab notebook</sub>
</td>
<td width="33%" valign="top" align="center">
<img src="images/myblot-icon.png" height="90" alt="MyBlot icon"><br>
<b>MyBlot</b><br><sub>Western blot companion</sub>
</td>
<td width="33%" valign="top" align="center">
<img src="images/mylims-logo.png" height="90" alt="MyLIMS logo"><br>
<b>MyLIMS</b><br><sub>lab inventory & management</sub>
</td>
</tr>
</table>

### 📓 MyBenchBook: a notebook that thinks like a researcher
A notebook you can flip through, with real A4 pages: **what you see is exactly what you export** (PDF or editable Word).

- **Voice dictation, fully on-device** (Whisper). The audio never leaves the phone. I tuned the prompt with
  real recordings until it wrote "53 kDa", "20 µg", "4 °C" and gene names correctly.
- **AI tidy-up of notes** (Claude, through my own backend: no API keys inside the app), with monthly quotas per plan.
- **Handwritten notes → structured page**: take a photo of your paper notes and get headings, tables and
  calculation blocks back. Uncertain readings are highlighted, and the AI flags calculations that don't add up.
- **Reaction calculators**: restriction digests, PCR, ligations (insert:vector ratios, fmol of ends; checked
  against the formulas of Promega BioMath), dilutions, plate maps (6–96 wells), gel loading order, master mixes with excess.
  The page stores a **snapshot of the results**, so a notebook never changes on its own if a formula changes later.
- Saved **protocols**, full-text **search** that jumps to the right page, **cloud sync** across devices,
  **labs** with read-only notebook sharing and a PI view.

### 🧪 MyBlot: the Western blot, step by step
Native apps for iPhone (Swift/SwiftUI) and Android (Kotlin), plus a web app (React/TypeScript), all on the same data.
Protein quantification with a standard curve, sample and master-mix volumes, gel lanes, Ponceau photos with
bands, antibodies, exposures. One tap sends the experiment to MyBenchBook as a tidy notebook page.

### 🧊 MyLIMS: where every tube lives
A web LIMS (Python/FastAPI + PostgreSQL + React) for the whole lab: rooms → freezers → racks → boxes →
aliquots, master samples and their lineage, reagent lots and orders, Excel import/export, roles (PI /
researcher / visitor), and a **tamper-evident audit trail** (each log entry is sealed with the previous one's hash).
Built to run on an on-premise lab server, with HTTPS, backups and an installation guide.
MyBenchBook connects to it with a QR code to cite inventory items in experiments and to deliver lab notebooks.

## How I work with AI

The skill isn't typing prompts. It's **running a project** with a very fast, very literal collaborator.

| What I do | Why |
|---|---|
| **Write the spec first**: a reference document for each app, and a clickable HTML prototype before any code | The AI builds what you describe, so the description must be right |
| **Keep a project memory** (`CLAUDE.md` + a handoff file): every product decision, with its reason | Each AI session starts fresh; decisions must not get lost or silently undone |
| **Ask for tests on everything**, and never accept "done" without them | ~1,400 automated tests let me change things without breaking what works |
| **Verify with reality**, not with the AI's word | Real audio for dictation, Word itself for the .docx export, published formulas for calculators, two real devices for sync |
| **Own the security and privacy decisions** | No secret keys in the apps, row-level security on every table, audio stays on the device, privacy policy updated *before* adding a provider |
| **One API contract shared between apps**, changed only in one place | Three apps written in five languages stay compatible |

<details>
<summary><b>Example: a few lines from the project memory</b> (translated)</summary>

> - Every experiment always has a date. If the user doesn't choose one, use today's date; it can be changed.
> - Every experiment starts on a new A4 page. The notebook view shows the pages of the generated PDF:
>   what you see is what you export.
> - Never call paid LLM APIs directly from the app, never put secret keys in the app.
> - The audio never leaves the device; only text goes to the backend.
> - Calculations: the page stores the inputs **and a snapshot of the results**, so editor, PDF and Word always
>   show the same numbers even if a formula changes one day (notebook integrity).
> - **Text is the most important part of the app**: writing and editing UX comes first.

</details>

## In numbers

| | |
|---|---|
| ⏱️ Time | ~3 months, alongside lab work (Sep → Dec 2026) |
| 📱 Platforms | iOS, Android, macOS, Windows, web |
| 🧑‍💻 Languages & frameworks | Dart/Flutter, Swift/SwiftUI, Kotlin/Compose, TypeScript/React, Python/FastAPI, SQL |
| 🗂️ Code | ~175,000 lines across 6 repositories, 500+ commits |
| ✅ Tests | ~1,400 automated tests |
| ☁️ Backend | Supabase (Postgres + row-level security, Edge Functions in Deno), on-device Whisper, Claude API |
| 🌍 Languages | English and Italian throughout, including emails and legal pages |

## Screenshots

MyBenchBook on iPhone (demo data):

<table>
<tr>
<td align="center"><img src="screenshots/00-library.png" width="230"><br><sub>Library</sub></td>
<td align="center"><img src="screenshots/02-editor.png" width="230"><br><sub>Writing an experiment</sub></td>
<td align="center"><img src="screenshots/04-a4-page.png" width="230"><br><sub>The same page as A4 (= the PDF)</sub></td>
</tr>
<tr>
<td align="center"><img src="screenshots/03-calculator.png" width="230"><br><sub>Restriction digest with master mix</sub></td>
<td align="center"><img src="screenshots/05-plate.png" width="230"><br><sub>24-well plate layout</sub></td>
<td align="center"><img src="screenshots/07-search.png" width="230"><br><sub>Search across notebooks</sub></td>
</tr>
<tr>
<td align="center"><img src="screenshots/06-dictation.png" width="230"><br><sub>On-device dictation</sub></td>
<td align="center"><img src="screenshots/01-welcome.png" width="230"><br><sub>Welcome</sub></td>
<td></td>
</tr>
</table>

MyBlot on iPhone (demo data):

<table>
<tr>
<td align="center"><img src="screenshots/myblot-01-experiment.png" width="230"><br><sub>An experiment, section by section</sub></td>
<td align="center"><img src="screenshots/myblot-02-master-mix.png" width="230"><br><sub>Master mix: volumes per tube</sub></td>
</tr>
<tr>
<td align="center"><img src="screenshots/myblot-03-gel.png" width="230"><br><sub>Gel and loading order</sub></td>
<td align="center"><img src="screenshots/myblot-04-antibodies.png" width="230"><br><sub>Antibody catalog</sub></td>
</tr>
</table>

MyLIMS in the browser (demo lab with invented data):

<table>
<tr>
<td align="center"><img src="screenshots/mylims-01-locations.png" width="400"><br><sub>Rooms, freezers, racks and boxes</sub></td>
<td align="center"><img src="screenshots/mylims-03-tube.png" width="400"><br><sub>A tube: where it is, where it comes from</sub></td>
</tr>
<tr>
<td align="center"><img src="screenshots/mylims-02-registry.png" width="400"><br><sub>Sample registry</sub></td>
<td align="center"><img src="screenshots/mylims-04-reagents.png" width="400"><br><sub>Reagents with lots and expiry dates</sub></td>
</tr>
<tr>
<td align="center" colspan="2"><img src="screenshots/mylims-05-audit.png" width="600"><br><sub>Audit trail with a tamper-evident chain of seals</sub></td>
</tr>
</table>

## Source code

The apps are a product in progress (beta testing with lab colleagues), so their repositories are private.
**I'm happy to walk through the code, the project memory and the apps themselves in an interview or a screen share.**

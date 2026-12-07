<p align="center">
  <a href="https://youtu.be/Sd06mvBdHYs"><img src="docs/media/banner.png" width="100%" alt="A mosaic of a gladiator charging across the arena, beside a golden eagle in a laurel wreath and the title ROMA. The picture opens a recorded session on YouTube."></a>
</p>

# Roma: a text RPG of ancient Rome, narrated by a local AI

Make a Roman and play their story in the late Republic. Each turn you pick an action from a row of verbs and name
its target, and an AI model on your own PC tells you what happens. The game's code rolls the dice and keeps every
number: health, coin, time and the fight.

**[Watch a 51-second session](https://youtu.be/Sd06mvBdHYs)** (to play it yourself you need Node.js, Ollama and a 5 or 9 GB model
on your PC: [Run it](#run-it))

<p align="center">
  <a href="#what-is-in-it">What is in it</a> ·
  <a href="#how-a-turn-works">How a turn works</a> ·
  <a href="#built-with-ai">Built with AI</a> ·
  <a href="#what-was-measured">What was measured</a> ·
  <a href="#what-is-not-done-or-not-tested">What is not done</a> ·
  <a href="TODO.md">Playtest notes</a>
</p>

<p align="center">
  <b>5</b> character paths · <b>7</b> attributes · <b>8</b> action verbs · <b>2</b> local AI models · <b>3</b> days to build
</p>

<p align="center">
  <img src="docs/media/gameplay.gif" width="100%" alt="A new gladiator named Marcus Varro asks the lanista to put him in today's games. The turn is sent, the model's wait is cut, and the dice lines and the lanista's answer appear. Health, energy, coin and the seven attributes are in the sidebar.">
</p>
<p align="center">
  <img src="docs/media/shot-2-opening.png" width="32%" alt="The opening scene on the training sands of a gladiator school. Under the story are the verb buttons: Attack, Go, Talk, Examine, Take, Pay, Rest and Other.">
  <img src="docs/media/shot-8-dice.png" width="32%" alt="A Talk turn to persuade the lanista. A Strength check against 14 rolled 20, a success. A Charisma check against 14 rolled 8, a failure.">
  <img src="docs/media/shot-6-map.png" width="32%" alt="The map of Rome on a scroll, with the player's place marked at the Ludus Magnus.">
</p>

I designed and playtested it; Claude Code wrote the code. It was built in 3 days, 15 to 17 June 2026, in
TypeScript with React, Express and Ollama.

## What is in it

- **Character creation:** a name, age, ancestry, looks and a backstory; one of five paths (gladiator, senator,
  legionary, merchant, freedman) or your own; seven attributes with Roman names, after Fallout's SPECIAL; up to
  two special abilities.
- **Verb buttons:** Attack, Go, Talk, Examine, Take, Pay, Rest, and Other for anything else. In a fight the row
  changes to Attack and Flee, and on the road to Press on, Make camp and Turn back.
- **Fights run by the code:** initiative, hits, armour and health on both sides. Foes are put together from parts
  (species, origin, rank, gear, role), and the fallen drop their gear.
- **A world the code keeps:** travel in stages that cost time and energy, rest that turns the day, paid services
  from a price table, and an enslaved gladiator who cannot walk out of the school.
- **A character sheet** with equipment that changes your attributes, armour and how much you can carry.
- **A journal** of the places you visited and the people you met, with one short paragraph for each day.
- **Maps:** the map of Rome and of the Roman world with a you-are-here marker, and a small text map of where you
  stand.

## How a turn works

The model writes the story, and the code rolls the dice and changes the numbers.

1. You pick a verb and type its object, for example Talk: "Gaius the lanista, about today's games".
2. The model lists the checks the action needs. The code rolls them and shows the dice.
3. For an action under Other, the model proposes what changes (coin, items, place), and the code accepts only what
   the rules allow. Travel, rest, paid services and fights skip this step: the code resolves them itself.
4. The model narrates the result, and the story streams in word by word.

Each verb maps to one action in the code, so the model never has to guess whether you meant to fight or to pay.
An exploratory verb such as Talk or Examine cannot spend your coin or change your pack.

## Built with AI

I decided what the game is and how it plays, played it and chose what changed next. Claude Code, an AI coding
agent, wrote the code.

**The numbers.** Read from Claude Code's chat logs with [ccusage](https://github.com/ccusage/ccusage) 20.0.46.

| | |
|---|---|
| Claude Code chats in the logs | 3 (15 prompts), on 16 and 17 June 2026 |
| Models | Opus 4.8, with Haiku 4.5 inside two of the chats |
| Cost at API prices (an estimate by ccusage, not a bill) | $76.46 |

The repository has 18 commits and 6,960 lines of TypeScript in 35 files. The logs do not cover all the work:
nothing is logged for 15 June, the day of 9 of the 18 commits, or for the chat that built the world simulation
early on 16 June.

**How a change was made**, from the chat of 17 June:

1. **Playtest.** Claude Code started the game and I played it.
2. **Findings.** My notes went into [TODO.md](TODO.md), each with its cause found in the code and the save file.
3. **The next change.** I picked the finding behind several others: the model misread typed actions, so a fight
   or a bribe could go wrong. The fix was the verb buttons, so the player says what they mean.
4. **Build and check.** Claude Code built it on a branch, played it against the model (an attack on a guard
   opened a real fight, and Flee ended it) and checked that both halves compile.
5. **Merge.** It went into `main` as pull request #5.

On 16 June, when Claude Code started on a list of fixed enemies, I stopped it and asked for foes put together from
parts.

## What was measured

Turn times on one PC with an RTX 4060 (8 GB), on 7 December 2026, by a script that plays through the game's own
API. Each model ran 10 turns in one game (Talk 3, Examine 3, Go 2, Rest 1, Other 1), timed from the request to the
last word.

| | Qwen2.5 14B (the default) | Llama 3.1 8B (`start-fast.bat`) |
|---|---|---|
| Opening scene, model not loaded | 43.8 s | 32.3 s |
| Opening scene, model loaded | 33.8 s | 10.1 s |
| Turn, median (fastest to slowest) | 34.0 s (25.5 to 62.1) | 12.5 s (9.4 to 21.1) |
| First word of a turn, median | 11.8 s | 6.2 s |
| Turns finished | 10 of 10 | 10 of 10 |

The 14B model fits only partly in 8 GB of video memory, and the rest runs on the CPU. One run per model, so the
spread between runs is not known.

## What is not done or not tested

- There are no automated tests. The only check is the TypeScript compiler on both halves.
- 11 findings of the first playtest are open in [TODO.md](TODO.md), beside 10 planned features. Among them: the ancestry list takes any text,
  an enslaved background is marked free, the starting kit is not equipped, gold can change without a message,
  guards keep "approaching", and the map marker can sit in the wrong place.
- The story does not always follow the dice. In recordings of December 2026 the lanista agreed after a failed
  Charisma check, and the story ended a sparring bout while the sidebar still showed the fight. A Talk once rolled
  a Strength check.
- The game shows only the two maps from `art/`. The 25 loading screens and the logo are not used in it.
- It has run on one Windows PC only.

## Where things are

| Path | What it holds |
|---|---|
| [shared/](shared/) | the rules both halves use: attributes, items, enemies, prices, places on the map |
| [server/src/](server/src/) | the game master: the turn's stages, the code that resolves travel, rest, services and fights, saves, the link to Ollama |
| [client/src/](client/src/) | the screens: character creation, the story, the sidebar, the character sheet, the journal, the maps |
| [art/](art/) | the two maps the game shows, the logo and 25 loading screens |
| [docs/media/](docs/media/) | the pictures on this page |
| [TODO.md](TODO.md) | the playtest findings and the backlog |
| `start.bat`, `start-fast.bat` | start the game on Windows with the default or the faster model |

## Run it

<details>
<summary><strong>What you need and the commands</strong></summary>

<br>

1. Install [Ollama](https://ollama.com) and pull a model: `ollama pull qwen2.5:14b` (9.0 GB, the default) or
   `ollama pull llama3.1:8b` (4.9 GB, faster).
2. Install Node.js 20 or newer.
3. In this folder:

```
npm install
npm run dev
```

4. Open <http://localhost:5173>. The API runs on port 3001.

On Windows, after `npm install`, `start.bat` or `start-fast.bat` starts the game with the default or the faster
model. Settings, by
environment variable: `GM_MODEL` (the Ollama model, default `qwen2.5:14b`), `GM_NUM_CTX` (the model's context,
default 8192), `OLLAMA_HOST` (default `http://127.0.0.1:11434`), `SERVER_PORT` (default 3001). Saved games are in
`server/saves/`. To check the code without the model:
`npx tsc --noEmit -p server/tsconfig.json` and `npx tsc --noEmit -p client/tsconfig.json`.

</details>

## Credits

- **Ianis Tutunaru:** the design and the playtests; the 25 loading screens, made with Midjourney.
- **Claude Code** (Anthropic): the code.
- **Logo and the three maps:** made with ChatGPT's image generator.
- **AI models:** Qwen2.5 14B (Apache 2.0) and Llama 3.1 8B (Llama 3.1 Community License), run by
  [Ollama](https://github.com/ollama/ollama) (MIT). Ollama downloads them; they are not in this repository.
- **Libraries:** React, Express, Vite, Tailwind CSS, nanoid and the ollama package (MIT), TypeScript (Apache 2.0).
  npm installs them.
- **Fonts:** Cinzel and EB Garamond (SIL Open Font License), from Google Fonts.
- **Attributes:** a Roman version of Fallout's SPECIAL.
- **Trailer music:** "Cantus Firmus Monks" by Doug Maxwell, Media Right Productions, from the YouTube Audio
  Library. The dice sound is my own recording.

The code is under the GPL 3.0 licence: [LICENSE](LICENSE). The libraries, the models and the fonts keep their own
licences.

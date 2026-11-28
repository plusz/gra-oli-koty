# Can an 8-year-old make a video game?

Spoiler: yes. Today the only real limit is imagination — plus a small amount of adult scaffolding to show *where* to dictate ideas to an AI and *what* questions to ask.

This is the story of **Kociorożec** (roughly *Caticorn* — a cat with a unicorn horn), a browser game designed by my 8¾-year-old daughter Ola and built in a single evening with an AI coding assistant. You can play it right now: **[olaitata.pl/gra](https://www.olaitata.pl/gra/)**.

## It started with a pencil sketch

Ola drew a page full of ideas: a caticorn lounging on a striped pillar, clouds, balloons, a big rainbow with a star on top, a row of little stars underneath (a power bar, obviously), and an entire food menu — donut-cat, pizza-cat, burger-cat.

![The original sketch](IMG_7620.JPG)

She also dictated the rules:

- the caticorn jumps on clouds and collects cat food (points) and stars,
- stars charge up a bar — click a star and the cat can *fly*,
- the board scrolls left-to-right — *"the opposite of normal"*, please,
- if the cat touches a rainbow, it slides down and loses.

## How we built it

**Prototype first.** I described the sketch and the rules to an AI coding agent, and within minutes we had a playable single-file game: HTML5 canvas, vanilla JavaScript, no frameworks, no build step. Keyboard controls only — it's a kids' game.

**Then the real game design began — the iteration loop.** Every version went straight to the customer (Ola) for acceptance testing, and the feedback came back fast and brutally honest:

- *"The clouds aren't arranged so you can jump between them."* → we replaced random cloud placement with a generator that always produces a jumpable chain — max one level up or down per hop.
- *"The rainbow should only appear sometimes — as a wrong cloud."* → the permanent rainbow floor became occasional rainbow-striped **trap clouds**. Land on one and the cat slides down — but a collected star can rescue it mid-slide. That single change turned the star bar into an insurance mechanic, which is genuinely clever game design for an 8-year-old.
- *"Cats don't eat hamburgers."* → the menu was corrected to what cats actually eat in cartoons and pet-food ads: a fish, a bowl of milk, a drumstick, and a bowl of kibble.
- *"Too hard."* → more treats, gentler thresholds. *"Too easy now."* → thresholds back up. Playtest, feedback, repeat — the classic loop, just compressed into one evening.

**New levels.** Points unlock new realms (at 12, 25, 35, 50, 75 and 100 points). Since our family makes the *Zwierzęta Detektywi* (*Animal Detectives*) audiobooks, the realms borrowed from that world: the Detectives' Jungle (with a giraffe peeking over the grass and a lion hiding in the bushes, plus his beloved +3-point steak), a Lake realm where fish leap out of the water, an Icy Cliff with slippery frozen clouds, a Night realm with fireflies and flying pumpkins — and two bonus realms for high scorers.

**Publishing.** GitHub for the code, DreamHost for hosting, a favicon, Open Graph tags so Facebook shows a screenshot when sharing the link, plus a version number in the footer and cache-control headers so nobody is stuck on an old build.

![Gameplay](Screenshot%202026-11-28%20at%2020.48.28.png)
![Game over screen](Screenshot%202026-11-28%20at%2020.48.34.png)

## Who did what, honestly

- **Ola** — creative director: the concept, the art direction, the mechanics, the difficulty verdicts, and every veto. She even insisted on the footer credit, which now reads *(c) 2026 — Ola, age 8¾ — I used AI*. Honest authorship.
- **Me** — facilitator: typed her ideas into prompts, asked follow-up questions, handled the hosting plumbing.
- **AI** — implementation: drawing the cat, the physics, the realms, the sounds. Ola never wrote a line of code and never needed to.

## And one detail I'm proud of

Everything runs **offline in the browser**. No accounts, no tracking, no analytics, no data collected anywhere. The only thing the game stores locally is a small timer: after 10 minutes of playing it gently reminds the player that sitting too long at a computer isn't healthy, and enforces a 30-minute break before the next round. The game takes care of its player.

So — can an 8-year-old make a game? She just did. Try it and tell us: **how many points did you get?**

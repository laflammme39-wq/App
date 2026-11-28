# Spot Kick

A daily soccer trivia penalty shootout. It is a static page with no build step and no server.

## Rules

- Every day brings a new shootout against a new (fictional) rival team, and everyone gets the same questions that day.
- Type the answer to each question. Small typos, accents, "FC"/"the" and number words are all forgiven.
- **A correct answer means a goal.** You pick a spot in the goal (3×3 grid) and a shot type: Power, Placed, Curler or Panenka.
- **A wrong answer or a skip means a miss.** The kick is saved, goes wide, goes over or hits the woodwork.
- **The rival's kicks:** you're in goal and get a question for a chance to save it. Answer right and you pick a dive (left, centre or right); if they shoot that way, you save it. Answer wrong or skip and you're rooted to your line. About 20% of their kicks miss the target anyway. Their kicks are seeded by date, so every player faces the same rival.
- Every round asks two questions (your kick and your save), so a full shootout is 10 questions plus sudden death.
- Each side takes 5 kicks, and the shootout ends early once one side can't catch up. A tie after 5 goes to sudden death.
- Difficulty ramps up across the shootout: rounds 1–2 are easy, 3–4 medium, 5 hard, and sudden death alternates medium and hard.
- One shootout per day. Stats, a win streak, a share card (⚽❌ grid) and a countdown to the next shootout are kept in `localStorage`. Practice mode with random questions opens up after you finish, and it doesn't touch your stats.

## Files

- `index.html`: the whole game in one self-contained file (HTML, CSS, JS and the question bank), so it works however it's opened

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000 --directory shootout
```

To test another day's shootout, add `?date=2026-12-25` to the URL.

## Adding questions

Append entries to the `window.SPOTKICK_QUESTIONS` list near the bottom of `index.html`, in the form `[difficulty, question, answer, "alias|alias"]`. Only use facts that won't change, or pin the question to a date ("in 2023"). The daily questions are chosen from a fixed shuffle of each difficulty pool, so adding questions changes the order of future days.

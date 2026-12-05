# Lesson Review Games

Games and activities for reviewing a lesson with a class, built to run on
a projector. Each page is a single HTML file with no build step and no server
requirements, so the site can be hosted anywhere static files are served,
including GitHub Pages. Open `index.html` to see the list of pages.

There are three kinds of page:

- **Movement games** (Card Flip, Strike a Pose, Color Picker). The teacher
  asks a review question, kids answer by moving to a spot in the room or
  striking a pose, and the page decides what happens next. Everything is
  random each round so kids cannot learn a "safe" spot.
- **Word games** (Word Scramble, Word Search). Vocabulary from the lesson,
  played on the projector or, for Word Search, printed as a worksheet.
- **Teacher tools** (Word Bank, Bingo Card Creator). Pick words and clues by
  lesson and feed them to the games, or print bingo cards.

## Pages

| File | What it is |
| --- | --- |
| `index.html` | Home page that links to every game and activity |
| `cardflip.html` | Card Flip review game (see below) |
| `pose.html` | Strike a Pose review game (see below) |
| `scramble.html` | Word Scramble review game (see below) |
| `wordsearch.html` | Word Search maker and game (see below) |
| `wordbank.html` | Word Bank: choose vocabulary by lesson, download or copy the words for Word Scramble, Word Search or Bingo, print a teacher reference with clues; a teacher prep tool, not shown to kids (`acts-words.html` redirects here) |
| `bingo.html` | Bingo card creator and printer, with ready-made Acts games |
| `sundayschool_colorpicker.html` | Color Picker game with four colors |
| `sundayschool_colorpicker6.html` | Color Picker game with six colors (not linked from the home page; open it by its address) |
| `ding.mp3`, `jeopardy.mp3` | Sounds used by the games |

Settings for each game are saved in the browser with `localStorage`, so they
survive a page reload on the same computer. Nothing is sent anywhere.

## Card Flip

Kids stand by the card they want, and the teacher flips a card to reveal what
it was worth. Cards are shuffled every round, so the value under each card
changes every time.

### Playing a round

1. Ask a question and let the kids pick a card to stand by.
2. Optionally start the timer so they have a fixed time to choose.
3. Click the card the group picked, or press its number key (1 to 4).
   With letter labels, the A to D keys also work.
4. The card flips and shows its value. The other cards flip dimmed so
   everyone sees what they would have been.
5. Click **Next round** or press N or Enter. The cards shuffle and go face
   down again.

**Flip all** (or the F key) turns every card over at once instead of picking
one. Nothing is scored automatically in that case.

### Setup options

Click **Setup** in the top bar.

- **Teams.** Turn on "Play with two teams and keep score" to show a scoreboard
  with two named, colored teams. Each card then belongs to a team, and
  flipping it adds the card's points to that team. The plus and minus buttons
  on the scoreboard adjust scores by hand. With teams off there is no
  scoreboard and each card simply shows how many points it is worth.
- **Cards.** Presets depend on whether teams are on.
  - Without teams: 4 cards worth 0, 1, 2 and 3 points (the default), or
    3 cards worth 1, 2 and 3.
  - With teams: 2 cards worth 1 point each, or 4 cards worth 1 and 2 points
    per team.
  - **Custom** lets you choose 2 to 4 cards and set each card's points
    (0 to 3) and, with teams on, which team it belongs to.
- **Card labels.** Cards are either named colors or gray letters A to D.
  The default colors are yellow, blue, red and green. Click a swatch to change
  a card's color. Picking a color another card already uses swaps the two, so
  no two cards share a color.
- **Sounds.** Turn the ding that plays on every flip on or off.
- **Hints.** Turn off the on-screen prompts such as "Ask a question, let the
  kids pick a card, then flip it" and "Click to flip". Results like
  "Yellow: 2 points" still show.
- **Timer.** An optional countdown shown over the cards while kids walk to
  their spot. You can set the length in seconds, the sound when time runs out
  (buzzer, ding, chime or none), and music during the countdown (Jeopardy
  theme, ticking clock, heartbeat that speeds up, or a game show tune).
  "Cards stay locked until the timer ends" prevents any flip while the
  countdown is running. With it off, flipping a card stops the timer early.
  The space bar starts and stops the timer during the game.

**Reset game** clears both scores and deals a new round. It needs two clicks
within a few seconds so a stray click cannot wipe a game.

The ▲ button at the right of the top bar hides the bar so only the cards
show on the projector. A small **Menu** tab in the top-right corner brings
it back, and the H key toggles it. The choice is remembered.

## Strike a Pose

Cards show body shapes (Pencil, T, X, Y, L, Ball, Tree, Airplane, Chair, Hero,
Teapot, Muscles, Robot, Salute, Sleeping, Zombie, Scarecrow, Flamingo,
Gorilla, Crab and Archer, drawn as stick figures). Kids make the shape they want and hold it, then
the cards flip to show how many points each shape was worth. Points are drawn
at random every round, so a shape that was worth 2 last time may be worth 0
now, and the set of shapes on the cards changes every round too.

### Playing a round

1. Ask a question and let the kids each make one of the shapes on the cards.
2. Optionally start the timer so they have a fixed time to get into position.
3. Click a card, or press its number key (1 to 4), to reveal that shape's
   points. **Flip all** (or the F key) reveals every card at once.
4. Once every card is face up, click **Next round** or press N or Enter.
   A new set of shapes is dealt, face down, with fresh random points.

**New shapes** in the top bar deals a different set of shapes without
revealing anything, in case the current set is not a good fit.

### Setup options

Click **Setup** in the top bar.

- **Shapes.** Tick the shapes that may appear on the cards. Add your own with
  the text box; those show their name in big letters instead of a drawing, and
  the × on their tile removes them again.
- **Cards each round.** 1 to 4 cards. With one card, the kids simply decide
  whether to do that shape. If fewer shapes are ticked than cards, rounds show
  as many cards as there are shapes.
- **Points.** Tick the values a card can be worth, from 0 to 5. Each card
  draws one of the ticked values at random. "Give each shape a different
  value when possible" deals the ticked values out like a hand of cards, so
  two shapes only share a value when there are more cards than values.
- **Card backs.** Colored (yellow, blue, red, green by position) or plain gray.
- **Sounds**, **Hints** and **Timer** work the same as in Card Flip, except
  the timer tells the kids to strike and hold their pose.

The ▲ button hides the top bar and the faint **Menu** tab or the H key brings
it back, as in Card Flip.

## Word Scramble

The letters of a word are shown mixed up in the top half of the screen. The
bottom half has an empty box for each letter of the real word. Click any box
to reveal the letter that belongs there, in any order, until the class guesses
the word, or click **Reveal word** to show the rest at once. Each revealed
letter fades out one matching tile in the scrambled row, so the leftover tiles
are always the letters still to place.

### Playing

- Click a box, or press the space bar to reveal the next hidden letter from
  the left.
- **Reveal word** (or R) shows every remaining letter. The boxes turn green
  once the whole word is showing.
- **Next word** (N, Enter or →) moves on and **◀ Previous** (←) goes back.
  After the last word the list starts over, reshuffled.
- Click **Word 3 of 12** (or press G) to jump to any word by number. The
  picker shows only numbers, never the words, so the class can't see what's
  coming. The word opens with its letters hidden.
- **Mix again** (M) scrambles the same word a different way.
- **Reset** hides every revealed letter so the same word can be played
  again from the start. The scrambled letters stay in the same order.

Phrases work too. Each word in a phrase is scrambled on its own, and
characters like the apostrophe in "Noah's Ark" or the colon in "John 3:16"
are shown in place rather than mixed in. Long phrases shrink to fit the screen.

### Setup options

- **Words.** Type one word or phrase per line, pick a built-in list such as
  "Various words from Acts" from the **Built-in lists…** menu, or click
  **Load CSV file…** to fill the list from a file. While the words are exactly
  a built-in list, a **Word Bank ↗** link in the top bar (and one under the
  word box in Setup) opens the Word Bank in a new tab with those words already
  selected, so the clues and lessons are a click away. The file's first column is used, or every cell
  if the file is a single row. Commas, semicolons and tabs all work as
  separators. Check the list after loading and delete a heading row if there is
  one. Duplicates are skipped.
- **Order.** Shuffle the order of the words, or play them in list order.
- **Letters.** Show the letters in capitals, or as typed.
- **Sounds** and **Hints** turn the reveal sounds and the "Click a box to
  reveal its letter" prompt on or off.

The ▲ button hides the top bar and the faint **Menu** tab or the H key brings
it back, as in the other games.

## Word Search

Type a word list, pick a built-in one, or open a ready-made puzzle, and the
page builds a word search. Play it on the projector, or print it as a
worksheet with an optional answer key.

### Playing on screen

- Click the first letter of a word, then drag to its last letter. The
  highlight follows the pointer and snaps to the nearest straight line, so a
  wobbly drag still works. You can also click letter by letter, or click the
  first letter and then the last one; while the mouse hovers, a faint outline
  previews what the click would select. When the run spells a word from the
  list, forwards or backwards, it is colored in and crossed off the list.
- Clicking a letter that is not in line with the first one starts a new
  selection from there. Clicking the first letter again, or pressing Escape,
  clears the selection.
- Click a word in the list to show where it is. It gets a dashed outline on
  the grid and is crossed off with a "shown" tag. Click it again to hide it.
- The **?** at the end of a word's row is a hint: it draws a pulsing ring
  around that word's first letter on the grid, in the color the word will get
  when found, and tags the row "hint". Click ? again to hide it. The ring goes
  away by itself when the word is found or shown.
- **Show all** reveals every word that has not been found yet. **Start over**
  clears the found and shown words so the same puzzle can be played again; it
  asks for a second click within a few seconds so a stray tap cannot wipe the
  class's progress.
- **New puzzle** (or N) makes a different layout from the same words. To
  keep a layout, see Puzzle files below.
- The status line counts found and shown words separately.

### Printing

Click **Print…** (or P). Choose a title, how many copies of the puzzle page
to print (one per child, up to 60), whether the word list prints under the
puzzle, whether to add a name and date line, and whether to add one answer key
page with the words circled. The dialog says how many pages that comes to
and how tall the printed letters will be. The grid is sized so it and the
word list always share one page; the word list never spills onto a second
sheet. Each copy fills one page and the answer key, if ticked, is the last
page.
Browser printing (Cmd/Ctrl+P) uses the same choices.

### Puzzle files

Every click on **New puzzle**, and every change to the words or settings,
builds a different random grid, so a word list alone will not bring back the
puzzle you printed. Click **Puzzle file…** in the top bar (or S) to keep one:

- **Save this puzzle** downloads a small file holding the words, settings and
  the exact grid. Type a file name first; it starts out as the print title, or
  the name the puzzle was last saved under, and `.wordsearch.json` is added
  for you. Keep the file with the printout.
- **Open a saved puzzle…** replaces the puzzle on screen with the one from a
  file, on any computer, so the screen matches the paper. The file does not
  include found or shown words, so it starts fresh.

- **Built-in puzzles…** opens a ready-made puzzle with a fixed grid, such as
  "Various words from Acts" (15×15, 20 words). Every computer gets the same
  grid, so a printout made anywhere matches the screen without passing a file
  around.

The word list panel shows which file or built-in puzzle the current puzzle
came from, or "Not saved to a file yet".

### Setup options

- **Words.** One word or phrase per line, a built-in list from the
  **Built-in lists…** menu, or **Load CSV file…** as in Word Scramble. With a
  built-in list, the **Word Bank ↗** link opens the clues in a new tab, as in
  Word Scramble. Spaces and punctuation are left out of the grid, so "Noah's Ark"
  is hidden as NOAHSARK. Words need at least two letters and at most 25;
  duplicates are skipped. Up to 40 words.
- **Difficulty.** Easy is a 10×10 grid, Medium 15×15 and Hard 20×20.
  Custom shows a size list from 6×6 up to 25×25. Any grid grows if the words
  will not fit. Grids stop at 25×25 and word lists at 40 words so the puzzle
  and its word list always print together on one page.
- **Directions.** Across, down and diagonal can each be turned on or off, and
  **Backwards** also allows right to left and bottom to top. Filler letters
  are re-rolled so no word appears by accident a second time.
- **Word list.** Sort alphabetically, or keep the order typed.
- **Letters** in lowercase, a **sound** when a word is found, and **hints**
  in the status line can each be turned on or off.

The ▲ button hides the top bar and the faint **Menu** tab or the H key brings
it back, as in the other games.

## Word Bank

A teacher's tool for preparing the word games. It is not meant for the
projector. It holds the vocabulary from the Acts lessons, each word with a
read-aloud clue, grouped by lesson.

- **Pick words.** Choose a lesson from the dropdown, or show all lessons, and
  tick words. Each lesson header has its own "select all" and "clear" links
  and a count. Your selection is remembered on that computer.
- **Selected.** The second tab lists the chosen words with their clues,
  grouped by lesson, with an ✕ to drop one. **Clear selection** beside the
  tabs empties the whole list; it needs a second click within a few seconds.
- **Download word list** saves a CSV with one word per line that loads
  straight into Word Scramble or Word Search. **Copy words** puts the same
  list on the clipboard for pasting into any game's word box, Bingo included.
- **Print reference** prints the selected words with their clues, for the
  teacher to read from during a game. **Download reference** saves the same
  as a CSV with word, clue and lesson columns.
- A link of the form `wordbank.html?words=Ascension,Apostles` opens the page
  with those words selected and the Selected tab showing. That is what the
  **Word Bank ↗** link in Word Scramble and Word Search does when a built-in
  list is in use. Words not in the bank are ignored. The old address,
  `acts-words.html`, forwards here with the same words.

## Bingo Card Creator

Build 5×5 or 6×6 bingo cards from words or images and print as many unique
cards as you need. A **game** is the collection of squares, with optional
questions, that the cards are printed from.

- Create a named game, then fill the squares by typing, pasting a list of
  words one per line, or adding images with captions.
- **Ready-made games**, currently "Acts 1-9 Review" in 5×5 and 6×6, come
  with every square's lesson, question to read aloud and answer. Opening one
  loads a copy into the editor; press **Save game** to keep it with your saved
  games. If the game you are editing has unsaved changes, opening a ready-made
  game, a saved game, **New blank game** or an import asks first, with Save
  and continue, Continue without saving, or Cancel. An unnamed game can be
  named right in that dialog so it can be saved.
- **Print teacher guide** prints a checklist of the game's squares in order,
  with a tick box, the square (pictures shown as small icons), the lesson,
  the question and the answer, for the caller to read from. A game without
  questions prints as a plain call list. Tick **Show question and answer
  boxes** in the editor to add or change questions on any square; they are
  kept with saved and exported games.
- Games are saved in the browser. **Export game** downloads one, images
  included, as a `.bingo.json` file you can back up or import on another
  computer with **Import file**.
- **Shuffle card** previews a random layout. **Print cards** prints the
  number of cards you ask for, each with its own random layout, one per page.

## Color Picker

The screen is split into colored sections (four or six, depending on the
page). Kids stand by a color, the teacher presses **Start**, and the page
flashes through the colors while a countdown runs with music. The flashing
slows down toward the end, then one color is picked at random and a ding
plays. Set the countdown length in the box before pressing Start.

## Hosting and limits

The pages are served from a hosted site, so there is no way to add files
next to them after the fact. Everything a game needs, including sounds and
the built-in word lists and puzzles, is either in this repo or generated in
the browser. Dark mode follows the system setting. The games are laid out
for a projector first; Word Search also works on a phone, where the grid
stays at the top of the screen while the word list scrolls beneath it.

## Development

There is nothing to install. Edit the HTML file, open it in a browser, and
reload. To test over HTTP instead of a `file://` URL, any static server works,
for example:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## License

See `LICENSE`.

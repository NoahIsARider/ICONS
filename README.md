# ICONS
<img width="2243" height="701" alt="Vintage Hollywood Icons Concert Stage" src="https://github.com/user-attachments/assets/55fa540e-b3fe-42b1-9f7a-500ca2e112c7" />

A playable, English-language record label strategy game for 2–4 labels. The source also includes two expansions: **Actor Agency Rivals** and **Debut Night**. Play with friends on one device, or play solo against computer labels. No account or online service is required. Progress saves automatically.

**[▶ Play it in your browser](https://noahisarider.github.io/ICONS/)** — nothing to install, all three
editions included; progress is kept in the browser.

**[⬇ Download the Windows build](https://github.com/NoahIsARider/ICONS/releases/latest)** — unzip it and run `RecordLabelRivals.exe`. No installer, no Node.js, nothing to compile.

Both expansions ship inside the download below and open from the title screen. The same tree also builds them yourself: `./build-desktop.ps1` stages the runtime files for packaging.

## Screenshots

| The title screen | The artist auction |
| --- | --- |
| ![Title screen](screenshots/01-title-screen.jpg) | ![Sealed-bid artist auction](screenshots/02-artist-auction.jpg) |
| **Training & Care** | **Album creation** |
| ![Training and care](screenshots/03-training-and-care.jpg) | ![Album creation](screenshots/05-album-creation.jpg) |
| **The live show board** | **The Grammy** |
| ![Live show venues](screenshots/06-live-show-board.jpg) | ![Grammy awards](screenshots/07-grammy-awards.jpg) |
| **The event card** | **The final chart** |
| ![Event card](screenshots/04-event-card.jpg) | ![Winner finale](screenshots/08-winner-finale.jpg) |

## Artwork

Every icon and portrait is generated for the game. The 27 icons are individual 512 × 512 transparent PNGs, also meant to be printed as physical tokens; each of the 24 artists has a portrait that doubles as their playing card.

![The 27 game icons](screenshots/09-icon-set.jpg)

![Twenty-four artist portraits](screenshots/10-artist-portraits.jpg)

## Expansions

Two expansions ship inside the download and open from the title screen. They reuse the engine
rather than forking it, so every rule and every measurement in the docs applies to all three
editions.

### Actor Agency Rivals

The same ten rounds played by an acting agency: cast actors instead of signing artists, produce
films instead of albums, book shoot days instead of shows, and collect residuals instead of
royalties. The twenty-four new actors carry the original stat blocks one-to-one, so the balance
measured in [docs/BALANCE.md](docs/BALANCE.md) still holds, and the four traits are presented as
Method, Range, Star Power and Box Office.

| The title screen | The casting auction |
| --- | --- |
| ![Actor Agency title](screenshots/dlc-actor-title.jpg) | ![Casting auction](screenshots/dlc-actor-game.jpg) |

Twenty-seven acting medallions replace the music icons, and all twenty-four actors are the
original stat blocks with new faces:

![The 27 acting medallions](screenshots/11-actor-agency-icons.jpg)

![The twenty-four actors](screenshots/12-actor-agency-cast.jpg)

### Debut Night

A five-episode mixed-gender stage season that reuses every card in the game: all 24 singers and
all 24 actors, 48 in total. Each episode you claim one rehearsal station — only one company can
take each specialist space — then send a card to the live stage with a focus and up to $3 of
promotion, with submissions sealed until everyone has performed. The top three performers bank
5, 3 and 1 bonus fans. After five episodes the seven biggest earners debut, seats score
10 / 8 / 6 / 5 / 4 / 3 / 2, and the company holding the most debut seats takes 8 extra points.

| The title screen | Claiming a rehearsal space |
| --- | --- |
| ![Debut Night title](screenshots/dlc-ensemble-title.jpg) | ![Rehearsal stations](screenshots/dlc-ensemble-game.jpg) |



Every card in the game is eligible, so the full cast is forty-eight: the twenty-four singers and
the twenty-four actors, any of whom can take a debut seat.

![The forty-eight eligible cards](screenshots/13-debut-night-cast.jpg)

Rules, art files and build steps: [docs/DLC-PLAY.md](docs/DLC-PLAY.md).

## Strategy and balance

The rules take one game to learn, but the economics are not obvious — so both are written down
and measured rather than guessed at:

- **[docs/REFERENCE.md](docs/REFERENCE.md)** — every element explained with its exact numbers:
  what Vocal / Creativity / Stamina do, what each tag really changes, all venues, statuses and
  events, and a per-artist cheat sheet saying who is built for albums and who is built for shows.
- **[docs/STRATEGY.md](docs/STRATEGY.md)** — what actually wins: the three income loops, how much
  a computer can bid for a lot, and which habits are load-bearing.
- **[docs/BALANCE.md](docs/BALANCE.md)** — the audit behind it, including the one fairness flaw it
  turned up (the first seat wins about twice its fair share) and the verified fix.
- **[docs/DLC-PLAY.md](docs/DLC-PLAY.md)** — how to play and build the two completed expansions,
  including their art files and scoring rules.
- **[docs/DLC-ASSETS.md](docs/DLC-ASSETS.md)** — the art direction brief the expansions were
  generated from: every medallion, portrait and background, with the prompt for each sheet.

The measurements are reproducible: `node tools/strategy-lab.mjs all 400` replays every experiment
against the engine, so a rules change can be re-measured instead of argued about.

## Play

**Windows:** double-click `PLAY.cmd`. Keep its terminal window open while playing.

**Any system with Node.js 20+:** run `node server.mjs` in this folder, then visit `http://localhost:4173`.

The game has no package dependencies. The browser loads the local game files and icon artwork from the server.

## Desktop build (Windows)

`build-desktop.ps1` stages the game files into `desktop-app/`, and `pnpm run package:win` packs them into `dist/RecordLabelRivals-win32-x64/`. The executable serves the game on a loopback port inside its own window and writes the autosave to `%APPDATA%\Record Label Rivals\game-save.json` through a preload bridge, so progress survives even when browser storage is unavailable. A build is validated end to end with:

```
python tools/desktop-validate.py --exe dist/RecordLabelRivals-win32-x64/RecordLabelRivals.exe
```

That harness launches the executable against a throwaway profile, clicks through real turns over the DevTools protocol, and asserts the save channel: nothing on disk before the game starts, a rewritten save after every action, and a restored table after a reload.

## Goal and turn structure

The label with the most cash after **10 rounds** wins. Acclaim and release count break cash ties. Each round has nine phases:

1. **Recruitment:** two artists enter sealed-bid auctions. The highest bid signs each artist, and **only the winning bidder pays** — a losing bid costs nothing and stays secret until the auction resolves.
2. **Training & Care:** each label can improve an ability, recover an artist, or pass.
3. **Event:** reveal a card that changes the round.
4. **Album Creation:** each label can release one album. Quality sets acclaim and recurring royalties.
5. **Live Show:** each label gets two worker placements. Place different artists at shared venues or unlocked Solo Tours. Each shared venue can be claimed once; shows pay immediately.
6. **Grammy Awards:** the best new release wins. Acclaim also pays a cash benefit.
7. **Critics:** the label at the bottom of the acclaim track loses cash.
8. **Karma:** status effects may permanently reduce an artist's ability or cause death.
9. **Reset:** collect royalties, recover stamina, and begin the next round.

Artpop boosts album creation. Vocal Flip boosts shows. Jazz protects Vocal from Tobacco. Empress wins Grammy quality ties. Related artists can gain mentorship and release collaboration singles; a younger artist can inherit a creative spark if a mentor dies.

## Controls

Use the **I'M READY** screen when passing the device to another human player. Auction bids stay hidden until all labels submit. The right panel shows label standings and recent activity. The game autosaves after every action. **New Game** starts over after confirmation.

## Files

- `index.html`, `game-app.mjs`, `game.css`: playable interface.
- `engine.mjs`, `data.mjs`: rules and game content.
- `server.mjs`: local static server, also embedded inside the desktop build.
- `electron-main.cjs`, `electron-preload.cjs`: desktop shell and its save bridge.
- `test/game.test.mjs`: complete-game and rule tests; run with `node --test`.
- `tools/desktop-validate.py`: launches a packaged build and verifies the standalone save channel.
- `tools/strategy-lab.mjs`: the seeded-game experiments behind `docs/STRATEGY.md` and `docs/BALANCE.md`.
- `tools/capture-screenshots.py`, `tools/build-art-sheets.py`: regenerate the images in `screenshots/`.
- `docs/REFERENCE.md`, `docs/STRATEGY.md`, `docs/BALANCE.md`, `docs/DLC-ASSETS.md`: every element, what wins, fairness, and the expansion artwork list.
- `icons/`: 27 individual 512 × 512 transparent PNGs.
- `portraits/`, `assets/`: artist portraits and table artwork.
- `screenshots/`: the gallery above, captured from the packaged build.
- `icons-preview.png`: labeled icon contact sheet.
- `source/`, `portrait-source/`, `build_icons.ps1`, `build_portraits.ps1`, `PROMPTS.md`: original artwork sheets and build information.

For print, check a physical proof at the intended token size. The icons are raster illustrations, not vector files.

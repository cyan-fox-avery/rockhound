# Rockhound changelog

Newest first. Every release keeps the `rockhound-lab-1.3` save key, so progress carries forward.

## Unreleased

- Shop cards for the Workshop and Scanner now describe the tier you are buying instead of the one you already own.
- Museum wings fold open and closed (remembered between visits), and undiscovered entries take up a single line, so an early-game museum is about a third as long on a phone.
- Reset save now sits in its own Danger zone, well away from Replay intro.
- New app icon by Avery: an amethyst cluster, used for the browser tab and the iPhone home screen, plus a web app manifest so Add to Home Screen names it Rockhound. The home-screen icon opens the game in Safari, so it shares Safari's save.
- Save backup in the Shop: Copy save code puts the whole save on the clipboard as one code, and Restore from code brings it back, in this browser or another device. Codes are checked before anything is replaced.
- On phones, the rock face fits on the first screen: status cards sit in one row, depths scroll sideways, and the field note and finds list sit below the board.
- Pick durability is now a full-width bar right under the rock face, with scanner charges beside it, replacing the floating bar that covered the bottom row of tiles.
- The intro tutorial keeps what it points at bright and in view: its card moves to the top for things on the page, and the spotlight no longer runs off the screen or under the menu.
- If the browser refuses to save (private browsing or full storage), the game keeps working and says so once instead of erroring on every action.

## Beta 1.5.8 changes

- Museum completion now permanently makes newly generated postgame rock faces **50% richer in ordinary mineral and ore specimen tiles**.
- The density boost uses the same depth-specific material weights, so it does not create a new rarity ladder or alter which materials belong at each depth.
- Exceptional Specimen odds remain a separate system: the natural 5% chance and the 50% / 80% prospecting-kit chances are unchanged.
- Adds **Experienced Prospector** to the museum-completion rewards so the permanent postgame density boost is explained in-game.
- Existing completed saves receive the boost automatically on their next fresh rock face.
- Preserves the existing `rockhound-lab-1.3` save key and prior beta progress.

## Beta 1.5.7 changes

- Remembers each tab's scroll position during play, so returning to a long Museum or other panel restores the place you left.
- Adds direct **Inspect** access to exceptional specimens already placed in the Display Case; specimens no longer need to be returned to Storage first.
- Reworks the Achievements shelf into a denser two-column badge layout with no oversized routine cards or awkward gaps.
- Makes every unobtained achievement secret by showing only **???** for its name and description until it is earned.
- Reserves the full-width treatment for **TRUE ROCKHOUND** and **ROCKAHOLIC** only.
- Gives achievement icons a compact medal-style badge treatment while keeping the existing simple emoji symbols readable.
- Preserves the existing `rockhound-lab-1.3` save key and prior beta progress.

## Beta 1.5.6 changes

- Corrects the completion reward copy to say the Personal Collection has **21 display spaces**.
- Rewrites Native Gold's bonus fact so it no longer clashes with the Gilded Steel Pickaxe reward.
- Makes undiscovered fossils and historical artifacts genuine mystery entries: names and artwork stay hidden until first discovery, while compact depth-number search hints remain visible.
- Removes the redundant single-stage "Fossil specimen" and "Historical artifact" labels from museum cards.
- Replaces the generic "Exceptional [material]" subtitle in the Display Case with a short geology/mineralogy explanation of what makes each specimen unusual.
- Retires **Survey Chalk** and automatically refunds unused Chalk from older saves at full purchase price.
- Raises the regular **Prospector's Kit** exceptional chance from 30% to **50%**.
- Adds the **Master Prospector's Kit** for $100.00 with an **80%** exceptional chance. Only one kit tier can be armed at a time; either can stack with Collector's Focus.
- Updates the **Going Prepared** achievement to require a kit plus Collector's Focus on the same face.
- Preserves the existing `rockhound-lab-1.3` save key and prior beta progress.

## Beta 1.5.5 changes

- Fixes the Field Scanner failing after a target tile is tapped.
- Restores the simple delegated click/tap targeting path; the earlier touch-specific workarounds were not the root cause.
- Adds the missing scanner-analysis helpers for signal strength and deposit-pattern descriptions, which were causing the scan to throw before it could finish.
- Keeps the existing `rockhound-lab-1.3` save key and all Beta 1.5.1 museum, UV, display-case, and sprite changes.

## Beta 1.5.4 changes

- Fixes scanner targeting on iPhone/iPad and WebKit-based in-app browsers by committing a scan on the initial touch/pointer press rather than waiting for a later pointer-up or synthesized click.
- Adds a `touchstart` fallback for WebKit environments where Pointer Events are incomplete.
- Suppresses the follow-up synthetic click so scanning cannot accidentally mine the selected tile.
- Keeps mouse and keyboard scanner targeting unchanged.
- Prevents scan-target tiles from shrinking under the finger while the scanner is armed.

## Beta 1.5.2 changes

- Fixes scanner targeting so tapping a mine tile reliably performs the selected 3×3 scan, including on touch devices.
- Moves mine-tile input to a single board-level click handler instead of attaching fresh listeners to every tile after each redraw. Mining behavior is otherwise unchanged.
- Preserves the existing `rockhound-lab-1.3` save key and all prior progress.

## Beta 1.5.1 changes

- Keeps Museum specimen image windows compact and square-ish across one-, two-, and three-stage displays so the finished art is not awkwardly cropped.
- Reduces the Personal Collection Display Case from 30 spaces to 21 while keeping Specimen Storage unlimited. Older saves safely return any exceptional specimens from retired display slots to storage.
- Strengthens UV-reactive specimen glow and slightly darkens the surrounding museum presentation so fluorescent specimens stand out more clearly.
- Preserves the existing `rockhound-lab-1.3` save key and all prior progress.

## Beta 1.5.0 changes

- Replaces the placeholder specimen shapes with the finished Rockhound art pass.
- Adds dedicated **mini mine sprites** for every raw mineral/ore, plus shared fossil and historical-artifact mine icons.
- Adds **95 stage-specific detail sprites** across the Museum and Workbench, including special pipelines such as Rough → Cleaved → Cut Diamond, Raw Olivine → Tumbled Olivine → Cut Peridot, and Raw → Tumbled → Polished Malachite.
- Adds full-detail art for all curated **Exceptional Specimens** in Specimen Storage and the Personal Collection.
- Exceptional mine finds keep the clean mini sprite and gain a small sparkle treatment; the detailed specimen is revealed in the collection.
- Preserves the museum UV-lamp interaction with reactive glow treatments on the finished specimen art.
- Keeps the Beta 1.4.4 prospecting commitment rules unchanged: armed supplies are only spent on the first mined tile of a prepared face.
- Preserves the existing `rockhound-lab-1.3` save key and prior beta progress.

The game remains in final-polish/playtest territory. The sprite pass changes presentation, not the core progression or ending.

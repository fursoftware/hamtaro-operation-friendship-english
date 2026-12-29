# Hamtaro: Operation Friendship! English translation

A fan-made English translation of **Tottoko Hamutarou: Tomodachi Daisakusen Dechu** (とっとこハムたろう ともだち大作戦でちゅ),
a Japan-only Game Boy Color game from 2000. Hamtaro moves in with you, looks after your friends' profile cards, and tells fortunes about personalities, friendship and love.

| Title screen | Intro | A new home | Name entry |
|:---:|:---:|:---:|:---:|
| ![Title screen with the English logo and a gift box](images/01-title.png) | ![White intro text on black about being given away to a new home](images/02-intro.png) | ![Hamtaro in a gift box full of shavings](images/03-gift-box.png) | ![Entering a nickname with English letters](images/04-name-entry.png) |
| **Meeting Hamtaro** | **Your desk** | **Personality Book** | **The Ham-Hams** |
| ![Hamtaro saying it is because he is so cute](images/05-story.png) | ![The desk with the Personality Book selected](images/06-desk.png) | ![The cover of Hamtaro's Personality Book](images/07-personality-book.png) | ![The Ham-Hams in a circle](images/08-ham-hams.png) |
| **Fortune** | **Ideal job** | **Sunflower seeds** | **The cage** |
| ![A fortune with ratings for three traits](images/09-fortune.png) | ![The ideal job result, School Nurse](images/10-ideal-job.png) | ![Hamtaro excited about sunflower seeds](images/11-sunflower-seeds.png) | ![Hamtaro in the cage above a clock](images/12-cage.png) |

## What is translated

- **Text:** Hamtaro's dialogue, Dad's letters, help pages, menus, and the personality, friendship, love and job fortunes.
- **Graphics:** the title logo, book covers, buttons, labels, name plates, rankings, result words and Hamtaro's sound effects.
- **Name entry:** English letters, in upper and lower case. The Japanese KANA page is still there on purpose.
- **Card Book:** cards are sorted from A to Z.
- **Wording:** names and hamster sounds follow the official English Hamtaro releases, including Ham-Chat words such as "Heke?" and "Kushi-Kushi".

## How to play

You need your own copy of the Japanese game, **Rev 1**. **No ROM is included here, so please don't ask for one.**

| Original ROM (Japan, Rev 1) | |
|---|---|
| Size | 1,048,576 bytes |
| CRC32 | `D549E074` |
| SHA-1 | `369f53d1a8bc7e6f2d1ccd101e648c2744c39fc5` |

1. Download the patch: [`hamtaro-operation-friendship-english-v1.0.bps`](../../raw/main/patch/hamtaro-operation-friendship-english-v1.0.bps).
2. Open a BPS patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser or Floating IPS.
3. Choose your original ROM and the patch, then apply it.
4. Play the new ROM in a Game Boy Color emulator.

If you have Python 3, you can download this whole repository and use the included script instead:

    python3 apply_bps.py "Original (Japan) (Rev 1).gbc" patch/hamtaro-operation-friendship-english-v1.0.bps "English.gbc"

The patched ROM should be 2,097,152 bytes with CRC32 `F4409F0A`. It is bigger than the original to make room for the English text and graphics.

## Known issues

- The game has a lot of fortune and dialogue text, and not every message has been checked on screen.
- There are no confirmed tests on real hardware yet.
- Card exchange uses the Game Boy Color's infrared port. It was tested between two emulated consoles, not real ones.
- English and Japanese copies can exchange cards, but lowercase letters show up as hiragana on the Japanese game, and the other way round.
- Savestates only work with the version they were made in. Normal in-game saves are fine.

Found a bug or some leftover Japanese? Please open an [issue](../../issues) and say where you were in the game. A screenshot helps a lot.

## Changes

- **v1.0:** First public release.

## Credits

- **fursoftware:** project and testing
- **Claude (Anthropic):** translation, programming and testing
- **SameBoy**, **RGBDS** and **mgbdis**, used for testing and analysis

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Nintendo, Shogakukan, Ritsuko Kawai or anyone else who made the game.
Hamtaro and the original game belong to their respective owners.

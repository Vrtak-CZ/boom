# Known gaps

Where Boom is not DOOM v1.9, or where nobody knows whether it is. `build/tools scenarios` compares what is not listed here.

## Left out on purpose

- **Network play**, and with it [the chat line](behaviour/messages.md#the-chat-line). The rules for up to four players are there, because demos need them.
- **The joystick.** Its [settings](behaviour/files.md#names-and-defaults) are kept, but do nothing.
- **Screenshots**, and the original's start options for tests.
- **Gravis cards, the PC speaker and General MIDI.** Music always sounds like [an OPL chip](behaviour/opl.md).
- **Other games and versions:** Ultimate DOOM, Final DOOM, and [demos](behaviour/commands.md#demos) that are not of version 1.9.
- **The original's words.** Messages, questions, stories and the names of the cast are Boom's own. The [stories](behaviour/intermission.md#text) take as long as the original's.
- **Saves of the original.** Boom has [its own files](behaviour/files.md#saves).
- **`-loadgame` together with [`-record`](behaviour/files.md#in-the-game).** Boom refuses it.
- **The picture of a [disk](behaviour/screen.md#loading-disk)** while the game loads.

## Different, and you may notice

- **Loading out of a demo of the title sequence:** with the rules of `-altdeath` the original [brings back items](behaviour/files.md#loading) that the save does not have, and it can go on showing a player who is not there.
- **After a slow moment** or the melting of a screen, the original catches up. Boom [goes on](architecture.md#loops) from where it was.
- **Sounds without a place,** such as your own shots, came [slightly from the left or right](behaviour/sound.md#what-v19-did-differently) in the original. In Boom they come from the middle. How the original mixed its sounds is not known.
- **Tracks whose head names fewer channels than they use:** the original [leaves out the others](behaviour/dos.md#left-open), Boom plays them.
- **Walls seen almost from their edge:** 20 of those that were measured [follow no rule that we found](behaviour/dos.md#left-open). The original fills the column for 8 of them and draws one row for 12. Boom draws one row.

## Memory outside

The original sometimes reads or writes memory that is not meant for it. What happens then depends on what lies there.

- **In pictures** Boom has [0 there](behaviour/dos.md#memory-outside): single pixels, in 12 tics of the three shareware demos.
- **Lines that lack their second side** give [other heights](behaviour/dos.md#memory-outside) in the original. Boom takes the reference's, or stops and names the line.
- **Lists that are too full** do what they do in the original [up to a point](behaviour/limits.md#all-limits). Beyond it Boom stops and names the limit.
- **Objects that are gone:** Boom [never uses their place again](architecture.md#game-state) in a level. In the original a new object can lie there, and whatever still points to the old one then means the new one. One case is known: [a cube in the air](behaviour/files.md#loading) while a save is loaded.
- **More than 32 spots for the cubes of the last boss:** Boom [uses them all](behaviour/limits.md#spots-of-the-last-boss). What the original does is not known.
- **Settings files with a text without quotation marks, or a number with them:** Boom [reads what is written](behaviour/dos.md#settings-files-with-mistakes).

## Never compared with the original program

[The reference](behaviour/dos.md#result) behaves like the original wherever both ran. [These parts](behaviour/dos.md#left-open) ran only in the reference:

- Sound effects: which one plays, how loud and from where.
- The music of the title, the intermission and the end.
- The registered DOOM and DOOM II. We do not have their data, so [Freedoom](behaviour/coverage.md#cannot-be-reached-or-left-out) takes its place.

## Compared by nobody

[No script reaches these](behaviour/coverage.md#cannot-be-reached-or-left-out), so Boom only follows the notes:

- Which sound plays when you leave through the menu.
- The map during a demo that you start with `-playdemo`, with the arrows of several players.
- The arrows of the others in a deathmatch, which [do not show](behaviour/automap.md#players-and-things) after a load out of a demo.

# Release notes

Newest first. Upgrading from 1.1.5.x: see [[Upgrading-from-1.1.5]].

## New in 1.8.6

- **User Bank names in projects** (#357): a project now keeps the name of the User Bank sound on each track. For projects saved before 1.8.6, load the sound from the User Bank again and save the project once.

## New in 1.8.4

- **Screen on newer FM-1 units** (#339, #338, #334): some newer units showed washed-out colours, no reds or a blank screen. Felucca now sends the panel's full setup after the reset, the values the FM-1's own firmware uses. Earlier units look as before (foomatic, zvenson).
- **Engines**: LOFI's tone filter no longer overflows when WAVE changes under a sounding note (Paul Walsh); ANALOG builds cleanly with -Wshadow. The sound is bit-identical.

## New in 1.8.3

- **USB audio on macOS 13 to 15** (#67, #322): the FM-1 now shows up as a USB audio input there. The USB MIDI interface moves after the audio streaming interface, which those macOS versions need (dhilowitz).
- **STEP REC during playback** (#256): on SEQ > STEP, hold SEQ and tap REC. The keys write the cursor step while the playhead keeps going; releasing all keys moves the cursor on one step. Hold SEQ and tap REC again for LIVE REC; a plain REC tap disarms (fgunited).
- **TRIO click** (#321): a note that retriggers a voice still in its release no longer clicks; TRIO keeps its filter running, as ANALOG does.

## New in 1.8.2

- **Newer FM-1 units** (#320, #319): units with the UC25HQ80 flash chip (JEDEC ID 0xB36014) are recognised, so settings and projects are saved across power-off and updates start.
- **If your FM-1 has the newer chip and runs 1.8.1 or earlier**: those versions cannot start an update on it (the installer stops after 0 requests). Put the official V15 back through the chip's own update mode first (on 1.8.1, hold OCT− and OCT+ for 5 seconds; then a tool such as M-Flasher), then install 1.8.2 with the web installer. See the [1.8.2 release](https://github.com/hugelton/Felucca/releases/tag/v1.8.2).

1.9.0 was an experimental preview and has been withdrawn; 1.8.x is the stable line.

## New in 1.8.1

- **The web installer installs this release** (#318, planist79): it still gave 1.7.0 after 1.8.0 came out.
- **FM6's name in the footer** (#309, aspromise): on a voice bank slot (B1 to B32) the footer now shows the bank voice's own name. Only the name on the screen changes.

## New in 1.8.0

1.8.0 adds a way to start over, makes undo cover the steps you edit by hand, adds aftertouch, and fixes FM6 operators that use AMS. Saved projects, presets and samples open as before.

- **CLEAR ALL** (#266, wojciechsura): MENU > SYSTEM > CLEAR ALL starts a new project, every track on its power-on sound, the steps, the automation and the song order cleared. It asks first. Saved projects, user presets, samples, settings and MIDI LEARN stay.
- **FM6 operators with AMS** (#304, hellsend): an operator whose AMS is not 0 went silent or full scale, even with AMD at 0. It now follows the LFO as it should. The factory voices all have AMS 0 and sound the same.
- **AFTERTOUCH** (EDIT > VOICE 3, off by default): AT, ATDST and ATAMT route the keys' pressure (F3 to C5 only) or MIDI channel pressure to a destination, and send it to MIDI OUT.
- **Undo for the steps you edit by hand**: on SEQ > STEP, NOTE, TIME, FLAG, step entry, drum hits and EDIT (clear step) are undone by holding SAVE. The message says what came back (`UNDO/REDO T1 STEPS`, `SOUND`, `AUTO`).
- **PROJECT LOAD asks over unsaved changes**; LEARN CLEAR asks; the clear dialogs say the automation goes too; INIT names the track; DELETE SECTION names the section.
- **PLAY stops from the menu and from a dialog**; with CLK on USB or TRS and no clock, `NO CLOCK` is shown.
- **Smaller things:** six-letter value names, PROJECT's SLOT as A–D, longer messages stay longer, HELP matches the cards, the battery is green on USB power, GREY and MONO keep their red and blue.
- **Beyond the FM-1:** a desktop build with SDL2 (beta, source only) in `platforms/linux`, run on macOS so far. (Since 1.8.2 it is no longer in the main branch; the ports to other platforms are kept on the [research/platforms](https://github.com/hugelton/Felucca/tree/research/platforms) branch, with no support: see [[FAQ]].)
- **Under the hood:** the ADPCM engine (#172, ugotworms) in the source, off by default.

## New in 1.7.0

1.7.0 moves the FM-1's hardware layer to [felucca-bsp](https://github.com/hugelton/felucca-bsp) and brings in fixes from the community. Saved projects, presets and samples open as before, and the engines sound the same.

- **Back to the official firmware with M-VAVE's own updater** (Discussion #274): Felucca no longer refuses M-VAVE's V15 package. ⚠ Going back to V15 can erase some of Felucca's saved data (projects, the FM6 voice bank). The web installer's **Return to official V15** backs everything up first; use it if you want to keep your work.
- **TRS MIDI clock under heavy CC input** (#258, fgunited): incoming TRS MIDI is timestamped while audio renders, so a long render no longer bunches the clock.
- **External MIDI clock drift** (#269, fgunited): the sequencers and the arpeggiator no longer drift from a long-running external clock.
- **TRS MIDI input** (#264, ordenador): the UART is read only on real receive events, with no stale counts.
- **Signed DSP arithmetic and FM6 phase wrapping** (#265, ordenador): undefined behaviour removed, with the output bit for bit the same.
- **Fixes** (#281, #282, fenderberg): a divide by zero when BPM was briefly 0, and the stress test now builds on Linux.
- **Under the hood:** the hardware layer comes from felucca-bsp (the submodule `firmware/bsp`, MPL-2.0); the second core is Melodee's implementation (keremimo), and MENU > SYSTEM > 2ND CORE is still BETA and OFF by default. PHASE has moved to [Felucca-Engines](https://github.com/hugelton/Felucca-Engines) (MIT). The Hügelton Sample Pack is CC0 1.0. Clone with `git clone --recurse-submodules`.

## New in 1.6.1

- **MENU > LARGE keeps one size per knob** (#251).
- **MENU > SYSTEM > 2ND CORE** (BETA, OFF by default): the second core renders some of the parts, from the next power-on.
- The five engines ANALOG, LOFI, TRIO, WHEEL and NOISE moved to [Felucca-Engines](https://github.com/hugelton/Felucca-Engines) (MIT); the sound is the same.

## New in 1.6

1.6 is the release after 1.5.1 (1.5.5 and 1.5.6 were never released): everything below is new since 1.5.1. "OCT− held +
a knob: that value back to its default" (#205) was tried and left out, so OCT− shifts the octave when pressed, as in
1.5.1.

### Display
- **CUSTOM: your own colours** (Discussion #239). MENU > DISPLAY > **COLOR** has an eleventh value, **CUSTOM**, while one is stored. A palette is five colours (BG, SURF, TEXT, THEME, ACCENT); the rest of the screen's colours are derived from them as for the built-in palettes. Set them in the [web editor](https://hugelton.github.io/Felucca/webapp/editor/) (Settings > Custom palette): the FM-1 shows each colour as you change it, **Save to device** stores them (and uses them from then on), **Revert** drops a preview and **Remove** deletes the palette. The editor warns when colours are hard to read (a text colour too close to the background); it still lets you save them, and **Remove**, or MENU > DISPLAY > COLOR on the FM-1 (hold HOME for the menu), takes you back to a built-in palette. The palette is part of the settings (kept across power-off, in a full backup), not of projects.

### Sequencer
- **The piano roll follows the play position** (Discussion #238). On SEQ > STEP and DETAIL, when the pattern is longer than one screen (16 steps), the roll shows the page the playhead is on while the transport plays. Moving the cursor with the step knob (or PRESETS on DETAIL), editing the cursor's step or entering steps with the keys holds the roll where you are working; it follows again after 3 seconds, or when the playhead has gone once round the pattern. The DRUM grid, SEQ > AUTOMATION and HOME are as before. It only changes what is shown: the pattern and the cursor are untouched.
- **Conditional steps and FILL** (Discussion #209). On **SEQ > DETAIL**, KNOB 1 (CHANCE) goes on past 100 % into the conditions, one per detent: **1:2 2:2 1:3 2:3 3:3 1:4 2:4 3:4 4:4 FILL !FILL**.
  - `a:b` plays the step on loop a of every b loops of its track: 1:2 every other loop, 2:2 the others, 4:4 only on every 4th. So one pattern changes over two, three or four bars without switching patterns. Each track counts its own loops (one pass of its LEN), from PLAY and again from the start of each SONG section: in a section repeated 4 times, a 4:4 step is a fill on its last repeat.
  - **FILL** steps play only while **GLO + E4** (FILL) is held, **!FILL** steps only while it is not: a snare roll on FILL steps, the plain backbeat on !FILL steps.
  - A step has a CHANCE or a condition, not both; a step whose condition is not met plays nothing, as a failed CHANCE. EDIT on DETAIL puts it back to 100 %. AUTOMATION lists them as rows like "STEP 05 COND 1:4", and STEP and the drum grid mark the step.
- **EUCLID in SEQ TOOLS** (Discussion #186). Hold SEQ and press **F4**: a Euclidean rhythm on the selected track, written at once so you hear it while playing. KNOB 1 **HITS**, KNOB 2 **STEPS** (the cycle, repeated through LEN), KNOB 3 **ROT**; OCT+ keeps it, OCT− cancels. On a DRUM track it writes the selected lane; on other engines the hits keep the step's own note (or take the root). The result is ordinary steps, one undo.
- **DOUBLE and HALF in SEQ TOOLS** (Discussion #85). Hold SEQ: **D5** doubles the pattern (steps 1..LEN once more after them, LEN ×2, up to 64 steps), **E5** halves it (the first half kept). The steps go whole: notes and chords, ties, CHANCE or condition, RATCH, NUDGE, VEL, with their locks and automation. One undo each.
- **QNT SEQ+T: the sequence follows TRN** (#218). The SCL page's QNT has a fifth value after SEQ. **SEQ+T** is SEQ, and the sequence follows **TRN** too: each step's notes move by TRN, then snap onto the scale, as they play (the steps keep what was written), so turning TRN transposes the pattern and the keys together. With OFF, SNAP, WHITE and SEQ, TRN moves the keys (and the ARP) only, as before. Notes recorded with TRN at +3 already sound 3 up, so under SEQ+T they move again: record at TRN 0, then turn it.

### MIDI
- **A MIDI channel per track** (Discussions #202, #143). MENU > MIDI > MIDI IN has a new value, **TRACK**, and the MIDI tab has **T1 CHANNEL … T4 CHANNEL**: each 1–16, **OMNI** (any channel no other track has) or **OFF** (the track hears none). Drums on 10, bass on 2, a pad on 8 and a lead on 11, for example. Notes, pitch bend, the CC map, CC1 / CC11, aftertouch, the panic CCs and Program Change follow the track's channel, and the keys send on the selected track's channel. A channel two tracks have plays the first of them; a channel no track has is ignored. The channels are 1–4 until you change them, so switching to TRACK changes nothing at first, and they are saved with the project, like MIDI IN. CH1-4, CH5-8, CH9-12, CH13-16 and SEL are as before.
- **MIDI shows the track it plays** (Discussion #208). A MIDI IN note lights its track's number for a moment: on the header (the selected track), HOME TRACKS / LEVELS and the MIXER.
- **AUTO SELECT** (Discussion #208): MENU > MIDI > AUTO SELECT (OFF by default) makes the track the notes play the selected one, so the knobs edit what you are playing. It waits while the selected track is playing too (250 ms), so a chord or two parts played across tracks keep the selection instead of flickering. Not with MIDI IN SEL, nor while the menu or a layer is up, nor while you are editing the selected track. A device setting, not the project's.
- **SCREEN WAKE.** With MENU > SCREEN OFF on, a MIDI IN note now turns the screen back on and keeps it on, so playing the FM-1 only from a keyboard or a DAW no longer leaves it dark. The note plays as usual. Clock, CCs and SysEx do not count, so a running clock or the editor does not keep it lit. **MENU > MIDI > SCREEN WAKE**: **+MIDI** (the default) or **PANEL** (the panel only, as in 1.5.1).

### Panel
- **SELECT does more** (Discussions #188, #84). MENU > CONTROL > **SELECT**: **BPM** (the default: the tempo, as before), **PAGE**, **MODW** or **VEL**.
  - **PAGE**: turning SELECT steps the pages of the family shown, one page per click: right as a tap of the family's button, left back, round (HOME, MIXER and CLOCK are one round).
  - **MODW**: SELECT is the selected track's mod wheel, 0–127, as MIDI CC1 is (so MODW in the MOD matrix follows it: MODW → VIB, → CUT …), and it is sent as CC1 on the track's channel, where the keys' notes go.
  - **VEL**: SELECT sets the velocity the panel keys play at, 1–127 (100 from power-on, as before): heard, sent with the notes and recorded.
  - With MODW and VEL the value shows in the header; what you play is not saved (the setting is). With any of the three, the tempo is GLO + SELECT, CLOCK's KNOB 1 or GLO's TAP.
- **SAVE > PROJECT: ERASE** (Discussion #199). KNOB 2 picks ERASE, OCT+ asks "ERASE PROJECT B?" with the project's name, OCT+ again erases the slot. Only while stopped; written as a save is, so a power cut leaves the project or an empty slot, never half of one.
- **CLEAN INIT** (Discussion #190): the engine's basic sound with nothing added: E1–E8 at the engine's defaults, no FX sends (DIST, CHO, DLY, REV), INSERT OFF, no LFO / ENV / MOD amounts, no GLIDE, POLY, a neutral ENV (DRUM keeps its kit's); FM6 the init voice, a single sine. SAVE > TOOLS: turn KNOB 2 one click past INIT; in the EDIT layer F5, the key after INIT. It asks "CLEAN INIT SOUND?"; one undo. INIT is as it was (the engine's first preset).
- **LEDS: INV LO and INV HI** (Discussion #212). MENU > DISPLAY > LEDS has two more values after INV. They work as INV (what shows nothing lit, what is active dark), but the lit LEDs are dimmed to a steady low level (HI about 1/8 of full, LO about 1/12), so INV no longer glares in a dark room.
- **The header** centres the play state, the metronome and the tempo as one group (only the tempo's digits were centred, so the group sat a little left).
- **OCT− is as in 1.5.1.** "Hold OCT− and turn a knob to reset that value" (Discussion #205) was tried and is not in 1.6: it needed OCT− to shift the octave when let go instead of when pressed, and that changed a control everyone already uses. OCT− shifts the octave on the press, as always.

### Sound
- **PHASE has FOLD** (Discussion #104). EDIT 2's fourth value (E8, empty until now) is **FOLD**, a wavefolder on each voice after the waves and LINE, before SUB and the amp. Turned up it first rounds the wave (a soft saturation), then folds it back on itself, up to four folds at 100 %: brighter and more metallic, the tone moving with DCW and the envelope on it. It is a sine fold (no sharp corners), and above A4 it folds less the higher the note, so the top keys stay clean instead of aliasing; turning it on or off glides over a moment, without a click. **0 is off and the default**: every PHASE sound, the presets included, plays exactly as before, and FOLD only costs CPU while it is above 0.
- **Humanize: VEL and TIME in the MOD matrix** (Discussion #213). Two new destinations after DEPTH, on LFO > LFO DEST > MOD. **VEL** moves each note's velocity (RAND → VEL: every note, and every note of a chord, its own). **TIME** plays a sequencer step up to 30 ms late (RAND → TIME: a loose timing; S&H or an LFO for a drift). They are read at the note-on and the step's start, so they cost nothing while the sound plays, and they are saved with the sound like every slot.
- **Three more drum kits** (Discussion #216). DRUM's KIT has **DEEP**, **TIGHT** and **PERC** after 77, put together from the five kits' own pieces (no new drum voices, the same CPU as those kits), and PRESETS lists them as **DEEP KIT**, **TIGHT KIT** and **PERC KIT** after DRUM KIT. DEEP: a swelling kick tuned down, a long cymbal; TIGHT: short and dry; PERC: a conga on TOM, claves on RIM, a two-sine bell. MIDI Program Change 6–8 picks them on a DRUM track.

### Fixed
- **A flash save no longer flashes the panel** (#236). Saving to flash (the autosave about 10 s after you stop playing, a changed setting) stops the LED scan for about 17 ms, and with it stopped one column of LEDs stayed lit at full strength while the rest went dark, which showed as a quick flash across the panel. The LEDs now go dark for that moment instead, so it is a brief dimming at most. The save itself is as before; MENU > SYSTEM > RESTORE LAST OFF writes no autosave.
- **PAN reads −100 … +100 %** (Discussion #199): its top read +98. The same for the other bipolar values (MOD AMT, the ENV and LFO DEST amounts, FM6's MLVL and MEG). Only the display changed: the stored values and the sound are as before.
- **SEQ > AUTOMATION: KNOB 3 no longer jumps the selection a row** (Discussion #199) while it changes a record's parameter. A step's records are now listed in the order they were added, so a row stays where it is.

### Compatibility
1.6 opens everything 1.5.1 and earlier saved, and plays it as before. Going the other way, to 1.5.1 or older:
- ⚠ **Projects using conditional steps cannot be opened by 1.5 or 1.5.1.** There the slot looks empty; its data stays in flash until something is saved over it there. The web editor warns when you restore a backup that holds such a project onto a firmware without conditions (you can skip those projects or cancel). Before going back, clear the conditions (EDIT on DETAIL, or turn CHANCE back to 100 %), or keep a backup.
- ⚠ **A project saved with MIDI IN TRACK** plays there with a block of channels: CH5-8, CH9-12 or CH13-16 when its four channels are such a block in order, else CH1-4. **Saving it there drops the per-track channels.**
- ⚠ **FOLD is ignored there**: a sound saved with FOLD plays without it. And on 1.6, **a MOD route or a MIDI LEARN CC set to E8 of a PHASE track now moves FOLD** (up to 1.5.1 it did nothing): check such routes on PHASE tracks if a sound changes.
- ⚠ **A MOD slot set to VEL or TIME reads as DEPTH there** (an older firmware takes a destination it does not know as its last one), so the sound plays with that slot on the LFO's depth, and keeps it so if saved there. Set such slots to OFF before going back, or keep a backup.
- ⚠ **DEEP, TIGHT and PERC play the 77 kit there**, and saving there keeps 77.
- ⚠ **QNT SEQ+T reads as SEQ there** (the sequence no longer follows TRN).
- **LEDS INV LO / INV HI read as INV** there, and **SELECT MODW / VEL read as BPM** (as PAGE does).
- **CUSTOM**: 1.5.1 and older keep a stored custom palette in the settings when you restore or save there (it is in spare bytes of the settings) and show the built-in palette that was in use before; the palette comes back on 1.6.
- Unchanged: the formats of sounds, user presets and settings, every engine and the earlier kits, and every saved sound with FOLD at 0. Every new setting defaults to the earlier behaviour (SCREEN WAKE's +MIDI default only matters with SCREEN OFF on).

### Web
- **Custom palette card** in the web editor's Settings: five colour inputs, a sample of what the FM-1 derives from them, a live preview on the device, and a warning for colours that are hard to read (see Display).
- **The web editor** at [webapp/editor](https://hugelton.github.io/Felucca/webapp/editor/) (developed in [Felucca-WebApp](https://github.com/hugelton/Felucca-WebApp)) knows 1.6: a step's condition on CHANCE and the step's badge, MIDI IN TRACK, T1–T4 CHANNEL, AUTO SELECT, SCREEN WAKE, SELECT (BPM, PAGE, MODW, VEL) and LEDS INV LO / HI in Settings, QNT SEQ+T, the MOD destinations VEL and TIME, the kits DEEP, TIGHT and PERC, and the bipolar values to ±100. Reload the page so it is the new one.
- **One project to a file and back** (Discussion #70). On the PROJECT tab every slot (A–D) has **EXPORT** (that project to a file) and **IMPORT** (a project file into the slot you choose; it asks before overwriting one). Your other projects, sounds and samples stay as they are. A project that needs a newer firmware (conditional steps, for example) is refused before anything is sent.
- **Sample import: RATE and BITS** (Discussion #203). When you drop files into a user slot, pick the slot's **RATE**: 22.05 kHz (as before), 44.1 kHz (a short hit at the file's full rate), 11.025 or 5.512 kHz (a half or a quarter of the size, darker and grittier); and **BITS**: 16 (as before), 12, 8, 6 or 4, a lo-fi crush (the size stays). The size shown is what the slot will take, and the preview plays it as it will be stored. The defaults are as before.
- **Backup restore knows conditional steps**: restoring a backup with projects that use conditions onto firmware without them (1.5.1 or older) tells you which projects, and you can skip them or cancel; they are never sent as they are.
- **The installer** installs 1.6; **Try Felucca** at [webapp/try](https://hugelton.github.io/Felucca/webapp/try/) runs 1.6.
- ⚠ **The full backup still does not include the FM6 voice bank**: keep the .syx file to send it again.

### Coming from 1.4.1 or earlier
Read 1.5's notes first: [Felucca 1.5](https://github.com/hugelton/Felucca/releases/tag/v1.5), then [1.5.1](https://github.com/hugelton/Felucca/releases/tag/v1.5.1). Everything there holds for 1.6, among it that **projects saved by 1.5 or later do not open on 1.4.1 or earlier**.

### Going back
- **To 1.5.1 or 1.5:** first clear the conditional steps of every project you want to open there, and set MOD slots on VEL or TIME to OFF, or keep a full backup (see Compatibility). There, projects with MIDI IN TRACK play with a channel block (saving them drops the channels), FOLD is ignored, DEEP / TIGHT / PERC play as 77, SEQ+T is SEQ, INV LO / HI are INV; AUTO SELECT, SCREEN WAKE and SELECT are not there (SELECT is the tempo). On 1.5 a dotted delay TIME plays as 4BAR, as from 1.5.1.
- **To 1.4.1 or earlier:** as from 1.5, see [1.5's Going back](https://github.com/hugelton/Felucca/releases/tag/v1.5).

### Thanks
- [Steve Pinkham (spinkham)](https://github.com/spinkham) for turning the emulator's knobs from a MIDI controller (PR #182), and [ugai](https://github.com/ugai) for the Try page's horizontal knob drag (PR #240)
- [BalalalalaDigiDev](https://github.com/BalalalalaDigiDev) for the custom UI colours idea (Discussion #239), and [etyrnal](https://github.com/etyrnal) for the piano roll that follows the play position (Discussion #238)
- [oMauNaProducer](https://github.com/oMauNaProducer) for the flicker report and for finding that RESTORE LAST was behind it (#236)
- [gospodindilly-ops](https://github.com/gospodindilly-ops) for conditional trigs and FILL (Discussion #209), the Euclidean generator (Discussion #186), the sequence transformations (Discussion #85), the DSP proposal that FOLD comes from (Discussion #104), deleting a project (Discussion #199) and a more useful SELECT knob (Discussions #84, #188)
- [planist79](https://github.com/planist79) for SELECT as a page knob (Discussion #188), a clean init sound (Discussion #190), selecting the track MIDI plays (Discussion #208), free MIDI channels per track (Discussion #143) and the OCT− reset idea (Discussion #205)
- [Muzik4Machines](https://github.com/Muzik4Machines) for a MIDI channel per part (Discussions #202, #143), and [rusbayzvuk-maker](https://github.com/rusbayzvuk-maker) for backing it (Discussion #143)
- [jsmonzani](https://github.com/jsmonzani) for humanize in the MOD matrix (Discussion #213) and SELECT as velocity and mod wheel (Discussion #84), and [tradiuz](https://github.com/tradiuz) for the SELECT options (Discussion #84)
- [Wulgaren](https://github.com/Wulgaren) for TRN and the sequence (#218) and single-project export and import (Discussion #70)
- [oMauNaProducer](https://github.com/oMauNaProducer) for the PAN and AUTOMATION bugs (Discussion #199)
- [etyrnal](https://github.com/etyrnal) for the sample rate and bit depth on import (Discussion #203), and [positionhigh](https://github.com/positionhigh) for short drum hits at the full rate there
- [stanleygurvich](https://github.com/stanleygurvich) for dimming INV (Discussion #212)
- [ryiano](https://github.com/ryiano) for more drum kits and presets (Discussion #216)

## New in 1.5.1

- **SEQ > DETAIL** (Discussion #199): SEQ now goes STEP, **DETAIL**, AUTOMATION. DETAIL is the STEP page (the same
  cursor, the same piano roll or drum grid) with KNOB 1–4 as the cursor step's **CHANCE**, **RATCH**, **NUDGE** and
  **VEL**; PRESETS walks the steps, and on a DRUM track a white key picks its step. The four are drawn as lanes over
  the steps; EDIT puts the step's four back. On STEP and the drum grid a step with a CHANCE, RATCH or NUDGE gets a
  small mark. These are the values AUTOMATION lists (EDIT there still deletes a row): nothing new is stored.
- **MIDI Program Change** (PR #179 by [renebohne](https://github.com/renebohne)): a Program Change on a track's
  channel (routed as notes by MENU > MIDI > MIDI IN) loads that track's sound, numbered from 0 as PRESETS lists
  the engine's sounds. DRUM: its kits (0–5: STD, 80, 10, 66, 55, 77). FM6: 0–7 its presets (F1–F8), 8–39 the voice
  bank's B1–B32 that hold a voice. A number past the last is ignored; the engine never changes. SAVE held undoes it.
- **Dotted delay times:** the DLY page's TIME has **1/4D, 1/8D and 1/16D**, and the knob steps them by length
  (… 1/2, 1/4D, 1/4, 1/8D, 1/8, 1/16D, 8T …). The delay holds 1.49 s, so 1/4D is held to that at 60 BPM and below.
- **REV THROW and ECHO THROW** in the FX layer, on **D5** and **E5** by default: while held, every track's reverb
  send (REV THROW) or delay send (ECHO THROW) is full, gliding in and out without a click; ECHO THROW also lifts the
  delay's FDBK to 70 % if it is lower. Let go and the tails ring out. Nothing is saved or recorded. If you had set
  D5 or E5 to NONE, they now hold the throws: set them to NONE again (hold the key in the FX layer, turn PRESETS).
- Fixed: turning KNOB 4 (LIST) or KNOB 3 (FAV) on PRESETS made all the LEDs flash; the change is now saved once you
  leave the page or after 10 s idle (#197). MOMENTARY (LFO held) now works on MIXER too: LEVEL, PAN, REV and MUTE go
  back when LFO is let go (#195).
- USB audio: the descriptors list the audio streaming interface before the MIDI one, for the USB audio driver of
  older macOS, where the audio input did not appear (#67; expected to fix macOS 15 and earlier, to be confirmed).
- 1.5.1 keeps 1.5's formats: projects, presets and settings move between 1.5 and 1.5.1 both ways (on 1.5 a
  dotted delay TIME plays as 4BAR).

## New in 1.5

- **An INSERT effect on every track, with a dry / wet MIX** (Discussions #78, #177): FX → INSERT. KNOB 1 TYPE: SOFT,
  HARD, FOLD, FUZZ (drives: DRIVE, TONE, LEVEL), CRUSH (BITS, RATE, LPF), PHASR, FLANG, CHOR (RATE, DEPTH, FDBK);
  INSERT 2: MIX. It comes after DIST and before the SLICER, is part of the sound (user presets and projects keep it)
  and works with automation and locks. TYPE OFF, the default, plays exactly as before.
- **MIDI LEARN** (Discussion #170): on any page hold GLO and press D4 (MIDI LEARN ON), turn the FM-1 knob of a
  parameter, then move a knob or fader on your controller: that CC now sets the parameter (the header says e.g.
  "CC74 -> T1 CUT"). Turn the next knob and move the next control; OCT− clears the picked parameter's CC, OCT+ (or
  GLO + D4 again) ends it. Up to 16 CCs, kept with the settings; **MENU > MIDI > LEARN CLEAR** (OCT+) clears them all.
  Nothing changes for anyone who never learns.
- **ANALOG's filter TYPE: LP, BP, HP** (Discussion #104): EDIT → FILTER, a page an ANALOG track has after EDIT 2:
  KNOB 1 TYPE (LP the low-pass as before, BP band-pass, HP high-pass), KNOB 2–4 CUT, RES, KTR.
- **ENV SYNC** (Discussion #175): ENV DEST's KNOB 4 (ESYNC) makes ENV's ATK, DEC and REL note values of the tempo
  (1/64T to 4 bars, dotted and triplets) instead of milliseconds; they follow the tempo and an external clock.
- **A note's length on the piano roll** (Discussions #178, #173): on SEQ → STEP, KNOB 3 on a note step is its **LEN**:
  right ties the steps after it on, left takes them back. It stops before the next note ("NOTE AHEAD").
- **Per-step velocity** (Discussion #173): SEQ → AUTOMATION, **+ ADD VEL** (OCT+: SHOW) lists every note step's
  velocity, KNOB 4 sets it (1–127). Steps entered by hand play 96, steps recorded live keep how hard you played.
- **HELP** (Discussion #156; MENU > SYSTEM > HELP, OFF by default): ON shows a short hint, key caps and a few words, in
  the footer for about 2 s when a page opens, and under a quick layer's map while it shows.
- **SAVE reaches PRESETS on its second tap** (#173): SAVE's pages go USER, PRESETS, PHRASES, PROJECT, TOOLS. The quick
  save (SAVE, OCT+, OCT+) is unchanged.
- **The FX layer's map alternates light and dark columns** (#173), so neighbouring effects are told apart at a glance.
- **HOME LEVELS** (#134): MENU > DISPLAY > HOME has a third value, LEVELS: HOME shows the four tracks' rows and
  KNOB 1–4 set the LEVEL of T1–T4.
- ⚠ **SAMPLE's PIANO is the full piano again** (five notes, as in 1.0 to 1.1.5): sounds and projects made on 1.4 or
  1.4.1 that use PIANO play the full piano. PIANO HD in a user slot is no longer needed.
- Fixed: the arpeggiator follows TRN, ROOT, SCALE and QNT on held and latched notes (#191); MENU > DISPLAY > ANIM no
  longer changes HOME.
- ⚠ The INSERT, the filter TYPE and ENV SYNC are new sound parameters (OFF, LP, OFF by default): everything saved
  before plays as before. But **a project saved by 1.5 does not open on 1.2 to 1.4.1**: its slot shows EMPTY there
  (the data stays in flash until you save something into that slot there), and a backup that holds one is refused.
  User presets saved by 1.5 load there without the new values. The full backup still does not include the FM6
  voice bank.

## New in 1.4.1

- **Engine quick actions on the EDIT layer's black keys.** Hold EDIT: the black keys do what the selected track's
  engine offers, and the map shows it. On a DRUM track, black keys 1–8 (F#3 … A#4) mute its lanes KICK, SNARE, CLAP,
  HATCL, HATOP, TOM, RIM and BELL, one press to mute, the next to unmute. The LEDs show which lanes sound, the drum
  grid dims a muted lane. A muted lane keeps playing unheard, so unmuting brings it back in time. The mutes are for
  live play: never saved, not recorded, not undone; a sound or project load clears them, OCT− in the layer puts them
  back as they were when it opened. Other engines have no quick actions yet.
- **FM6 voice bank** (Discussion #168). The web editor's 6-OP FM tab sends a whole 32-voice SysEx bank (the standard
  4096-byte file) to the FM-1 in one go, with its name. On an FM6 track SLOT (EDIT 2, KNOB 4) now goes F1–F8, OWN,
  then **B1–B32**, the bank's voices; the algorithm chart shows the voice's name. Picking a voice copies it into the
  track, as F1–F8 do, so a project or user preset saved with it keeps that sound after you send another bank (it
  loads with SLOT OWN). With no bank sent, SLOT stops at OWN as before. The bank has its own flash sector and is only
  replaced once a new one arrived whole; projects, presets, samples and settings are not touched. **The full backup
  does not include the bank: keep the .syx file.**
- 1.4.1 opens and saves everything 1.4 does, in the same formats.

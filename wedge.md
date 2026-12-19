# A 4 KiB transfer fault on the CYW43439 gSPI backplane

One Pico 2 W ran a Bluetooth and Wi-Fi logger for several weeks. About once a day both radios went silent.
This report describes that failure: what it looks like, where it starts, what was seen with a fix in place, how
to recover from it, and what this board showed about when it happens. It is the long form of §9 of the
host-interface notes in this repository ([README.md](README.md), the subsection "A transport failure on long runs",
added 2026-12-08); the 2026-12-08 version of that subsection is corrected there.

The short version:

- In the reproducer (split off), the failure starts with one backplane read that crosses a 4 KiB boundary inside
  the radio. That read returns correct data up to the boundary (in 15 of 26 dumps, up to one word before it) and old data after
  it. From then on every backplane read observed returns stale data until the radio is restarted. Natural wedges
  fit this (§2), but no natural wedge's first read was captured; one production read (the driver's own ring read,
  during a test run) was caught failing the same way (§5).
- With no bulk backplane transfer crossing a 4 KiB boundary (on the two bulk paths read; embassy PR #7689, ported to this board's builds 0.3.38 and
  0.3.43), no failure was seen in 309.9 h, against about one a day before; one board, a count, not proof.
- On a build with the split turned off on purpose, to study the failure, and with a 4-byte F1 response delay
  throughout (current upstream uses 16), a deliberately crossing read fails about once in 30,000 to 53,000 reads
  (v3 1 in 35,770; v4 1 in 40,838; v8 1 in 53,290 over all its reads, protected repeats included, and 1 in 29,492
  for its 64-byte reads). It fails
  far more often when a received frame becomes available during the read (an association), and in a narrow
  window locked to the end of a command's write; a post-hoc reading ties that window to the command's answer
  arriving. In a randomised test (v14), switching monitor mode on raised the
  chance that a segment of crossing test reads that survives its first 5 s ends in a failure, in at least some
  segments: of 389 tested pairs, 376 failed in the monitor-on segment only and none in the monitor-off segment only
  (registered word RAISES). With scans off throughout, no crossing test read failed in 64.5 M with monitor mode off;
  with it on, about 1 in 24,500 did (post hoc). v14 does not test the per-read association above, and it does
  not separate received traffic from other effects of switching monitor mode.
- The radio can be restarted in place in about 2 s without resetting the
  microcontroller (5 of 5 natural wedges, 12 of 12 reproduced). In the reproducer some wedges needed the driver to
  check for the stale state before trusting the interrupt word: in 2 of 6 (v3) and 5 of 12 (v4; four with bit 5
  clear in every entry test, one with stale word 0, not traced) the interrupt word gave no sign. This is
  a local patch; by source reading of the places checked, upstream embassy has no detection or recovery there (§4).

## How to read this

**Evidence labels.** The host-interface notes label each claim `[source]` or `[board ×N]`. Most results here
come from pre-registered tests, so this report uses a finer scheme:

| Label | Meaning |
|---|---|
| `[registered]` | Design, counting rule and verdict words committed before the run; the word follows from that rule (from v9 on, printed by a scorer frozen and hash-pinned at registration). |
| `[registered, recount]` | As above, and a second analyst (a fresh AI instance; Appendix A), given only the frozen rules and the raw log in an isolated copy, recomputed the numbers with their own code and reached the same word. |
| `[registered, printed]` | Stated in advance as a number to print, with no verdict word attached. |
| `[post hoc]` | Found after looking at the data; a lead, not a test result. |
| `[bench]` | Measured on a short bench run that was not a registered test. |
| `[dumps]` | Described from captured bus dumps, not registered as a test. |
| `[source]` | Read in driver source or a public document; not checked on hardware. |
| `[board ×N]` | A field observation: N separate events or boots, not a designed test. |
| `[board, count]` | A count over the board's own logs with the counting rule fixed before counting; not a registered test. |

Runs are named `v1`…`v14` (the crossing-read tests; phase 0b is v14's gate) or by firmware version; Appendix B lists them, with their
registered words. The run records themselves (registrations, scorer output, recount reports) are in the author's
investigation log, which is not published; the numbers here are copied from it, so readers cannot check the
registrations or the recounts independently.

**Terms.** *Wedge*: the failed state, in which every backplane read observed returns stale data and both radios stop. *Backplane*: the radio's internal address space, reached from the host through a 32 KiB window over
gSPI function 1. *F2*: gSPI function 2, the data channel that carries frames and commands. *Ring*: Bluetooth's
4 KiB controller-to-host buffer in radio RAM; *IN* is the radio's write index into it, which the host reads. *GET
kinds* A, C, L, S: four read-only "get" commands (ioctls) the tests sent before each batch of test reads, each with
its own answer length. *Transaction time t*: time from the end of the command's F2 write to the start of the test
read's command on the bus. *TIME*, *HETEROGENEOUS (by t)*, *J6*: v13's registered words (Appendix D).

**Hardware and firmware.** The same board as the notes: one Pico 2 W (RP2350), the CYW43439 on gSPI at 25 MHz,
the Wi-Fi firmware build embassy ships (`7.95.61 (abcd531 CY)`). The host driver is embassy's `cyw43` with local
patches (diagnostics, recovery, and for the tests the hooks that make crossing reads). Every result was taken with
a 4-byte F1 response delay (the datasheet default); current upstream embassy uses 16 bytes (§3, §8). One board and
one firmware build: every result is "this happened here". The reproducer runs whose build features are recorded
(v1–v3 in the log, v10–v13 in their launcher, v13 also in its registration) used the `ap-soak` build: a hidden
access point, monitor mode on channel 6 and continuous Wi-Fi scans, so frames reached the host throughout. For
v4–v9 no build line was recorded; their load is assumed the same, not known. The per-read failure rates of v1–v13
are for that load (or, for v4–v9, presumably so). v14 ran with scans off: with monitor mode on, about 1 in 24,500
crossing test reads failed; with monitor mode off, none in 64.5 M (§6).

**What was not done.** Nothing was learned by disassembling or searching the radio firmware; its licence forbids
it, and none was attempted. What happens inside the radio is therefore inferred from the bus, and labelled so.

**Why study a state current drivers avoid.** By source reading of the two bulk backplane
paths (read and write) in embassy's `spi.rs` at upstream commit `223561b25` ("split backplane transfers at 4 KiB",
PR #7689, merged in `c7b8dd7bd`), each transfer is capped at the bytes left in its 4 KiB page (`BACKPLANE_PAGE_SIZE = 0x1000`); because
4 KiB divides the 32 KiB window, that also keeps the window edge. So on those paths no single transfer contains a
4 KiB boundary `[source]`. Other callers were not audited. pico-sdk's Bluetooth ring transfers (`cybt_mem_read`,
`cybt_mem_write`) split the same way since PR #1362, as reported by a survey of its published source made for this
work by an AI agent (three of its quotes spot-checked) `[source]`. Everything in the reproducer sections below was measured with that split turned off on purpose. The
results say how the failure works; they are not a reason to drop the split.

## 1. Symptom and signature

The board logged continuously from late October to mid December 2026. On the builds before the split (the driver
of the time, later with the diagnostics, recovery ladder and status-word changes of §3):

- Both radios stopped. Bluetooth's receive loop spun on the same "work" signal (about 4,200 checks a second on the
  first two wedges; ~200–340/s on later builds), starving Wi-Fi, until the application's watchdog reset the board
  `[board ×2]` for the first rate, `[board ×3]` for the second (0.3.5 ~339/s, 0.3.6 ~204/s and ~205/s).
- Every backplane read observed returned one and the same word: the ring index IN read back as the value stored at the
  ring's read position (the first two captured wedges, 10-28 and 10-29), and on the third (2026-11-02), the first with a firmware that
  printed the chip id and gSPI status alongside, the chip id register read back as that same word `[board ×3]`.
- The gSPI status word of those reads had bit 0 set; the datasheet (002-30348, Table 5) calls bit 0 "Data not
  available — The requested read data is not available" `[source]`.

This is the state AFTER the failure has begun. §5 shows that the first failing read is different: it is partly
correct. README §9 described the stale-word state as the signature; that description is right for the
state, not for its start.

How often: on the build without the split, 6 wedges in 168.3 h (2026-11-22 to 11-29, the week before the split
was ported) `[board ×6]`. Earlier rate estimates ran from about one in three days (early November) to one a day;
whether the rate changed could not be told from the counts. These counts were rebuilt from detection lines (the
bad-index, recovery and restart reports). A wedge whose stale word has bit 5 clear prints none of them on those
builds (§4) and ends only at the watchdog, so it may be missing from the counts: the rate before the split may
have been higher than stated, not lower.

## 2. Where it starts: a read across a 4 KiB boundary

The ring is a 4 KiB buffer in the radio's RAM (README §9). On this board the ring block's base read `0x6861c`, so
the ring itself straddles a boundary: its read window `0x6961c..0x6a61c` crosses the 4 KiB boundary at
`0x6a000`, which is host read index 2532.

- In 24 of 24 independently captured wedges with a known read index (2026-10-28 to 2026-11-28), the index was 4 to
  40 bytes past that crossing (2536..2572), consistent with the read that had just happened being one that
  spanned `0x6a000` (no record of that read itself was captured) `[board ×24]`. Most of the 24 were captured before
  the access point and monitor mode were added to the board's load on 2026-11-22. A 40-byte window is about 1 % of the ring. (An earlier count of "28 of 28" included four repeats:
  five wedges on one boot of one build print the same first capture.)
- The base read `0x6861c` on 37 of 37 boots that print it (builds since 2026-11-29, through 2026-12-16; count:
  `grep -c BTBASE` over the board's daily logs 2026-11-29..12-16, 37 lines, all `6861c`, the same with or without `-a`;
  35 through 12-15, and the two on 12-16 are the 06:08 UTC restore boot of 0.3.43 and the 07:01 UTC boot of the
  phase 0b test build 0.3.59) `[board ×37]`. The boots where the 24 wedges were captured did not print it; it is assumed the same there.
- The ring crossed that boundary roughly 1,600 times an hour (an estimate from record lengths), about one wedge per
  38,000–61,000 natural crossings. A deliberately crossing read fails at a similar rate, once in about
  30,000–53,000 (v3, v4, v8; §5), which supports the reproducer being the natural failure rather than a second one.

## 3. The fix, and what does not fix it

**No bulk backplane transfer across a 4 KiB boundary.** embassy PR #7689 caps each transfer of the SPI backplane
read and write at the bytes left in its 4 KiB page (merged 2026-12-08). pico-sdk had done the same for its Bluetooth ring
transfers since PR #1362 (2023), described there as "Change from Infineon to fix the BT buffer corruption which
occurs when making heavy use of BT and WIFI at the same time" `[source]`. The same Infineon change (with
cyw43-driver #77) also raised the F1 response delay from 4 to 16 bytes `[source]`. The PR's own body reports 5
wedges in 6 runs without the split and 0 in 6 with it, on a different workload `[source]`. As of 2026-12-18 the split is in no
release: the latest release of the `cyw43` crate, 0.7.0 (2026-03-20), predates both it and the 16-byte F1 response
delay (PR #7715); its SPI bulk paths split transfers at 64 bytes and at the 32 KiB window but not at 4 KiB, and it
sets a 4-byte delay `[source]`. The upstream commit's
message describes the failure more strongly than this report does ("while an F2 frame is pending", "until the
chip is power-cycled"). The second is consistent with §4 (the in-place restart power-cycles the radio). The first,
a condition on a frame already pending, was not tested as such here. What the host
saw: §6 finds an association with a frame becoming available during the read, and in v10 also failures in reads
with no such arrival (321 in 29.2 M; "no arrival" is every other read, a frame already waiting included); those
reads ran with monitor mode and scans on, as the recorded reproducer builds did. In v14, of the 562 monitor-on
hits, 299 had a frame become available during the read, 112 had one already waiting before the read and still
waiting after it (status bit 8 set before and after, with the status bits above it, packet length included, unchanged), and 151 had neither
`[registered, printed]`; no rate by that state was computed. That switching monitor mode on matters comes from v14's randomised contrast, with scans off (§6;
received traffic or another effect of the mode, not separated). With monitor mode off, v14 counted 0 data frames,
and in its gate run (phase 0b), under the same switch, no F2 packet of any kind (events included) became available
during a monitor-off test read; v14 saw no failure in 64.5 M crossing test reads there `[post hoc]`. Applying v10's no-arrival
rate to those reads would give roughly 450–710 (the low end after removing the share of v10's reads that were
protected repeats), but that is a naive extrapolation across a changed load: v10's rate comes from its passes
without a command, in a run that also issued commands, with monitor mode on and scans running, and v14's QUIET
total counts every test read `[post hoc]`. In the bench run's GET-command hits, no answer was already waiting
before the read (status bit 8 not set) `[post hoc]`; in v14's monitor-on hits, one was in 112 of 562 (above). Which part of the receive path matters is not known. (The reproducer and hazard tests of §5–§7 ran with the split turned off on purpose.)

On this board:

- With the PR's diff (two files: the page-size constant and the two bulk paths) ported onto the board's build (the
  split only; the response delay stayed at 4 bytes), the registered prediction held: "ZERO BADWP episodes with out
  in 2532..2600 on 0.3.38", i.e. no bad-index report in the boundary range (registered 2026-11-29, 4 minutes after
  the flash and before any result; read at 3 and 7 days) `[registered]`. That rule can see only wedges whose stale
  word has bit 5 set and is an implausible index (the bad-index report fires only then). Beside it, not part of the
  rule: no bad-index, recovery, restart or stall line of any kind at the 3-day read; the 7-day read records 0
  registered episodes, without that inventory. The 168 h are 141 h + 27 h logged, with 21 minutes unlogged and a reboot after a power cut on
  2026-12-05. At the previous week's rate (6 in 168.3 h), a quiet 168 h has probability 0.25 %; allowing for a rate
  known from only 6 events, about 1.6 %.
- Re-counted from the logs on 2026-12-15 over every standing-firmware window on the split builds (0.3.38, the port;
  0.3.43, the port plus the recovery fix of §4): **0 wedge episodes in 309.9 h** (15 windows; 240.1 h + 69.8 h).
  An episode was defined before counting: any restart, bad-index, stall or ring line, any watchdog or unexplained reset, or a
  gap over 180 s in the once-a-minute status line. The one gap found was a power cut of the logging PC
  `[board, count]`. For one class the count depends on the watchdog: on 0.3.38 a wedge whose stale word has bit 5
  clear prints no detection line, so it would show only as a watchdog boot (counted). A stall ended by a reflash
  before the next status line would be missed. At the last pre-split week's rate the 309.9 h would expect about
  11; even at the slowest rate estimated here (about one in three days, early November) P(0) ≈ 0.014
  (illustration, not a test).
- No visible cost to Wi-Fi scans, Bluetooth advert counts or monitor-mode delivery over the first ~25 h of the
  split build, against day-to-day spread `[board ×1]`.

Read this as "0 in 309.9 h, one board, a port and its successor build", not as "the split prevents the failure".
The merged upstream commit itself was not run here: the count is for the local port and its successor build,
not for upstream main.

The same 309.9 h also bear on a second question. pico-sdk PR #3027 (open) reports out-of-range ring-index reads on
a transport that already splits at 4 KiB, i.e. possibly a second, non-crossing fault. No such episode appeared here
in 309.9 h with the split on `[board, count]`.

**What did not fix it** (all on builds without the split):

| Change | Result | Label |
|---|---|---|
| Turning the driver's gSPI status word off (the change proposed first in embassy issue #7081, open on 2026-12-08) | 5 wedges in 10.1 days before, 6 in 8.2 days after: not distinguishable | `[board ×11]` |
| A recovery ladder before a restart: clear the interrupt, reset the backplane window, a KSO wake, a Bluetooth wake request | every rung failed on 13 of 13 wedges | `[board ×13]` |
| Raising the F1 response delay from 4 to 16 bytes (embassy PR #7715) | its author reports 2 of 3 runs still wedged at 16 bytes without the split, and that 16 stops "data not available" on healthy reads `[source]`. Not tested here (upstream main already uses 16 bytes, `98f1783a7` (not in release 0.7.0), so this is also "old vs current upstream"). | `[source]` |

## 4. Recovery: restarting the radio in place

Before the in-place restart (below), the application's watchdog ended every recorded wedge by resetting the whole
board; the radios were deaf for about
40 s each time (the application's start-up line, HELLO, 40–43 s after the first wedge line, on nine wedges) `[board ×9]`.

**In-place restart** (firmware 0.3.7): after 32 consecutive failed checks, the driver drives `WL_REG_ON` low for
20 ms and re-runs its own bring-up (gSPI setup, Wi-Fi image and board settings, Bluetooth patch, ring pointers),
without resetting the microcontroller. Registered predictions (PRE-REG B, 2026-11-11) were met on the five real
wedges that followed: the restart succeeded every time (the restart's log line `REINIT ok` after 808–813 ms), no watchdog reset, radios back
within about 2 s, wedge rate unchanged `[registered]` (5 of 5).

**A detection gap.** On builds before 0.3.43 (the entry test before v4's change), the
driver decided whether the ring needed attention from bit 5 (`I_HMB_FC_CHANGE`) of the interrupt status word, and
only then checked for a stale read. In the stale state the interrupt word IS the stale word, so when the stale
word happened to have bit 5 clear, the ring code never ran, the check never fired, and only the watchdog ended it.

- v3: 2 of 6 reproduced wedges had bit 5 of the stale word clear → **SUPPORTED** `[registered]`.
- v4: the entry test was changed to check for a stale read first, then bit 5. 12 reproduced wedges, each found
  and restarted by the ring's own check (`REINIT ok` 816–818 ms), no forced restart, no watchdog reset → **FIXED
  (as far as this test goes)** `[registered]`. Four of the 12 had bit 5 clear in every entry test (32 of 32), so
  needed the change; a fifth had stale word 0 and a single stale entry test, and how it reached the restart was not
  traced. Stated limit at registration: no old-code control arm on that build; a wedge with no test reads running
  is not this test.

In bounded form: on this board, with the changed entry test, 12 of 12 reproduced wedges were restarted in place by
the ring's own check. The standing firmware (0.3.43) carries the change, copied by hand from the test branch and
checked by host tests only; no wedge, reproduced or natural, has run on that build (§3), so it is untested there.

**Upstream.** By source reading at embassy main `8b3dfe71a` (2026-12-11; `bt_has_work` and the runner's interrupt
handling only), upstream has no wedge detection and no recovery path in those places: `bt_has_work` reads the
interrupt status once and returns its bit 5; the runner clears "data unavailable" and treats it as ignorable
`[source]`. So the gap above does not exist upstream in that form, because nothing is detected there. By the same
source reading, not observed upstream: a wedge whose stale word has bit 5 set would drain the replayed ring
endlessly (the spinning loop of §1); one without bit 5 would leave Bluetooth silently idle; in the places read,
nothing else would end it (an application watchdog would, if the application has one). Upstream relies on prevention: the split (§3), which
was not run here on upstream main.

## 5. A reproducer, and the failing read on the wire

**Reproducer.** With the split turned off, a test task issued 64-byte backplane reads that start a few bytes
before `0x6a000`, so each is one transfer over the boundary, alternating with the same reads cut at the boundary:

- v1 and v2 each hit the stale state within seconds of the first crossing reads, but each run ended early in a
  watchdog reset and was scored **INCONCLUSIVE** `[registered]`. v2's scored event was badly chosen: the wedge
  came and no restart followed, so the event the rule counted never occurred.
- v3: **REPRODUCED** — 6 hits in 214,625 crossing reads (one per 35,770); 0 in 1,180,498 of the same reads cut at
  the boundary `[registered]`. Across v1 and v3 the cut reads gave 0 in 1,405,266.
- v4: 12 hits in 490,061 crossing reads (one per 40,838). v8, 26,751,595 test reads of varied lengths and places
  (protected repeats included): one per 53,290 `[registered]`.

**At the RP2350's data pad, the command and data matched the driver's record.** The three
radio lines reach no header pin, so no external probe can watch them. A second PIO block on the RP2350 sampled the
gSPI data pad on both clock edges into RAM, and the result was decoded against the driver's own record of each
transaction: in every captured failure the failing read's command was on the pad as the driver issued it, and the
data on the pad were the data the driver was handed (v5: 4 of 4 dumps; v6: 13; v7: 31) `[registered]`. The
decoder chose the sampling point that lined the capture up with the driver's earlier transactions (just after the
rising edge; recorded as the same on all four of v5's dumps, not restated for v6 and v7), so an error shared by both PIO blocks, such as a common sampling-point or clock
error, would pass unseen. Digital only, 6.7-ns samples, at the RP2350's pads: it is consistent with the fault
lying beyond the RP2350's pads, toward the radio, but it says nothing about the board between them, about analog
levels, or about settings the host chooses (such as the response delay).

**The first failing read is partly correct.** The decoded dumps show what the read returns
`[dumps]`:

- fresh memory up to the 4 KiB boundary (in 15 of the 26 dumps that show it, up to one word before it), and from there on the words that
  last passed through the same word positions of the radio's read buffer, i.e. the previous read's words, position
  for position ("replay");
- a unique replay fit in 26 of 26 dumps whose content can show it (v5 4, v6 8, v7 14), and no v5–v7 dump that
  contradicts it; in the others either old and fresh content are the same words, so the dump cannot tell, or several cuts fit
  (v7's `0x67000` boundary, where memory was near-constant: 8–16 cuts fit);
- the status word read straight after has bit 0 set ("data not available");
- the cut is at the boundary or one word before it, mixed even for reads that start at the same place: one word
  before in 15 of the 26 (v5 and v6 6 of 12, v7 9 of 14). The cut is fitted per dump, at one of those two places.

v5's first description ("one word missing, the rest one word early") was an artefact of test reads stepping 4
bytes at a time; v6's 32-byte reads showed replay. The replay model was formed after v6 and v5's four dumps were
reinterpreted under it; the decoder's replay scoring was extended after v7 to score the production read below. Everything after that first read is the stale state of §1.

**The production read fails the same way.** In v7 one captured failure was not a test read but the driver's own
44-byte read of a new packet from the ring, 20 bytes before the boundary and 24 after: its first words were new
data, and the three words after the boundary that had a history in the log equalled the old words of the same
buffer positions `[dumps]` (one event).

**Five of six boundary arms registered besides the ring's occurred; the sixth was voided.** v7 registered four
boundaries: `0x6b000`, `0x67000`, far RAM at `0x43000` (outside the Bluetooth buffers) and the image area at
`0x23000`, chosen by address only. All four **OCCUR**, and with v6's `0x69000` that is five of six boundary arms
registered `[registered]`. The sixth, v6's `0x40000`, lies on a 32 KiB backplane-window edge, which is not crossed in
one transfer on the paths read, because they never let one transfer run past the window edge `[source]`; it
registered NOT SEEN and was voided for that reason before v7.

Not everything went as expected. v6's 8-byte reads gave 1 hit where ~10 were expected (UNCLEAR). In v7 the
32-byte question came out "anything else": two fixed places (k 4 and k 16, k being the bytes before the boundary
at which the read starts) occurred, another (k 28) gave 0 in 283,985, and
the one hit counted there was the ring's own read above; the registered expectations were wrong on P40
and on k 16 `[registered]`.

## 6. When the hazard is high

Four registered results, one post-hoc reading, then a randomised test of direction (v14).

**A received frame during the read.** v10, crossing test reads outside command passes: reads during
which a received frame became available to the host (gSPI status bit 8 rose across the read) failed 293 in 17,516
(1 per 60); reads with none, 321 in 29,172,883 (1 per 90,881); ratio 95 % interval 1,293–1,787 → **CONFIRMED**
`[registered]`. This is an association. It does not show which way the dependence runs.

**A window after a command.** In passes straight after the host wrote a command (an "ioctl") on F2,
crossing reads failed far more often in a narrow time window locked to the end of that write: 640–680 µs
after it, 329 hits in 10,292 reads against 16 in 138,676 elsewhere (ratio 277) → v10 T0 **WINDOW**, T1
**PASS-LOCKED** (locked to the pass, not the batch; of the two pass clocks the write clock leads, printed without a
word) `[registered]`. The commands in v10 were the application's own scan requests and status queries. v10 had no
blind recount, and two deviations are on record: its closing line was dropped by the host (the end was taken from
the run's own time-cap line) and it was flashed with a different command-line parameter than written. (The same
window has two denominators in the scorer's own output: 10,292 reads for T0 ("reads that can fail, not
the first of a batch") and 10,298 for the stated-in-advance arrival split ("all reads that can fail": 8,474
with an arrival + 1,824 without), with the same 329 hits; the 6-read gap was not traced.)

**Each command kind has its own window.** v12 sent the four GET kinds before batches: crossing
reads in those passes failed about 8 times as often as the base rate (T0 **UNCLEAR** as registered: ratio 8.12,
95 % 6.98–9.43, against a rule of lower bound ≥ 10 for ACCELERATES and upper < 3 for DOES NOT) `[registered]`, and
A, C and S each had a time **WINDOW**; L was **UNDERPOWERED** `[registered, recount]`. (The recount reproduced T0's
ratio, 8.1, but its brief left out T0's rule, so T0's word was not recounted.) A bench run before v13 placed the
windows in transaction time: A 364–380, C 288–304, L 308–324, S 312–340 µs, the same for passes where the driver's
window write was cached and where it was written `[bench]`. v13's hits fell in the same places (A at the 360 µs
bin, C 280, L 300, S 320) `[registered, printed]`. Post hoc, an earlier pattern fits the same picture: in v11,
269 of 800 hits were at the test read with exactly five memory reads before it in its batch, and v12's scan-command
cell sat near 620 µs after the write `[post hoc]`.

**Mostly when the read lands.** v13 asked whether a non-crossing "filler" read before the
crossing read, or the driver's window write inside its call, changes the hazard at the same transaction time, with
five arms drawn at random per command (Appendix D). Pooled over matched transaction times the filler does not
change the failure rate two-fold either way (rate word TIME, kinds A, L and S, 95 % 0.871–1.12); it shifts the hazard window
+7.6 µs (99 % 6.97–8.17) later in every kind, so the registered gate reads HETEROGENEOUS (by t); the window write likewise reads TIME
`[registered, recount]`. With the driver's own timing, adding the filler HARMS overall (95 vs 55 hits), but by kind
it raises A and lowers L and S: a delay moves the read in time, into one kind's window and past another's.

**A single reading (post hoc).** The following was formed after the data, with criteria and nulls
written down before any number was computed; it is exploratory `[post hoc]`:

- On v10's scan command, the share of reads during which a frame became available is 0.81–0.84 in 640–680 µs
  after the write, the registered window; 0.26 in the bin before, ≤ 0.04 elsewhere; 82.4 % of all such reads fall
  in the window. The same profile on a clock that starts at the batch, which the random wait decorrelates, does not
  line up.
- In the 212 hits of the bench run before v13 (kinds A, C, L, S), in no hit was an answer already waiting before
  the read; in most, one became available during the read (A 35/45, C 57/68, L 29/42, S 32/57), and its length
  matched the kind's (540 bytes for A, C and L; 258 for S). A, C and L share one answer length, so the length
  separates S from the rest only; it cannot show that a hit in A, C or L saw that kind's own answer.
- Inside v10's window, reads with NO arrival failed more often than reads with one (121 in 1,824 against 208 in
  8,474; numbers stated in advance in v10, without a word) `[registered, printed]`. So the window would be about
  the answer's arrival period, not about an arrival during the read itself.

Read together, the post-command window would be the period in which the command's answer frame is being
delivered, per kind. The per-kind arrival timing itself was not measured (no data set holds an arrival-time table
for A/C/L/S). Hits are selected by the hazard, so "an arrival during the hit" is partly what selection would
produce; the length match (for S) and "never already pending" are parts that selection on the hazard does not
obviously produce.

**Does switching monitor mode on raise it?** v10's association (above) is not a test of direction. v14 tests a
direction for one manipulation, monitor mode on or off, randomised, after a gate.

*The gate (phase 0b).* 2026-12-16 07:01 → 12-17 07:03 UTC: 24 h of v10's test reads with no Wi-Fi scans and monitor
mode switched per segment as in v14, to check that enough frames arrive under test load. Its measure, m-hat, is the
BUSY arm's arrival share (the share of test reads during which an F2 packet, events included, became available)
divided by v10's; POWER OK required m-hat to reach the plan's threshold: 0.7 if the share of segments lost was
at most 0.1 %, else 1.0. It read **NOT VALID as registered**: the run's closing log line (`BW done`) is not
in the host log. The firmware ran to its 24-h cap (1,040 segments, one boot, 0 stalls, 0 scans, 0 segments lost,
every arm set and read back as drawn) and printed its end-of-run summary line (`BWV TIME`); the host then dropped one
line (its drop counter 0 → 1 at 07:03:44), the same loss as v10's end. Delivery and power were therefore not read.
Printed beside them: BUSY 21.1 frames per second of test reading, QUIET 0; BUSY arrival share 1.80e-3, m-hat 1.99
`[registered, printed]`. The author then accepted `BWV TIME` as the end line, as for v10
(a recorded deviation, decided after the NOT VALID read-out had already printed m-hat 1.99, so knowing it would read
POWER OK; no read-out prints hits by arm). One exposure is disclosed in v14's registration: on 2026-12-16 between
07:02 and 07:07 UTC, before that acceptance, a liveness check by the operator (the AI assistant) printed the raw lines of phase 0b's
segments 0–2, showing their hits (segment 0, BUSY, ended on a hit; segment 1, QUIET, had none; segment 2, BUSY,
restarted); later checks counted lines and boots only. Re-read with `BWV TIME` as the end, phase 0b is VALID (lost share
0.0000); DELIVERY FLOWS (no stall line; no run of three consecutive BUSY segments, ended without a restart, each followed
by a free-buffer pool ≤ 4 (longest run 0); and none of 303 BUSY segments with ≥ 10 s of reading delivered 0 frames,
against a limit of 5 %); POWER OK (m-hat 1.99 ≥ 0.7, the 0.7 threshold applying because the lost share was
≤ 0.1 %); MANIPULATION OK (BUSY ≥ 1 frame per second and QUIET ≤ 1/20 of BUSY); CONTRAST OK (QUIET's arrival
share, 0, ≤ 1/4 of BUSY's).

*v14.* Monitor mode is switched by the experiment: v10's test task (random crossing
reads on the ring's line, 12 per pass), with scans off, the split off and F1 delay 4, in segments of up to 2 minutes
(any hit, counted or not, ends a segment), monitor mode on channel 6 (BUSY) or off (QUIET), randomised within pairs of
segments (2026-12-17 11:33 → 12-18 12:36 UTC; one boot, 1,150 segments, 575 pairs, none lost). The outcome is whether
a segment that survives its first 5 s ends on a counted failure (a crossing-read failure that meets the registered
counting predicate), scored by an exact within-pair sign-flip test. Of 389 tested pairs, 376
failed in BUSY only and none in QUIET only: **RAISES** (p = 2⁻³⁷⁶ ≈ 6.5 × 10⁻¹¹⁴, the same with every dropped pair
counted against it, none dropped) `[registered, recount]`. That p is conditional on the hashed draw behaving as fair,
independent coin flips. The arm order is generated from one 32-bit key, so the literal randomisation distribution
(over all keys) cannot give a p below 2⁻³²; that it gives one below 0.01 rests on the same fair-flip assumption
and was not checked by enumerating the keys. As registered: "switching monitor mode on (received-frame
traffic to the host — receive processing, delivery and host draining together — or another effect of switching
monitor mode) raised the chance that a 120-s segment of crossing test reads that survives its first 5 s ends in a
counted failure, in at least some segments …". The registered manipulation check passed: BUSY delivered 30.6
frames per second of test reading, QUIET 0 `[registered]`. No QUIET segment ended on a failure of any kind (562 BUSY
segments did) `[registered, printed]`. Those 575 QUIET segments each ran the full 120 s: about 64.5 M crossing test
reads with 0 failures (all test reads, protected repeats included, as in v8's rate; a 95 % binomial upper bound of
about 1 in 21 M over that mix, treating reads as independent). BUSY: 562 failures in 13.8 M test reads (1 in
24,548), after a median 8.2 s of reading, with 13 of 575 BUSY segments reaching 120 s `[post hoc]`.

The recount raised one limit. 186 BUSY segments and no QUIET one failed inside the first 5 s, which takes those pairs
out of the test for a reason that depends on the arm. Under the sharp null (no effect in any segment) this exclusion
does not depend on the labels, so it does not bias p (under the fair-flip assumption above); but the worst-case bound covers only lost pairs, not this exclusion, and 376 of 389
describes BUSY segments that survived 5 s, not all segments. Counted with the first 5 s included, the split is 562 to
0 `[registered, printed]`.

## 7. What protects a crossing read

Found while looking for the failure's conditions. None of it is offered as a workaround. The split is what upstream adopted; on this board it is a count (0 in 309.9 h, §3), not proof.

- **Repeating a read.** v8 T1: a crossing read that repeats the previous test read exactly failed far less than a
  new one (25 in 6,690,287 against 168 in 6,685,510; ratio 0.149) → **CONFIRMED** `[registered]`. v8's numbers were
  recomputed by a second analyst who was not fully blind (some result numbers were seen); every count agreed.
  Post hoc, the whole effect sits in one cell: a repeat straight after its twin, 0 in
  5,688,105 (95 % upper bound about 1 in 1.9 M); and more widely, any read ending where the test read straight
  before it ended, 0 in 9,209,983 (the twins plus 3,521,878 reads with another start or length but the same end;
  95 % upper bound about 1 in 3.1 M), against 1 in 34,943 for every other read `[post hoc]`. Bounded form: zero
  counts, so upper bounds only; one board, split off.
- **64-byte reads fail more** than 8, 16 or 32-byte ones: 1 per 29,492 against 307 in 15,047,606 (1 per 49,015)
  for the other three → v8 T2 **CONFIRMED** `[registered]`; post hoc, partly because shorter reads more often end
  where the read before them ended (without the protected reads the excess shrinks) `[post hoc]`.
- **For crossing twins, what carries the protection is the offset past the boundary, not
  the address.** v9 (recount agreed on all four words): with nothing between, a crossing read whose end is the same
  number of bytes past a boundary as the crossing read before it is **PROTECTED**, both on the same boundary (T1: 0
  in 2,786,772) and on another (T2: 0 in 2,789,473), against a base of 144 in 5,574,329; a plain memory read (T3,
  ratio 0.95) or the interrupt-status read (T4, 0.86) between them removed it → **NOT PROTECTED**
  `[registered, recount]`. Only those two kinds of read between were tested. Bounded form: 0 in 5.6 M on this board.
  This is about two crossing reads; in v11 (next) a non-crossing read with the same end did not do it.
- **A non-crossing read did not set it up, in the arrangements tested.** v11: R1 (v9's same-end case with nothing between, replicated)
  **PROTECTED**, 0 in 2,409,234; a short non-crossing read ending where the test read will end, placed before it,
  does not protect (T1 1.58× base, 95 % 1.17–2.13), nor do the other arrangements (R2, T2, T3 **NOT PROTECTED**);
  registered reading "**H1 or delay**": any memory read between undoes the protection, or the time it adds does,
  and v11 cannot tell which. Registered workaround verdict: **NOT A CANDIDATE** `[registered, recount]`. The
  non-crossing reads themselves did not fail (0 in about 5.5 M each; stated in advance, no word)
  `[registered, printed]`.

## 8. Interpretation (inference)

Nothing here was observed inside the radio. This section is an inference from the bus and from public sources,
and should be read as one.

- The only reason for the split given in the public sources read (published driver code, the datasheet, issue
  threads) is in Infineon's Linux Bluetooth-over-SDIO code
  (`bt_shared_sdio.c:223`, Infineon/ifx-backports): "To avoid SDIO access crosses AXI 4k address boundaries
  crossing" `[source]`. pico-sdk took the split from Infineon without a comment in the code. No general WLAN
  driver read here (cyw43-driver core, WHD, mainline brcmfmac, bcmdhd, NuttX) splits at 4 KiB; they split only at
  the 32 KiB window `[source]`.
- The AXI protocol specification states the rule as a prohibition on what may be issued: "A transaction must not
  cross a 4KB address boundary. This prevents a transaction from crossing a boundary between two Subordinates."
  (Arm IHI 0022 Issue L, *AMBA AXI Protocol Specification*, §A3.1 "Transaction request", p. 43) `[source]`. The
  specification does not say what happens if the rule is broken; it only forbids it. In the sources read here,
  that the CYW43439's backplane bridge is AXI at all rests only on Infineon's comment above.
- **Inference:** to keep this rule, a bridge that turns the host's read into AXI
  transactions has to split a read that crosses a 4 KiB boundary into transactions that do not cross it. The
  observed onset is consistent with
  such a bridge sometimes not being ready for the part after the boundary in time: fresh data up to the boundary, then whatever
  its buffer last held, position by position, with "data not available" set (§5). It does not explain the cuts one
  word BEFORE the boundary, which are more than half of those the dumps show (15 of 26, §5). That it
  is not ready more often while a frame or a command's answer is being delivered (§6) would fit a bridge or memory
  path shared with the receive side. v14 shows that switching monitor mode on raises the chance that a segment of crossing reads that survives its first 5 s ends in a failure, in at least some segments (through
received traffic or another effect of the mode), without saying where. None of this is known; it is the simplest reading of the evidence.
- **An alternative reading: the response delay.** Infineon's change raised the F1 response delay to 16 bytes in the
  same step as the split, and every result here used 4. A longer delay gives the radio more time before the first
  data word; whether it changes the crossing failure on its own is untested here, and one report says it does not
  prevent it (§3) `[source]`. A comment pico-sdk deleted in the same change pointed at read timing too: "this
  limitation from BT, we need to read twice when spi clock setting is more than 25MHz" (this board runs at 25 MHz,
  so not above the comment's condition) `[source]`. The 16-byte delay was not tested here.
- Not found in the public sources read: what the data bytes hold when status bit 0 is set, or any erratum for this.

## 9. Limits

- One board, one radio firmware build (7.95.61), one host driver lineage, SPI at 25 MHz, a 4-byte F1 response
  delay throughout.
- The fix result is a count with no failure, from a port and its successor build; the merged upstream commit was
  not run here. The count's episode rule relies on the watchdog for wedges whose stale word has bit 5 clear, and would
  miss a stall ended by a reflash before the next status line; a recovery-ladder line counts only through the
  restart line that follows it. The pre-split rates count only detected episodes
  and may be low.
- The tests run with the split off, on purpose; their rates are for a state current drivers avoid.
- Switching monitor mode on raises the chance that a segment of crossing reads that survives its first 5 s ends in
  a failure, in at least some segments (v14, RAISES).
  Whether received traffic does it, and through which part (receive processing, delivery, host draining), or
  whether another effect of the mode does, is not separated. The post-command window's mechanism is a post-hoc
  reading.
- Most natural wedges counted here were captured before monitor mode was in use (§2), and v14's monitor-off arm
  also had scans off, so v14 does not show that a radio with monitor mode off avoids the failure.
- The per-read rates (v1–v13) were measured under the `ap-soak` load (monitor mode on, continuous scans), as
  recorded for v1–v3 and v10–v13; for v4–v9 that load is assumed, not recorded. They do not describe a radio with
  monitor mode off (v14: none in 64.5 M) or with scans off (v14 monitor on: about 1 in 24,500).
- The ring base was read only on boots since 2026-11-29; earlier boots are assumed the same.
- Whether the failure first reported in embassy issue #7081 (open on 2026-12-08), on a different workload, is
  the same one was not tested.
- Not answerable here: a second board, a Pico W (RP2040), the 7.95.49 or 7.95.75 builds; what inside the radio
  fails; why the cut is one word before the boundary in 15 of 26 dumps; the ring base on builds that did not print it.

## 10. Open

| Question | State |
|---|---|
| Does switching monitor mode on raise the chance that a segment of crossing reads ends in a failure (direction, not association)? | RAISES, for segments that survive their first 5 s, in at least some segments (v14, §6); received traffic vs other effects of the mode, and which part of the traffic, not separated |
| F1 response delay 4 vs 16 bytes | not tested; outside this report's scope |
| The merged upstream split on a long run | not run; outside this report's scope |
| Bus clock below 25 MHz; whether crossing writes slip too; "read between" vs "time between" (H1 or delay) | not scheduled: lowest value, or a risk to live RAM (writes) |
| A second board, another chip host, other firmware builds | needs hardware not on hand |

## Appendix A. Method

- **Pre-registration.** From the time-of-day test (2026-11-11) on, every test that carries a verdict word was
  written down before its run, with one exception (below): hypothesis, counting rule, exclusions, voids, the words and the thresholds that
  produce them, and (from v8 on) a randomisation seed drawn before the run. The registered text is committed
  before the flash (one exception: the split port's registration was written 4 minutes after its flash, because it
  needed the ring base the new firmware printed, and before any result) and never edited afterwards; corrections
  are added beside it.
- **Cold reviews.** Each design was reviewed by fresh AI reviewers (see Who did what) with no part in writing it, usually by
  re-simulating the design against planted faults, until a round found nothing that needed a design change.
  Results were reviewed the same way before anything was posted.
- **Scorers with self-tests.** From v9 on, the scorer is a program written and frozen before the run, pinned by
  hash at registration, and shown to fail on planted faults in synthetic logs.
- **Second counts.** v8 was recomputed by a second analyst who was not fully blind. From v9 on (not v10), a second
  analyst (a fresh Claude instance) received only the frozen rule text, the source files that define the log lines, and a copy of the raw log,
  in an isolated folder, and recomputed every number with their own code before the scorer's result was committed.
  Every recount agreed with its scorer on every registered word it was given, except v12 T0, whose rule its brief
  omitted (the ratio agreed).
- **Who did what.** An AI assistant (Claude, Anthropic), working with the author, drafted the test designs,
  firmware changes, scorers, analyses and this report, and operated the test runs (flashing, monitoring, scoring).
  The author set the goals. Under a standing go-ahead given during v7, the assistant chose, registered and ran v8 to
  v10 without separate approval; from v11 on the author asked for or approved each design, and approved v14's
  registration and flash individually. The cold
  reviewers, the second analysts of the recounts and the agent that surveyed pico-sdk's source were fresh Claude
  instances with no part in the work under review; that limits how independent they are, since they share the
  assistant's model family. Drafts of this report were also reviewed against the evidence by a panel of models from
  other families (GPT, Grok, Gemini) beside Claude, in several rounds; the assistant checked each finding at the
  source before changing the text.
- **Randomisation inside the run.** v8 on draw each test read's place and kind from a seeded hash; v13 draws the
  arm per command; v14 draws the arm order within each pair of segments. The scorer checks the draw from the log.

## Appendix B. Runs

Names in the table: L*n*, reads of *n* bytes (v6); P69 and P40, reads across the boundaries at `0x69000` and
`0x40000` (v6); F*n*k*m*, *n*-byte reads at one fixed place starting *m* bytes before the boundary (v7); P1–P3,
PRE-REG B's predictions (§4); W1, v5's word for command and data matching the driver's record (§5); T*n*, R*n*, V,
the registered questions of v8–v14 (§6, §7, Appendix D).

| Run | Date (UTC) | What it tested | Registered words |
|---|---|---|---|
| PRE-REG A | 2026-11-11 → | wedges bunch by time of day | NOT SUPPORTED (2 of 5 in the window; ≥ 7 of 8 unreachable) |
| PRE-REG B (0.3.7) | 2026-11-11 → 11-18 | in-place restart | P1, P2, P3 MET (5 of 5) |
| PRE-REG C | 2026-11-15 → 11-18 | is the debug probe needed | NOT REQUIRED |
| split port (0.3.38) | 2026-11-29 → 12-06 | "ZERO BADWP episodes with out in 2532..2600" | held at 3 d and 7 d (0 at 71.9 h and at 168.0 h) |
| v1 (0.3.39) | 2026-12-09 | crossing reads reproduce | INCONCLUSIVE (stopped early, 1 event) |
| v2 (0.3.40) | 2026-12-09 | same, with restart handling | INCONCLUSIVE (stopped early; scored event badly chosen) |
| v3 | 2026-12-09 | reproduce; recovery gap | REPRODUCED; gap SUPPORTED |
| v4 | 2026-12-09 | the entry-test change | FIXED (as far as this test goes) |
| v5 | 2026-12-09 | bus watch at a failure | W1: as issued, as received (4 of 4) |
| v6 | 2026-12-09 | read lengths and boundaries | L32, P69 OCCUR; L8 UNCLEAR (1 hit, ~10 expected); P40 NOT SEEN, voided (window edge) |
| v7 | 2026-12-09 | four more boundaries; fixed places | all four boundaries OCCUR; 32-byte question "anything else" (k 28: 0 in 283,985); F64k32 UNCLEAR |
| v8 | 2026-12-09/10 | repeats; read lengths | T1 CONFIRMED (repeats protect); T2 CONFIRMED (64 bytes worst) (second count, not fully blind) |
| v9 | 2026-12-10 | what carries the protection | T1, T2 PROTECTED; T3, T4 NOT PROTECTED (recount agrees) |
| v10 | 2026-12-10/11 | frame arrival; post-command window | T0 WINDOW; T1 PASS-LOCKED; T3 CONFIRMED (no recount; two deviations noted) |
| v11 | 2026-12-11/12 | can a non-crossing read set the protection up | R1 PROTECTED; R2, T1–T3 NOT PROTECTED; "H1 or delay"; workaround NOT A CANDIDATE (recount agrees) |
| v12 | 2026-12-14 | "get" commands and their windows | T0 UNCLEAR (not recounted); T1 WINDOW for A, C, S, L UNDERPOWERED; V "b NEAR 620" (post hoc band) (recount agrees on T1, V) |
| v13 | 2026-12-15/16 | filler vs none, window writes, at matched time | T1 HARMS; T2 HETEROGENEOUS (by t), rate TIME; T3 TIME; J6 (recount agrees) |
| phase 0b (0.3.59) | 2026-12-16/17 | arrival share under test load, no scans (gate for v14) | NOT VALID as registered (closing line dropped by the host after `BWV TIME`); with `BWV TIME` accepted as the end (the author, a recorded deviation): VALID, FLOWS, POWER OK (m-hat 1.99) |
| v14 (0.3.60) | 2026-12-17/18 | monitor mode on vs off, randomised in pairs (scans off) | RAISES (376 to 0 of 389 tested pairs) (recount agrees); post hoc: QUIET 0 failures in 64.5 M reads |

## Appendix C. Public sources cited

embassy-rs/embassy: PR #7689 (4 KiB split; commit `223561b25`, merged 2026-12-08 in `c7b8dd7bd`), PR #7715 (F1 response delay; merged 2026-12-03 as `98f1783a7`), main at `8b3dfe71a` for §4; release `cyw43-v0.7.0` (tag commit `84444a19e`, 2026-03-20) for §3; issue #7081. raspberrypi/pico-sdk: PR #1362 (the split for Bluetooth ring transfers), PR #3027 (open).
georgerobotics/cyw43-driver #77 (the response delay, with #1362). Infineon/ifx-backports `bt_shared_sdio.c:223`.
Infineon CYW43439 datasheet 002-30348, Table 5 (gSPI status bits). Arm IHI 0022 Issue L, *AMBA AXI Protocol
Specification*, §A3.1 "Transaction request" (p. 43; restated in §A3.1.2 "Length attribute", p. 44, and §A3.1.3
"Maximum number of bytes in a transaction", p. 45). Infineon/wifi-host-driver
`whd_bus_spi_protocol.c:439` (masks "data not available").

## Appendix D. v13 in detail

Five arms after each GET command, drawn at random per command from a pre-registered seed:

| Arm | Before the crossing read (X) |
|---|---|
| ND | the driver as it runs, nothing added |
| FD | the driver as it runs, plus one 8-byte non-crossing read ("filler") before X |
| N0 | window pre-set before the command, a drawn wait, then X |
| NW | window pre-set elsewhere, so X's own call writes the window, a drawn wait, then X |
| F | window pre-set, a drawn wait, the filler, then X |

Words. *TIME*: the stratified (4-µs strata of transaction time) 95 % interval of the hazard ratio lies inside
[1/2, 2], i.e. neither arm's hazard is two-fold the other's at matched time. *HETEROGENEOUS (by t)*: the
homogeneity gate on D, the shift between the two arms' hits in t, fails: D's 99 % interval, or any kind's D_k
(Bonferroni over four kinds), lies wholly outside ±5 µs; the rate word over the kinds both arms cover is then
printed beside it. *J6*: the registered joint reading when T2's rate word and T3's word are both TIME.

- **T2, filler vs none at matched time (F vs N0):** pooled over matched strata, rate word **TIME** over kinds A, L
  and S, 95 % 0.871–1.12 (C's hit band was not covered by both arms, so C is not tested). The filler shifts X's
  hazard window D = +7.6 µs later (99 % 6.97–8.17) in every kind, so the gate reads **HETEROGENEOUS (by t)**
  `[registered, recount]`. A shift of that size against windows 16–28 µs wide changes the hazard at a given
  instant; TIME says only that the rate pooled over matched times is not changed two-fold or more. The recount notes the by-t result
  sits between the design's tuning points (±6 µs read TIME, ±8 µs read HETEROGENEOUS).
- **T3, X's call writes the window vs not (N0 vs NW):** **TIME**, 95 % 0.867–1.10, D −1.4 µs
  `[registered, recount]`.
- **Joint reading J6** (registered text): "neither effect reaches two-fold at matched t: any workaround effect is
  by moving X in time (T1 says whether that is enough)". The threshold is part of the word: effects smaller than
  two-fold at matched t are not excluded.
- **T1, the driver's own timing with and without the filler (FD vs ND):** **HARMS**, 95 vs 55 hits, 95 %
  1.22–2.45 `[registered, recount]`. At the driver's timing the crossing read lands early (median ~244 µs,
  recount, post hoc); the filler call moves it later, into A's window (A 57 vs 0) and past L's and S's (6 vs 18,
  4 vs 19; C 28 vs 18, interval spans 1) (by kind printed, no word). T1 is a timing contrast, not matched in t, and
  pools kinds that point opposite ways. ND reached 55 hits against a model expectation of about 10.

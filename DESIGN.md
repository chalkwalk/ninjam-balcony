# ninjam-balcony -- Design

What the balcony **is**, and how it works. Why it is built this way is
[PRINCIPLES.md](PRINCIPLES.md) (`PRINCIPLES §N`); what it is for and what it
refuses is [GOALS.md](GOALS.md) (`G1`, `N1`, `A1`); what is still to do is
[ROADMAP.md](ROADMAP.md). Sections are cited as `DESIGN §N`; the numbers are
stable anchors.

*2026-11-08. Agreed with the project owner in conversation; marked **(my call)**
where the choice was Claude's and was not put to them. A companion for any
Ninjam server, built on chalkwalk-ninjam. It began as a roadmap idea in a Ninjam
client's repository, "A listener bot, as a companion repository"; this document
supersedes that sketch where they differ.*

*2026-11-09: moved from `docs/DESIGN.md` to the root, its goals, non-goals and
anti-goals moved to `GOALS.md`, and its sections numbered. Then, from the owner:
chalkwalk-ninjam as the spine, chalkwalk-jambot as the framework, shared pieces
built in jambot, and bring-up and tear-down with the server (§7, §7.1). Prior
art searched (§10).*

## 1. Why

The monthly improv (first Wednesday, 6 pm Pacific) is open to anyone at work,
but only people who install a Ninjam client come, so only players come. The
listener bot takes the barrier to listening -- and to talking to the band -- to
zero: a colleague opens `ninjam.chalkwalkmusic.com`, types a name, and hears
the jam and joins its chat. Nothing to install, no account.

Success: colleagues who would never install a client drop in, listen, say
something, and some of them come back with an instrument. The goals, non-goals
and anti-goals that follow from this are in `GOALS.md`.

## 2. What the listener gets

**The URL is public** (owner, 2026-11-09): anyone who finds it may listen and
chat while a jam runs. **When no jam is running it is one page of static
content** and nothing else -- no chat, no names, nothing that talks to the bot.

**Room closed.** A static page: no jam right now; the next one is <date and
time in the visitor's own time zone>, computed in the page (first Wednesday of
the month, 18:00 America/Los_Angeles) so it never needs editing and rolls over
to next month an hour into the jam (owner, 2026-12-01: by 19:00 an empty room
means it is over, so the page offers the next one). Two ways to keep it: an `.ics` download with a monthly
RRULE (`FREQ=MONTHLY;BYDAY=1WE`, 18:00 Pacific) and a Google Calendar link. The
page polls a tiny status endpoint about once a minute and switches to the
listener view by itself when the room opens **(my call;** the owner asked for
an auto-refresh every 15 minutes -- polling a status is cheaper and lets someone
waiting at 5:58 in on time).

**The banner** (owner, 2026-12-01). One line the organisers set by writing a
text file on the server (`/banner.txt`, outside the bot), shown only while the
room is open with no players -- before the first arrives and after the last
leaves, the half hours of padding either side of the jam; a closed room has its
own view and no banner: "The
improv starts at 6pm: people will join soon" from 17:00 on the day, "The improv
has ended: please consider participating, or listening, next month" from 19:00.
Timers on the VM set it (`deploy/README.md`).

**Room open.** Type a name (unique among current web listeners; a duplicate is
asked to choose another, **my call**), then:

- **Sound:** one stereo stream of the session, about one interval behind the
  band (as every Ninjam participant hears every other) plus under two seconds.
  The page says so in a line, so nobody thinks it is broken.
- **The room:** players, each with their channels and a real level meter, sent
  with the audio so they move with what is heard. Meters are hidden from
  assistive technology.
- **Chat:** the room's chat and the other listeners' lines, the last few
  minutes of history on arrival **(my call)**, a box to type into, and a list of
  who else is listening. Chat is an ARIA live region; player joins and leaves
  are announced.
- **Controls:** volume and mute, the listener's own. Nothing else.
- **Phones:** listening in the foreground is enough (owner, 2026-11-09). Mobile
  browsers suspend Web Audio when the screen locks; the page says so on phones,
  and resumes when brought back.

## 3. What the room gets

- The bot joins as one user, sends no audio, and says on joining what it is and
  that people are listening on the web **(etiquette, from the original sketch)**.
- **The bot is `balcony`** in the user list and in chat (owner, 2026-11-09).
- **Listener chat is prefixed by the bot**, and sent as soon as it is typed,
  within the rate limit (§5); only arrivals and departures are batched: the players see
  `<balcony> <Alice> nice groove!`. Every listener line carries the bot's name,
  so nobody can pass as a player. A `!vote` typed on the web arrives as
  `<balcony> <Alice> !vote bpm 110`, which the server reads as chat, never as
  a vote.
- **Arrivals and departures** are said in chat, **batched: at most one line per
  interval** (owner, 2026-11-09), naming everyone who came and went in it, with
  the count: `Alice and Bob joined the balcony, Carol left (7 listening)`. A drop
  and reconnect within the same interval cancels out **(my call)**.
- **Any player can leave themselves out of the stream** (owner, 2026-11-09):
  `balcony, leave me out`, and the ways people say it. The mix drops their
  channels from the next interval; the page shows them as present but not in
  the stream, with no meter; the bot confirms in the room. It lasts until they
  say `balcony, put me back` (or similar) or leave the room. Their chat still
  reaches listeners -- the room's conversation is not theirs alone to withhold.
  **(my call** on chat, and on the opt-out ending when they leave.)
- **Any player can send the balcony away**, in words (owner, 2026-11-09; the
  jambots' rule, `JAMBOT §8`). The bot tells its listeners the room asked it to
  leave, closes their streams, says goodbye in the room and exits; it does not
  come back until the room is next opened. The phrasing it recognises comes
  from jambot's addressing and language (`BotAddress`, `BotLanguage`), so
  `balcony, leave` and the ways people actually say it both work.

## 4. Votes: the bot never changes an outcome

Same rule as the practice room's bots: if the humans alone reach the threshold,
the bot adds a supporting vote; if not, it does not. The outcome is identical
to the bot's absence. Listeners never vote.

How `ninjamsrv` counts (justinfrankel/ninjam `server/usercon.cpp`, the `!vote`
handler, at f4c0eff): the threshold is `(vucnt * threshold + 50) / 100`, where
`vucnt` is every authenticated user **without the `H` (hidden) privilege** --
channels or not. So:

- **On a server we configure** (the improv room), the bot logs in with its own
  account carrying `H` (and chat). It is then outside the count and never needs
  to vote. Preferred.
- **On any other server**, it is counted, and it applies the neutral rule with
  chalkwalk-ninjam's `Voting.h` -- the arithmetic the jambots use -- not a third
  copy of it.
- **The rule needs the threshold to be exact** (found live, 2026-11-10). From a
  vote line alone the bot sees only how many votes are required, which fits a
  range of thresholds; jambot's rule then takes the largest number the humans
  alone could have needed, so it errs toward not voting. But not voting is not
  neutral when the bot is counted: three humans at 75 % need 2 votes, the bot's
  presence raises that to 3, and with 2 cast the vote fails that would have
  carried without it. So the operator gives the server's percentage
  (`--vote-threshold`), and the bot backs exactly when the humans alone carried
  it; without one it falls back to jambot's cautious rule. `H` avoids all of
  this and stays preferred.

## 5. Moderation

Sending the whole balcony away is any player's (§3). The rest is for the
room's admins:

- **Automatic:** per-listener rate limit (a few lines per interval) and a length
  cap on lines.
- **Admin commands,** honoured only from logged-in users (names without the
  `@ip` that anonymous logins carry), from a configured list:
  `!kick <name>` drops that listener and blocks the name for the session;
  `!quiet` / `!unquiet` pause and resume all web chat. **By private message to
  the bot only** (owner, 2026-11-10): in the room the stock server answers any
  `!` line other than `!vote` and `!topic` with "Unknown !command" and never
  relays it, and the owner chose not to have word commands ("balcony, kick
  ...") in open chat. An admin who tries one there is told privately how to
  send it.
- **Listen-only:** a setting that runs a jam with web chat off from the start;
  listening still works.

## 6. The sound

The bot already decodes every player's Vorbis intervals; it mixes once and
encodes once, so the cost per listener is one stream however many play.

- **Per-channel loudness:** BS.1770 loudness of each channel over a sliding
  window of a minute or two, gated so silence does not count **(my call;** the
  owner proposed an integrated measurement -- one accumulated over the whole
  jam stops responding late in the evening, so the window is the same idea kept
  current).
- **Gain** brings each channel toward a common level, moving slowly and smoothly
  so nobody pumps; a channel that has not yet sounded gets no gain until it
  does, so a quiet player is not lifted into noise.
- **Pan** as each player set it (needs `BotClient` to carry it, §7).
- **Playout** on the bot's own free-running interval grid (jambot's
  `IntervalPump`), as every client does: a channel's interval received during
  interval N is mixed into interval N+1. Interval phase between clients is
  free, so following nobody's grid costs nothing audible.
- **Sum** aimed at about -16 LUFS, a common web listening level, through a
  limiter so it never clips **(my call)**. This is the first chain; the
  default is now the mixed-and-mastered one, §6.1, at about -14 LUFS.
- chalkwalk-dsp's `Loudness.h` (libebur128) is the instrument -- the same one
  the libraries' tests use.

### 6.1 Mixed and mastered: the second chain

The owner's ask (2026-11-10, after listening to the first renders): "something
that feels more like automatic mix and mastering", the chain they use on their
own output. It is built as a second chain, `MixerConfig::mastered`, beside the
first, so the two could be compared blind. **It is the default since
2026-11-10:** the owner chose it in all four blind pairs against the first chain
(`docs/COMPLETED.md`). The first stays for comparison renders
(`balcony-render --plain`).

**Each player's channel:**
- **Rumble filter.** 12 dB/octave at 35 Hz by default **(my call;** the owner
  proposed 6 dB/octave at 100 or 200 Hz). A 6 dB/octave slope at 100 Hz is -7 dB
  at 50 Hz and -11 dB at 30 Hz: it takes most of a synth bass's fundamental with
  the rumble, and at 200 Hz it thins every bass part audibly. A steeper filter
  lower down removes what is below music and leaves the bass. Both are settings
  (`highPassHz`, `highPassOrder`), so the owner's can be heard against it.
- **A rider with two views of one meter.** The last 5 minutes set the level
  (target -23 LUFS, +6/-12 dB, 0.25 dB/s either way). The last 30 seconds may
  only cut: when they read more than 3 LU above the 5 minutes, the gain comes
  down at up to 2 dB/s, and goes back up at the slow rate. Lifting quickly on a
  short view is pumping (*The first real mix*, `docs/COMPLETED.md`); cutting
  quickly protects ears from someone who has just turned up. A player's first
  minute moves at 1 dB/s, so a newcomer arrives at level. Silence is gated out
  of both views, so a player who rests is neither lifted nor cut.
- **A soft limit, then a hard one,** 14 and 18 dB above the channel target: a
  fast peak compressor, then a 2 ms lookahead limiter. They catch one player's
  spike before the sum's limiter has to turn the whole band down for it.
- **Placement.** A small spread, so a room of mono players is not one point in
  the middle: +/-5 % for two players, growing quickly then slowly to +/-21 %
  at fifteen, where they are 3 % apart; beyond fifteen the width stays and they
  close up. Players are placed by order of arrival, dealt from the outside in
  (first far left, second far right, third inside the first...), so a new player
  moves everyone a little and nobody a lot, gliding at 2 % a second. The spread
  is added to the player's own pan, for every player. **Nothing is decided from
  what a player sends** (mono or stereo, how wide, how bassy): a player can
  change any of that mid-jam, and a decision made on it would be stuck wrong. A
  21 % offset on a stereo source is a gentle balance shift, and on a bass part a
  barely noticeable one.
- **Unmasking (experimental, off).** Heard blind against the same chain without
  it, it made no difference the owner could hear (two ties, one marginal each
  way), though its dips were real (mostly 0.5-1.5 dB, at times 2); kept off, as
  not worth its cost or a deeper, colouring dip. Four wide bands (120 Hz, 400 Hz,
  1.5 kHz, 5 kHz). Over about 8 seconds, each band gets an owner: the player
  with the largest share of it (a new owner needs half again the old one's
  share, so it does not flip). Another player with a real share of that band
  dips there, by up to 2 dB at an even split, moving at 0.2 dB per second; a
  player's own home band (where most of their energy is) is never dipped. **What
  keeps it from sounding like sidechain ducking** is the time scale: it follows
  who occupies a band over seconds, never the notes, so nothing moves with the
  rhythm.

**The sum:**
- **The room.** A short (0.5 s), dark (damped above 2.5 kHz, fed only 250 Hz to
  4 kHz) feedback-delay room, mixed in at -16 dB, which over the archived jams
  measures about 22-25 dB under the dry sum: to put players recorded in
  different places into one space, not to be heard as reverb.
- **The master rider,** the same two views, slower: 0.1 dB/s, cutting at most
  1 dB/s, +10/-12 dB, aiming at -13 LUFS before the glue, which takes about
  1 dB more: out near -14 LUFS. (+6 was too little:
  the summed band sits well under the sum of its targets, and at +6 the master
  sat on its cap and the jams came out near -16 LUFS.)
- **A slow tilt.** The sum's balance of energy below and above 700 Hz, over
  about 30 s, against the usual balance of the archived jams through this chain
  (§9.4); half the difference, at most +/-1.5 dB, moving at most 0.02 dB/s. It
  corrects an evening that is all low end or all fizz, slowly enough not to be
  heard moving.
- **Glue:** 2:1 above -18 dBFS RMS, 6 dB knee, 30 ms attack, 300 ms release
  (faster once below the knee), the bass kept out of its detector (80 Hz
  sidechain high-pass) so the bass line does not pump the band.
- **A soft limit** (8:1 on peaks above -4 dBFS, 1 ms attack) and **the brick
  wall** (5 ms lookahead, -1.5 dBFS sample peak, leaving room for the encoder's
  overshoot).

**Cost:** measured, not estimated; §8 and `docs/COMPLETED.md`.

**The compressor and the tilt** are chalkwalk-dsp's (`Compressor.h`,
`TiltEq.h`), written again from the owner's seq_play (lockstep) effects rather
than moved: those are JUCE effects, and the review for the move found the bus
compressor detected on the left side only and its knee boosted just below the
threshold. The owner holds that code's copyright, so moving it was open; a
rewrite was smaller than the port.

**Delivery:** Opus over a WebSocket, decoded and played with Web Audio
(WebCodecs `AudioDecoder` where present; a small wasm Opus decoder otherwise).
Under two seconds of extra delay (`PRINCIPLES §4`), and the meter frames ride the same socket. The
original sketch's lean towards a plain `<audio>` element is withdrawn: it costs
seconds of delay and loses the meters' timing.

## 7. Shape and where it runs

- **This repository**, a peer of the Ninjam client and chalkwalk-jambot, not a
  library (named by the owner: the `chalkwalk-` prefix is for libraries).
  C++17 **(my call:** on chalkwalk-ninjam for the protocol, Vorbis and
  `Voting.h`; chalkwalk-dsp for loudness; libopus (vendored); a small WebSocket server).
  The page is plain HTML and JavaScript, no framework.
- **The spine is chalkwalk-ninjam** (owner, 2026-11-09). It builds and parses
  messages and decodes Vorbis, and is deliberately not a client: no socket, no
  thread. `ChannelMix.h` is the mix's starting point.
- **chalkwalk-jambot is the framework** for a bot that lives in a room. Its
  `BotClient.h` is the room as a bot sees it -- connect, chat, members and
  their channels, `setRecv`, decoded intervals delivered whole
  (`onIntervalReceived`), and timers on the client's one callback thread -- and
  the balcony is a `BotClient::Listener` like any of its bots. Its
  `IntervalPump.h` is the free-running interval grid the mix plays out on
  (§6). Its rules for how a bot behaves in a room (`JAMBOT §8`: an ordinary
  client, as easy to get rid of as any player) are the balcony's too.
- **Shared code** (owner, 2026-11-09): our libraries are C++17 and MIT. A piece
  the balcony needs that jambot should also have is built **in jambot**, with
  clean edges, and the balcony takes jambot as a submodule. If the balcony ends
  up wanting only those pieces and not the band, they move to a base repository
  both submodule.
- **The first shared piece is the client.** `chalkwalk-ninjam` is the protocol
  but deliberately no socket; jambot has the interface but, in its own words,
  "no client yet. A JUCE-free socket client is what stands between this library
  and `jambot --connect host:port`." The only implementation of `BotClient` is
  inside the GPLv3 plugin, on JUCE. So a JUCE-free, headless
  `BotClient::Client` over a socket -- login, keepalive, interval assembly and
  Vorbis decode, chat -- is built in jambot, and both the balcony and a
  command-line band use it.
- **What `BotClient` lacks for the balcony:** each channel's volume and pan as
  its player set them (`chalkwalk-ninjam` already parses both from
  `USERINFO_CHANGE_NOTIFY`; `BotClient::Channel` does not carry them). Added to
  the interface in jambot, not worked around here.
- **On the improv VM** (Oracle A1.Flex, 2 cores, 12 GB, San Jose), beside
  `ninjamsrv`, connecting to it on loopback.
- **Caddy**, always on, serves the static page over HTTPS with automatic
  certificates and, while the room is open, proxies the WebSocket and status to
  the bot. Port 443 (and 80 for the certificate challenge) open in both the
  Oracle security list and the VM's iptables.
- **`ninjam-room open` / `close`** start and stop the bot with the server; the
  bot runs as its own systemd unit, after `ninjam.service`.

### 7.1 Up and down with the server

The URL is fixed and always answers; the bot exists only while the room is
open. So the page and its status never depend on the bot running:

- **Always on (Caddy):** the static page, and the status endpoint's answer when
  the bot is not there. Caddy proxies status to the bot and, when the bot does
  not answer, returns a static "closed" status itself **(my call)**. The page
  computes the next jam's date on its own (`DESIGN §2`), so a closed room needs
  nothing from the VM but the page.
- **Bring-up:** `ninjam-room open` starts the server, waits until it accepts
  connections, then starts the bot. The bot reports "open" only once it is in
  the room and receiving **(my call)**. Waiting pages switch over on their next
  poll.
- **No reconnecting.** `BotClient::Client::disconnect` is terminal and there is
  no retry, by jambot's rule: a bot that reconnects is a bot nobody can get rid
  of. If the bot is kicked, or its connection drops, it tells its listeners and
  exits; only `ninjam-room open` (or a person restarting the unit) brings it
  back. The risk is low (owner, 2026-11-09): the bot and the server
  share a machine and talk over loopback, so a network drop between them does
  not happen; what ends the connection is the server stopping or the room
  sending the bot away, and in both cases it should stay gone.
- **Tear-down:** `ninjam-room close` stops the bot first, so it can tell its
  listeners the jam has ended and close their sockets cleanly, then the server
  **(my call)**. If the server goes first (a crash, or closed by hand), the bot
  says the same, reports "closed", and exits; systemd does not restart it into
  an empty room.
- **A restart mid-jam** (the bot crashes, or is redeployed) costs listeners a
  reconnect: the page retries on its own, and the room sees the bot leave and
  rejoin once.

## 8. Will it fit the machine

Estimates to be measured in the build, not promises (`PRINCIPLES §5`):

- **CPU:** Vorbis decode is of the order of 1% of a core per channel; a full room
  (16 players, 2 channels each) is roughly a third of one core. Loudness and
  the mix are less. One Opus encode for everyone is a few percent. `ninjamsrv`
  relays without decoding. The VM has two cores.
- **Memory:** tens of megabytes against 12 GB.
- **Network:** listeners at about 96-128 kbit/s each -- 50 listeners is about
  6 Mbit/s. The players' own traffic through `ninjamsrv` is tens of Mbit/s at
  worst. The VM has 2 Gbit/s, and a monthly two-hour jam is a few GB of the
  10 TB a month the free tier allows.

**Measured on the dev machine, 2026-11-10** (Ryzen 9 5900HX, load 0.8; not the VM):

- **Offline, a real archive** (2025-04-02, four players, 88.2 kHz clips):
  decode plus resample 3.6-4.6 % of a core, the mix 0.6-0.7 % (`docs/COMPLETED.md`).
- **Live, the whole bot** against a loopback `ninjamsrv`: four players sending
  48 kHz tones, one web listener, a minute: **2.0 % of one core, 28 MB
  resident, 12.5 kB/s (100 kbit/s) to the listener.** With 44.1 or 88.2 kHz
  players, add the resampling above. An A1 core is slower than this one; the
  real jam's numbers replace these.

## 9. Build decisions

Settled 2026-11-10, in the overnight period, as starting values; the numbers
are tuned against archived jams (§9.4) and changed here when they are.
**(my calls throughout, listed for the owner in the period's decisions.)**

### 9.1 Where each piece lives

| Piece | Home | Why |
|---|---|---|
| Socket client (`BotClient::Client` over TCP) | chalkwalk-jambot | Its README's missing piece; the jambots need it to run without a plugin |
| Volume and pan on `BotClient::Channel` | chalkwalk-jambot | The interface carries what a bot decides with |
| Sliding gated loudness (BS.1770 over a moving window) | chalkwalk-dsp | A meter, beside `Loudness.h`; nothing balcony-specific in it |
| Lookahead peak limiter | chalkwalk-dsp | Same |
| Archive reader (`clipsort.log` + clips) | chalkwalk-ninjam | The server's archive format is a Ninjam fact; anything that renders stems needs it |
| Gain riding, the mix, Opus, WebSocket server, page, chat relay | here | What the balcony is |

Library work happens on a branch in a worktree of that library (never in a
tree someone else has open), committed locally; the balcony builds against
it with the `CHALKWALK_<LIB>_DIR` override until the branch is merged and the
submodule bumped.

### 9.2 Libraries

- **Opus:** libopus (BSD), vendored as a submodule at `modules/opus`, pinned
  to a release tag (v1.6.1) and linked statically, so the build needs nothing
  installed (owner, 2026-11-10; it was the system package). 48 kHz stereo, 20 ms frames, 96 kbit/s VBR,
  application `AUDIO`.
- **WebSocket and HTTP:** first-party (owner: "first party unless there is a
  strong reason"). One thread, `poll()` over non-blocking sockets, on loopback
  only: Caddy terminates TLS and HTTP/2 in front. The bot serves exactly two
  things: `GET /status` (JSON) and the WebSocket upgrade at `/ws`. RFC 6455
  server side: handshake (SHA-1 from chalkwalk-ninjam, base64 here), unmasking,
  text and binary frames, ping/pong, close; no extensions (no
  permessage-deflate: audio does not compress).
- **Page:** WebCodecs `AudioDecoder` (`codec: "opus"`), feature-detected with
  `isConfigSupported`. Where it is missing (Firefox for Android, Safari before
  26), the page says so plainly for now; a wasm Opus decoder is a later roadmap
  item. Playback through an `AudioWorklet` reading a jitter buffer.

### 9.3 The wire between bot and page

One WebSocket per listener. All integers little-endian; `id`s are the bot's.
A refused `hello` leaves the socket open, so the page can offer another name. **Text frames are JSON** for everything said;
**binary frames are audio and meters**, so the hot path never parses JSON.

Page to bot (text): `{"t":"hello","name":"Alice"}` once; `{"t":"say","text":"..."}`;
nothing else is accepted.

Bot to page (text):
- `{"t":"welcome","you":"Alice","bpm":100,"bpi":16,"sampleRate":48000}` or
  `{"t":"refused","why":"name-taken"|"name-invalid"|"full"|"blocked"}`
- `{"t":"room","players":[{"name":"jgorbe","channels":[{"id":3,"name":"default channel","inStream":true}]}],"listeners":["Alice","Bob"]}`
  -- the whole picture, sent on welcome and whenever it changes. A channel's
  `id` is the bot's, stable while the channel exists; meters refer to it.
- `{"t":"chat","from":"jgorbe","text":"...","kind":"player"|"listener"|"room"|"bot","at":1731234567}`
- `{"t":"history","lines":[<chat>, ...]}` once, right after `welcome`.
- `{"t":"notice","text":"slow down: ..."}` to one listener only (a refused line).
- `{"t":"config","bpm":110,"bpi":16}` when the room changes tempo.
- `{"t":"closing","why":"sent-away"|"server-closed"|"kicked"}` before the bot
  closes the socket.

Bot to page (binary), little-endian, one message per 60 ms (three Opus frames):

```
u8   kind = 1
u8   frames (n)
u32  sample position of the first frame (48 kHz, since the bot started)
n x { u16 length, length bytes of Opus packet }
u8   meters (m)
m x { u16 channel id, u8 peak, u8 level }   -- 0..240 = -60..0 dBFS in
                                               0.25 dB steps, for the 60 ms;
                                               level is the block's rms
```

Meters ride with the audio they describe, so the page shows each set when the
worklet plays that sample position (`PRINCIPLES §4`).

### 9.4 The sound's starting values

*(The first chain's values, kept for `balcony-render --plain`; the default chain's are
in §6.1 and at the end of this list.)*

- Window: 120 s of 400 ms blocks every 100 ms, gated as BS.1770 (absolute
  -70 LUFS, relative -10 LU) -- the integrated measurement, over a moving window.
- A channel is not ridden until it has 10 s of ungated blocks in the window;
  until then its gain is 0 dB.
- Target per channel: -23 LUFS. Cut at most 12 dB, boost at most 9 dB, and no
  boost at all when the window reads below -50 LUFS (more likely noise or bleed
  than playing). Slewed at most 0.5 dB per second, ramped per sample so a step
  never clicks.
- *(Tuned 2026-11-10 against a real 113-minute, four-player jam: the first
  values, a 60 s window at 1 dB/s with +/-12 dB, swung a channel 12 dB in
  12 s and lifted near-silent channels the full 12 dB. Both renders are kept
  for listening; `docs/COMPLETED.md`, *The first real mix*.)*
- Master: the sum's own sliding loudness rides it toward -16 LUFS by the same
  rules, then a lookahead peak limiter (5 ms lookahead, 50 ms release, ceiling
  -1 dBFS sample peak).
- Per-interval silence (a player who sent nothing) is silence, not a held
  level.
- The mastered chain's values are in §6.1. Its tilt aims at a low/high balance
  (energy below and above 700 Hz, one-pole split) of **5.2 dB**: the median of
  the 12 archived jams (2024-07 to 2025-08) through the chain with the tilt off,
  which ranged from 2.9 to 9.0 dB over a whole jam and from -2.6 to 9.8 dB over
  their last 30 seconds.

### 9.5 Chat and moderation values

- Rate limit per listener: 3 lines per 10 s, burst 3; over it, the line is
  refused with a note to that listener only. Line cap 200 characters.
- History on arrival: the last 5 minutes, at most 100 lines, held in memory.
- Names: 1-24 characters of letters, digits, `_`, `-`, `.` and single spaces;
  unique among listeners, and not the name of a player in the room (compared
  without the `@ip` part, case-insensitively).
- Status polling: once a minute while closed, and the page also retries the
  WebSocket every 30 s while it shows "connecting".

### 9.6 What the bot says in the room

- On joining: `balcony here: people are listening to this room on the web at
  <url>. Say "balcony, leave me out" to be left out of the stream, or "balcony,
  leave" to send the balcony away.`
- **To each player who arrives later, the same line privately** (my call,
  2026-11-10): the bot usually joins an empty room as it opens, so without it
  nobody who came afterwards would be told (A4).
- Batched arrivals: `Alice and Bob joined the balcony, Carol left (7
  listening)`.
- Leaving: `balcony leaving: the stream has ended.`

### 9.7 Testing without a room: replay

The bot has a second source besides the room: **replay**, which reads a
session archive and delivers its intervals on the bot's own grid as if they
had arrived from the server, with the archive's players and channels as the
room. Everything from the mix outwards -- loudness, Opus, the WebSocket, the
page -- is tested end to end with it, and the same source makes a fixture for
the tests. Replay never sends anything anywhere but its listeners.

## 10. Prior art

Searched 2026-11-09 (`docs/COMPLETED.md`, *Prior art*). Nothing open does what
`GOALS.md` asks, so there is nothing to contribute to instead:

- **ninjamcast**, in the reference Ninjam source (`ninjam/ninjamcast`): a bot
  that joins a room and feeds an MP3 mix to a SHOUTcast server. The ancestor of
  the "public streams" some rooms ran. Listen-only, seconds of delay, no chat,
  no meters, no loudness matching, and built on `NJClient` and WDL (GPLv2): the
  dependency pile a small, clean `chalkwalk-ninjam` exists to avoid. It is
  read for the size and shape of the job (how little a listening bot needs,
  what it reconnects and when) and **nothing is taken from it**: no code, no
  structure copied line for line, as with every reference Ninjam source
  (`chalkwalk-ninjam` README, *Provenance*).
- **NinjamZap** (an iOS client with a hosted service) advertises live web streams
  and web chat that "reaches the room". Its open core (GPLv2) is the client;
  how the web side works, and whether it serves rooms outside its own hosting,
  is not published. Not self-hostable as far as can be seen.
- **ninjam-js** and **webjam** are clients, not listeners: the first needs
  Electron or a Chrome App for raw TCP; the second (2013, six commits) is a
  native client with a browser front end.


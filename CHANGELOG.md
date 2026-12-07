# Changelog

## 2.4.5 — 2026-12-07 · Signing in works again

- **2.4.4 could not reach the service.** That build was made without the service's address, so the
  island showed "could not connect to the server" and nobody could sign in. This one talks to the
  service again; if you were signed in before 2.4.4, you are signed in again without typing anything.
- **A test build no longer signs you out.** A build made for a developer's own service keeps its
  own sign-in, apart from yours.
- **The site keeps you signed in.** "Keep me signed in" is on from the start, and opening your
  account from the island stays signed in too. Before, a sign-in lasted only as long as one tab.

## 2.4.4 — 2026-12-07 · A steadier Bridge

- **Connects at home, whatever the relay does.** With "from far away" on, the island's code now
  also carries this PC's address on your Wi-Fi. On the same Wi-Fi the phone app goes straight to
  the PC (Chrome on Android asks once to find devices on your network); the relay is only for when
  you are away.
- **No more long "connecting…".** The phone asks the Wi-Fi and the relay at once and takes the
  first that answers. When the PC cannot be reached, the app says so in a few seconds instead of
  waiting most of a minute, and it connects by itself as soon as the PC is back.
- **The PC returns to its relay faster.** After its VPN or internet drops, the PC notices within
  25 seconds (it took up to 70) and tries again every 15 seconds at most (it was a minute).
- **The relay answers for an absent PC.** A phone that asks while the PC is out of its room is
  told at once. Your Cloudflare relay updates itself the first time this version starts.

## 2.4.3 — 2026-12-02 · Claude's own controls, on the phone

- **Model, effort and mode, in plain sight.** Every Claude Code chat on the phone now shows three
  clear controls at the top: the model, how hard it works, and its mode. They fit any screen, from
  a small phone to a wide one.
- **Ultracode.** Effort now shows the level really in use, and offers Ultracode after the usual
  levels where Claude has it.
- **All of Claude's modes.** Auto, Manual, Accept edits, Plan and Bypass permissions, named and
  explained as in Claude's own menu.
- **Easier to read.** Text in the Bridge is now the app's normal text colour; lilac is kept for
  what is chosen or pressed.
- **Support chat.** The message box sits at the foot of the screen, with the conversation above
  it, and a chat opens at its newest message.
- **Scanning the code.** Fixed a case where a fresh code was refused as "already used".

## 2.4.2 — 2026-12-02 · One app on the phone

- **The Bridge is the phone app.** With "from far away" on, the island's code now opens the Arizo
  phone app itself. The old separate panel no longer comes up: remote, messenger, notifications,
  voice, files and clipboard are screens of the app, under its own island and over its own bar.
- **Remote from the app's bar.** After one scan, the Remote button and every tile on the home
  screen open the right part of the Bridge, and keep working when you open the app again.
- **A steadier link.** Leaving the Bridge and coming back no longer makes the link drop and
  return.
- **A lighter app.** The app stops redrawing the screen while nothing is moving, so it scrolls
  smoothly on a phone.
- **The site moves with you.** The phone-app part of the site now plays as you scroll.

## 2.4.1 — 2026-12-02 · The Bridge, inside the phone app

- **The Bridge lives in the phone app.** Scan the island's code in the app and the whole Bridge
  opens right there: remote, messenger, notifications, voice, files and clipboard. No other
  address opens, on home Wi-Fi or from far away.
- **Home Wi-Fi from the app.** Your PC now answers the installed app directly on your home
  network. Chrome on Android asks once to let the app reach devices on your network; on an iPhone
  the app connects from far away instead.
- **A scanner that reads the island.** The app's camera fills the screen with a frame to aim at,
  and reads the island's code on phones whose browser has no reader of its own.
- **A smoother app.** The app no longer redraws every pane when the phone moves.

## 2.4.0 — 2026-12-02 · Your PC in your pocket

- **Touch remote.** The phone page's Remote tab is your PC's touchpad and keyboard: one finger
  moves the pointer, a tap clicks, two fingers scroll, and what you type lands on the PC, Persian
  too. A switch in the island's Bridge turns it off.
- **Talk to Ari.** Say what you want on the phone and Ari does it on the PC.
- **PC notifications on the phone.** Turn on "Show notifications on the phone" and your Windows
  notifications show on the phone; dismiss or open them from there.
- **Messenger on the phone.** Your island's chats on the phone page: read and answer from
  anywhere. The keys stay on your PC.
- **Arizo for your phone.** A new app to install from the site: your account, your computers,
  support, and one touch to each of the above.
- **A new VPN pane.** One card says whether the VPN is connected, with the apps found on your PC
  under it.
- **Connect another computer.** Scan a second computer's code with the phone and it pairs by itself.

## 2.3.0 — 2026-11-21 · Messenger

- **Messenger.** Pick an `@id` on the site, find friends by it and chat with them live inside the
  island. Someone becomes a contact only after they accept your request. Messages, photos and
  files (up to 100 MB, kept for 30 days) are end-to-end encrypted: the service never sees them.
- **Reactions and emoji.** Six quick reactions on every message (double click for a heart) and a
  full emoji panel with search and your recent ones.
- **Notices for messages.** A new message shows on the folded island; a click opens the chat.
- **Notices while playing.** Settings → Game Mode can let notices show on the folded island
  during a game.
- **Profile picture.** On the site, use your Gravatar, your Google picture, one of your own, or none.

## 2.2.2 — 2026-11-20 · Real numbers

- **FPS works.** Game Mode's frame counter read 0 in every game. It now reads the game's real
  frame rate, the same as Windows records it.
- **Numbers you can trust.** CPU load is Task Manager's own; on NVIDIA cards the GPU load comes
  from the driver; the first number after a long break is no longer an average of the break.

## 2.2.1 — 2026-11-19 · A calmer entrance

- **A new Game Mode entrance.** A point of light wakes on a black stage, Ari rises out of it and
  opens his eyes, glides aside, and the game's name comes in letter by letter with your PC's
  numbers. It has its own soundtrack, scored to every beat.
- **Numbers your way.** Settings → Game Mode sets the size and colour (white, neon or by how each
  is doing) of the numbers beside Ari.
- **Bright numbers.** The numbers beside Ari no longer show dim while a game is up.

## 2.2.0 — 2026-11-19 · Game Mode

- **Game Mode.** When a game fills the screen, the island turns into Game Mode by itself: Ari
  powers up alone in the middle of a black stage, glides to his side, and the game's name and
  your PC's numbers come in beside him. Folded, he keeps four numbers of your choice beside his
  face, two each side (FPS, CPU, GPU, temperature, RAM, ping, VRAM or play time), large enough
  to read mid-game.
- **The overlay.** A hotkey opens Game Mode's tools over the game: music, the numbers, a
  crosshair and more, on cards you arrange by dragging. A small readout can sit in a corner.
- **Real FPS.** With one permission from Windows, the island reads each game's frames.
- **Quiet while playing.** No toasts or peek cards over the game; apps you choose are left alone.

## 2.1.1 — 2026-11-18 · Always on top

- **The island stays on top.** After the PC started with Windows, the island stayed under every
  app opened after it. Windows 11 drops always-on-top windows under the next window brought
  forward whenever certain apps open or close (Photos, Paint, Proton VPN, parts of Explorer), and
  at start-up several of them come up at once. The island now goes back on top each time another
  app comes to the front, and so do the translate bubble and the edge light, without ever taking
  the focus.
- **Only the newest installer.** The GitHub releases page keeps the installer of the newest
  version only.

## 2.1.0 — 2026-11-17 · Ari is the island

- **Ari is the folded island.** Folded, the island is Ari's own face: his visor in the middle with
  his eyes on it, nothing else. They blink, look where the pointer is (up and down too), smile when
  a job is done and turn violet while he thinks. Dark theme: a black island, a white visor, black
  eyes; light theme: a white island, a black visor, blue eyes. He shrinks into the island as it
  folds and comes back out as it opens, in step with it.
- **One colour, open or folded.** In the light theme the open island is white too, its cards a
  soft grey on it.
- **Shorter names in Settings.** Thirteen rows that read like descriptions have short names now;
  what each one does stays under it.
- **Safer phone link.** Another computer is linked only after the phone asks, and a computer that
  joins takes only the relay of the PC that invited it. An AI agent's request to run something
  shows the whole command on the phone, every line. Agents a phone started stop when it is
  disconnected, and no more than four run at once.
- **Safer accounts.** Someone who signed up with your address before you can no longer keep a way
  back in once you take it back, and codes can no longer be guessed in bulk.
- **Your settings survive a power cut.** Settings and history are written to the disk whole before
  they replace the old ones.
- **Fixes.** What you copy right after a translation stays on the clipboard; the island no longer
  takes the keyboard while folded; changing the AI address forgets the old key; links only ever
  open in the browser; a silent AI server no longer holds a translation for good; an IP-locked
  Binance key is kept when the VPN moves; Persian numbers in every sentence; a playing video stops
  when the island folds.

## 2.0.5 — 2026-11-15 · Only VPNs you have used

- **Only the VPNs you use.** Bridge → VPN lists a VPN app only once it has connected on this PC at
  least once, read from Windows' own record of the networks the PC joined. One that is installed
  but never connected is not shown, and a PC with no VPN shows none.

## 2.0.4 — 2026-11-15 · Every VPN on your PC

- **Your VPN, found by itself.** Bridge → VPN lists Proton VPN too. Any other VPN app is learnt the
  first time it connects while the island runs, and listed from then on; one removed from the PC
  leaves the list. Only apps that are on this PC are ever shown.

## 2.0.3 — 2026-11-14 · Updates you choose

- **Check, then update.** "Check for updates" in Settings only looks. When a new version is out,
  an Update button appears, and the download and install start when you press it.
- **Required updates come first.** When a release is marked required, an island on an older
  version shows "An update is needed" and opens again once it is installed.
- **Nothing left behind.** After an update the installer it came from is deleted, and removing the
  app removes the downloaded installers too.

## 2.0.2 — 2026-11-14 · Confirm your e-mail

- **Confirm your e-mail.** A new account made with an e-mail and a password gets a 6-digit code by
  e-mail. The island stays locked on a "Confirm your e-mail" card until the code is entered, there
  or on the account page of the site; a new code is one click away. Google accounts need no code,
  and accounts made before this version are not asked.
- **E-mails go out.** Codes, support answers and reminders reach their inbox again.

## 2.0.1 — 2026-11-14 · Free or VIP

- **Free or VIP.** Every account is one or the other, and Settings → Account says which: Free
  with its days left, or VIP in gold. A VIP account has no end date, and no reminder that it is
  ending.
- **The free days the service gives.** The sign-in and sign-up cards show the number of free days
  the service gives now, not a number built into the app, so a change reaches every island.
- **Plans open soon.** While plans are not on sale yet, Settings → Account says so instead of
  offering to buy one.
- **Steadier.** Signing out asks the service for its numbers again, so the card never shows old
  ones.

## 2.0.0 — 2026-11-13 · Your account, everywhere

### An account for the island

- **Sign up in the island or on the site.** Right after installing, the island asks you to make an
  account or sign in: with an e-mail and a password, or with Google. The same account works on
  every PC, and the island shows your plan, your PCs and a way to the site.
- **Free days, then a plan.** Every new account starts with free days. Plans of 1, 3, 6 and 12
  months follow, the longer ones cheaper per month, paid in TON from any wallet (Telegram's
  Wallet too) and confirmed by themselves on the blockchain.
- **Your account on the site.** arizoagent.arizoteam.ir has a full account page: the plan and its
  payments with receipts, the PCs signed in (sign one out from afar), the profile and picture,
  the password, Google, two-step sign-in, and e-mail reminders.
- **Forgot your password?** A code comes by e-mail, from Arizo's own address, and fills in by
  itself in Gmail.

### Support

- **Talk to us.** The account page has a Support section: open Telegram straight to our account,
  or write a ticket on the site. The answer shows up there, live, and comes by e-mail too.

### Updates by themselves

- **Check for updates in Settings.** The island looks for a new version on its own, downloads it
  in the background, checks its signature and installs it when the PC is idle. Or press
  "Check now".

### Settings, redone

- **Easy to find.** Settings has a side rail of groups and a search on top, with tidy cards of
  options beside it, so nothing gets lost.

### Safer

- Sign-in limits that a stranger cannot use to lock you out, no hint about which e-mails have an
  account, an admin role only for a proven address, and the site cannot be framed by another
  page.

## 1.4.0 — 2026-11-12 · The island, one piece

### The island

- **One piece with the screen.** Touching the top edge, the island's black runs out along the
  top on both sides and bends down into it, like a notch, folded or open, sized to the island.
  The neon ring follows the bends up to the edge, even and unbroken.
- **The light goes round the screen.** Under Neon ring, "Round the screen" sends the ring's light
  out of the island along the top edge, or round the whole screen, and back in. It is one light
  with the island's: the same colour, the same streak, smooth at full frame rate. Off while the
  island floats.
- **Dancing, only the line.** Chase and comet draw the moving light alone, with no glow behind
  the island.

### Under the pointer

- **Peek on hover.** Rest the pointer on the folded island and it grows a little into a card of
  what is going on, without opening: the song playing (cover, progress, previous, play/pause,
  next), your team's live game, the coin's price with its own logo, and the time with the day in
  the Solar Hijri and Gregorian calendars. Several cards take turns; the pill under each fills
  up before the next one comes. The wheel turns them by hand, holding the left button keeps one,
  a click opens the island. Under Sound and time.
- **Open on hover.** Or have the folded island open as soon as the pointer is on it. One of the
  two at a time.

## 1.3.0 — 2026-11-09 · Your PC's AI, on your phone

### Your PC's AI, from your phone

- **Chat with Claude Code and Antigravity from the phone.** The Control tab lists the AI apps on
  the PC and the chats each one holds. A chat reads like a messenger: answers stream in, every
  tool it runs shows as it goes, and each step that needs your yes comes as a card to allow or
  deny. Change the model, the effort or the mode right in the chat.
- **Bypass permissions.** A new mode, in red so it is never picked by mistake: the agent runs
  every tool, command and edit without asking. Claude Code switches to it at once; an Antigravity
  chat starts again in it, right where it left off.
- **On the computer.** A new chat no longer needs a project: "On the computer" starts it in your
  user folder on the PC.
- **The list is always current.** A chat started from the phone is there as soon as you go back,
  and opens again while it runs; a chat deleted in Antigravity leaves the list too.

### The Bridge

- **The second PC sets itself up.** When you link another computer with your phone, it takes this
  PC's relay by itself: nothing to set up there by hand, and it never overwrites this PC's own.
- **Ended means ended.** A computer whose session was ended leaves "Linked computers",
  Disconnect reaches the other PC even when its window was closed, and "Ended lately" has a
  Clear button.
- **Steadier from afar.** A connection that dies without a word (the VPN switched, the Wi-Fi
  dropped) is noticed within a minute and made again. The phone no longer hangs on
  "connecting…" when the relay or the PC's Wi-Fi does not answer: it tries the other way.

## 1.2.1 — 2026-11-09 · The relay keeps every PC in

### Fixes

- **The phone could not reach this PC from afar.** When another PC on the same Cloudflare
  account put the relay up again, it replaced this PC's secret on the Worker, and the relay shut
  this PC out ("connecting…", then "the computer is not reachable"). Each PC now keeps its own
  secret on the Worker, and an upload by one leaves the others in place. Starting this version once
  on the PC fixes it by itself.

## 1.2.0 — 2026-11-09 · The Bridge, from anywhere

### The Bridge

- **From afar.** Put a relay on your own free Cloudflare account, or on your own Linux server,
  from the island's set-up wizard. The phone then reaches this PC from anywhere, on mobile data
  too; the relay only ever sees sealed bytes. A "Use the relay" switch turns it off for Wi-Fi only.
- **Your phone stays paired.** The key is kept in the Windows Credential Manager: turning the
  link off and on, a restart or an update no longer undo the pairing. "Forget phones" ends it.
- **Another computer.** Link a second PC to this one through your phone: the second PC shows a
  QR code, the phone reads it, and the second PC opens this one's page in a window of its own.
  It goes through the relay when one is on, over the Wi-Fi when not.
- **VPN.** Arizo finds Windscribe, Surfshark, Happ, v2rayN, Hiddify, NekoBox, Clash Verge,
  Psiphon and Oblivion, starts the one you pick with the island and keeps it running.
- **Your AI apps.** The phone lists the AI apps and IDEs on the PC and the chats they hold.

### Fixes

- Opening a linked computer again from Sessions, after its window was closed, no longer leaves
  a white window that does not answer.

## 1.1.0 — 2026-11-05 · Arizo on your phone

### Your phone

- **The Arizo app for Android.** Scan the island's QR once and the phone stays paired: share
  photos, files and text to the PC from any app, and see what the PC sends back. It is in the
  release as `ArizoPhone.apk`.
- **Browser or app, your choice.** The Phone tab on the island now asks how the phone should
  open Arizo: in the browser, as before, or in the Arizo app. With "app", the phone page offers
  to install it on Android.

### The island

- **A neon ring.** A fine glowing line runs around the island, still or with its light running
  round it. Pick its colour, speed and brightness under Appearance.
- **Smoother folding.** The island opens and folds with a new motion, and the small capsules
  beside it read better.
- **Halloween only in October.** The Halloween theme turns itself on in October and off after.
- Settings no longer flicker while you change them.

### The installer

- **A new intro.** Light streaks in from the edges, a swarm of sparks builds Ari, his eyes
  ignite in a flash with shock waves, beams and a grid floor, ARIZO glitches in under him and a
  circle of light opens onto the setup screen. It has its own action score on the same beats.
  A click or any key skips it; with reduced motion it does not play.
- A glowing ring now runs around the setup panel.

## 1.0.0 — 2026-11-01 · The first release

Arizo-Agent starts its own version line here. Everything it does — the island, translation in
place, Spotify, live football and crypto, Muse, your phone and Ari — ships together as 1.0.0.
Proprietary software by ArizoTeam; downloads at https://arizoteam.ir.

### Ari, all new

- **A new Ari.** A soft white shell with a wide visor of dark glass across it and two tall eyes
  that glow sky blue on the glass, and take the colour of what he is doing when he is busy. The
  app icon, the tray icon, the installer and the art of this page show him the same way.
- **Every move redesigned.** He hops and turns a full pirouette when a task is done, glitches
  with crossed-out eyes on an error, sweeps a radar line across his visor while he searches,
  double-hops with pulsing amber eyes when he needs your approval, droops and dims when a limit
  is hit, and breathes with dim eyes while asleep. Love, pride, surprise, a wink, a "no" shake,
  the hello wave and three-slaps dizziness are all new too, and he dances to music with his own
  118 BPM step, swinging his hands.
- **A new launch greeting.** Ari boots up: a line of light traces his outline, his shell fills
  in, his visor darkens and a scan crosses it, his eyes flicker on and his hands pop out to
  wave while "Hello" decodes beside him in one language after another. He hops, then cheers
  with both hands up while the word glows. The very first greeting says "Hello" in English,
  then it follows the island's language. It has its own music: a build, a drop as his eyes
  light, a beat under the words and a bright last chord.
- **Lighter.** Ari no longer uses timers: everything he does runs from the frame loop, so the
  island stops drawing the moment he is still.
- **Settings.** The Halloween theme is now under Appearance.
- The two glasses outfits are gone.

# Changelog

All notable changes to Ballroom are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The version in `manifest.json` is the single source of truth. The `VERSION` constant in the `ballroom` command,
which `ballroom --version` prints, is kept equal to it. Every release is one commit on `main`, tagged `vX.Y.Z`.
Between releases `main` stands still, because the Omarchy marketplace pins a listing to an exact commit.

## [0.3.1] 2026-12-07

### Fixed

- Radio and DI.FM streams reconnect again after a dropped connection with `mpv` 0.42, which opens http through
  libcurl by default and so ignored the reconnect settings. The stage now uses ffmpeg's network layer as before.
  A listen key that is no longer valid now ends the stream after a few attempts, within about a minute.
- A DI.FM stream address is accepted only on the network's own domain. A playlist that names another host, a
  sister network's included, is refused, and the listen key in it is not sent there. DI.FM offers its premium streams to external
  players over plain http only; the README says so.
- The stage tells `mpv` to check the certificate of every https address, for the player as a whole and for each
  stream, so it no longer depends on the default of the installed `mpv`; if `mpv` does not take it, nothing is
  loaded. An https station whose certificate is not valid no longer plays, and the message says it may be the
  certificate.
- A settings file that cannot be read is moved aside only by a command that holds the settings lock, and only if
  it is still the file that was read; if it was replaced meanwhile, the command reads it again, and if it keeps
  changing, the command stops without writing. One that cannot be opened at all, or a link that leads nowhere, is
  moved aside as it is, never overwritten. A reading command leaves it in place and uses the defaults for that
  run, so it can no longer move away a file that another command has just put right. Setting or removing the
  DI.FM key moves an unreadable key file aside first. In the terminal, such warnings now show on stderr.
- `ballroom eq import` reads only a regular file of at most 64 KiB. A pipe or a device is refused before it is
  read; before, `eq import /dev/stdin` and a process substitution were read.

## [0.3.0] 2026-12-04

### Added

- **Lead for live streams**, a new setting. With a lead of about 12 seconds, radio and DI.FM keep playing when the
  connection drops for a moment, for example when a VPN switches servers. Off by default.

### Fixed

- A radio or DI.FM stream no longer stops when the connection drops. It reconnects by itself.
- Changing the DI.FM listen key stops a stream that still plays with the old one.
- Pasting into a field of the panel, with the keys or the middle button, no longer reads the clipboard inside the
  shell. It goes through `wl-paste` with a two second deadline and a size limit, so a clipboard that answers slowly
  or never stops cannot stall the bar. A paste becomes one line, with line breaks as spaces; one of more than 4096
  bytes is left out. The right-click menu on the fields is gone, and the number fields of the settings page
  step with the arrows and are no longer typed into.

## [0.2.0] 2026-11-20

### Changed

- The `ballroom` command is written in Python and runs on the `/usr/bin/python3` that Omarchy brings along. `bun`
  is no longer needed.
- `omarchy plugin add` alone gives a working plugin. The widget runs the command from the plugin folder, and the
  command writes its two user units itself before it starts one. It never replaces a unit that is not its own, a
  link or a masked unit.
- `install.sh` is optional: it copies a checkout into the plugin folder, links `~/.local/bin/ballroom` to the
  command there for the terminal, and only adds the link when the plugin folder is a checkout from the store.
- The command keeps its compiled code in `~/.cache/ballroom/pyc`, so a call starts about as fast as before.

### Fixed

- The uninstaller no longer stops the equalizer when switching it off failed, which could leave the sound
  louder. It stops, enables Ballroom again and says what to do.
- A SoundCloud address gets the browser session only when it is `https` on `soundcloud.com`; an `http` address
  there is raised to `https`. Before, any address that contained `soundcloud.com` did.
- Finding a browser with a SoundCloud session no longer counts a host like `evilsoundcloud.com`.
- One writer at a time is now held with `flock`, so two writers can no longer both take over a stale lock.
- Every web request has one deadline from name lookup to the last byte, and a tool that prints without end is
  stopped, together with anything it started.
- Temporary files get unpredictable names and never follow a link. Leftovers of a killed writer, and a cookie jar
  left by a killed `ballroom sc whoami`, are swept.
- A closed or full output no longer ends in an error, and no trace is printed outside the test bench.
- `ballroom doctor` warns when `~/.local/bin/ballroom` is an older copy instead of a link to the command.

## [0.1.2] 2026-11-19

### Changed

- A browser session for SoundCloud is read only after you chose the browser, in the panel or with
  `ballroom sc cookies auto|BROWSER`. An empty setting no longer means "take the browser that is signed in", so a
  setting cleared to turn the session off in 0.1.0 stays off after the update. The automatic choice and its memo
  `sc-cookies.json` are gone.

### Fixed

- "Without a browser" in the panel shows the public profile field only while the saved setting really names no
  browser. Before, it switched on the click, even when saving the setting failed.

## [0.1.1] 2026-11-19

### Fixed

- Turning the browser session off now turns it off. `ballroom sc cookies -` and "Without a browser" in the panel
  stored an empty setting, and an empty setting means "take the browser that is signed in", so SoundCloud lists
  could still use a signed-in browser. The setting is now `none`, and no `yt-dlp` call and no profile request
  reads a browser then.
- The profile request to `soundcloud.com/you` carries only the cookies a browser itself would send there: domain
  exactly `soundcloud.com`, a path that covers `/you`, not expired. Before, every row whose domain ended in
  `soundcloud.com` went along, whatever its path. HttpOnly rows are now read like the others.
- The search field filters only the search. Words left in it no longer thin out LIKES, PLAYLISTS, UPLOADS or
  FAVORITES, where the field is not shown, so a list no longer claims that nothing in it matches.

## [0.1.0] 2026-11-19

The first release.

### Added

- **A clone of the built-in audio widget.** Ballroom takes the place of `omarchy.audio` while it is enabled and
  keeps its module and IPC names; disabling it gives the built-in widget back.
- **Outputs and inputs with their devices.** The level and mute of the default output and input at the top, every
  plugged in device below as its child, with its own level and mute, and a click to make it the default. A live
  level bar in every input row while the panel is open.
- **Volume per application**, with a mute and a route per stream. The dropdown on a stream starts with DEFAULT,
  then the outputs.
- **Routes per setup.** A rule holds for the set of outputs plugged in when it was chosen, so docking and
  undocking switch between rules by themselves, and an application without a rule here follows the default.
- **Caps on arrival.** An output that appears, is plugged in or is made the default is brought down to its cap
  first: 50 % for headphones by default, none for speakers, adjustable per kind and per device. A device you are
  listening to is never pulled down.
- **Undocking.** A stream on an unplugged output follows the default and comes back with its rule. A default left
  on an unplugged output moves to the next plugged in one and back once the chosen output returns.
- **Bluetooth.** The music codec, music or call mode, and whether WirePlumber may switch to call mode by itself,
  with the other outputs held muted while a headset switches.
- **An equalizer per device**, as a PipeWire process of its own in front of the default output: built in and
  own presets, AutoEQ import, up to 16 peaking filters and 4 shelves on each side, an automatic preamp, balance,
  mono and swapped channels. Off keeps it running and neutral and lowers the output by the preamp, so nothing
  that plays is interrupted and nothing gets louder.
- **A spectrum** of the output in the bar and in the panel, and of the microphone while the panel is open, through
  `cava`.
- **The stage**, a player without a window: radio from radio-browser.info, SoundCloud through `yt-dlp` with the
  session of a signed in browser, and DI.FM and its sister stations with a Premium listen key. Search, results,
  favorites, recently played, and a transport on the stage's own row in the panel.
- **A pause button in the bar** for the stage and for MPRIS players such as a browser: one click pauses all of it,
  the next plays exactly that again, a right click stops.
- **Tooltips** that say the level, what plays, what is paused and who is listening, and what each click does.
- **Scenes** that keep and bring back the defaults, levels, equalizer, Bluetooth modes and what the stage plays.
- **`ballroom doctor`**, a diagnosis of services, clock, xruns, defaults, the equalizer, foreign filters and
  configuration fragments, and missing tools.
- **A settings page in the panel**, built from the manifest: name, pause button, spectrum, input meters, the
  sections and their order, SoundCloud, status interval.
- **Foldable and movable sections** in the panel, and the whole panel from the keyboard.
- **The `ballroom` command** with every verb the panel uses, `--json` on each, fixed exit codes, and `--osd` for
  key bindings.

### Security and privacy

- No root, no sudoers file, no system unit, and no WirePlumber or PipeWire configuration fragment.
  WirePlumber is never restarted.
- The DI.FM listen key is never a process argument: it is read from a hidden prompt or stdin, checked with DI.FM
  before it is kept, stored readable by you only, handed to `mpv` over its socket, and masked in every text.
- The microphone is read only while the panel is open, never while it is muted, and a scene never unmutes one.
- The browser's cookie store is opened read only, and only its host column is read. The one file `yt-dlp` writes
  with the whole cookie jar is created by Ballroom, readable by you only, and deleted before any request goes out.
- Settings and runtime directories are readable by you only and refused when they are a link or someone else's.
  There is no fallback to `/tmp`.
- The command runs its tools from a fixed path, and the widget runs it with a cleared environment, a deadline and
  a limit on its output.
- `install.sh` does not replace a command or unit of the same name that belongs to another program, and the
  uninstaller does not remove one.

[0.3.1]: https://github.com/rogertobler/omarchy-ballroom/releases/tag/v0.3.1
[0.3.0]: https://github.com/rogertobler/omarchy-ballroom/releases/tag/v0.3.0
[0.2.0]: https://github.com/rogertobler/omarchy-ballroom/releases/tag/v0.2.0
[0.1.2]: https://github.com/rogertobler/omarchy-ballroom/releases/tag/v0.1.2
[0.1.1]: https://github.com/rogertobler/omarchy-ballroom/releases/tag/v0.1.1
[0.1.0]: https://github.com/rogertobler/omarchy-ballroom/releases/tag/v0.1.0

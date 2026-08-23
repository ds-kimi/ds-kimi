<h1 align="center">Kimi</h1>

<p align="center">
  <sub>Cybersecurity student in France. Most of what I build in public is for Garry's Mod,<br>
  and most of my time goes to the layer underneath it: C++, binaries, packets.</sub>
</p>

<p align="center">
  <a href="https://ds-kimi.fr">ds-kimi.fr</a> ·
  <a href="mailto:digital.services.kimi@gmail.com">email</a> ·
  <a href="https://github.com/ds-kimi?tab=repositories">repositories</a>
</p>

---

### Right now

I'm writing a vanish addon that fakes a full disconnect. The player leaves the
world, every scoreboard, `status`, server-side Lua and the A2S replies, and the
other clients get a real `player_disconnect` event, so there's nothing left to
notice.

Most of the work was in the engine. `CBasePlayer` edicts are `FL_EDICT_ALWAYS`,
so the transmit bit has to be cleared after the engine's own pass, and the delta
header promoted to a delete. Skip that second part and the entity just goes
dormant, keeping its name on everyone's scoreboard.

I'm also playing with faked player positions on Source 2013, to make life harder
for people running cheats.

### Projects

| | What it is | Where it stands |
|---|---|---|
| **[vanish-gmod](https://github.com/ds-kimi/vanish-gmod)** | Server-side player hiding for Garry's Mod. No client-side code, so nothing depends on a client cooperating. | Open source, BSD-3 |
| **[DSK-AC](https://github.com/ds-kimi/DSKAC)** | Server-side anti-ESP. The server decides what each client is allowed to know about other players, so a wallhack has nothing to draw. | Paid for a year, now free and open. No support |
| **[Auris](https://github.com/ds-kimi/Auris)** | Real-time speech-to-text in Garry's Mod. Captures player voice, decodes Opus, transcribes with whisper.cpp, hands the text to submodules through a hook API. | Open source |
| **[dsk_timer](https://github.com/ds-kimi/dsk_timer)** | Windows tray timer for work and break time, with plain activity stats. | Open source |
| **[DSKSUITE](https://dsksuite.com)** | Lua encryption, obfuscation and licensing for Garry's Mod. | Commercial |

DSK-AC annoyed enough people to get [its own thread on UnknownCheats](https://www.unknowncheats.me/forum/garry-s-mod/739017-gmod-antiesp.html).
I read it as a review.

### Tech I actually use

C++17/20 and Rust when it has to be fast or close to the metal, TypeScript when
it has to be a website, Lua because that's where the servers are. Linux day to
day, CMake and Ninja, Node when Node is unavoidable.

For debugging: gdb or LLDB first, `perf` when it's slow, IDA and x64dbg when
there's no source to read, Wireshark when I need to see what's actually on the
wire. I'd rather spend an afternoon finding out why something broke than an hour
working around it.

### Where the line is

I study network security, ethical hacking and forensics. The offensive side of
that stays in legal lanes: CTFs, vulnerable labs, my own machines, responsible
disclosure. Anti-cheat work is the same interest pointed the other way.

<details>
<summary>Numbers, if you like numbers</summary>
<br>

<p>
  <img src="https://gh-stats.work/api?username=ds-kimi&show_icons=true&theme=tokyonight&hide=issues,contribs" alt="GitHub stats" height="165" />
  <img src="https://gh-stats.work/api/top-langs/?username=ds-kimi&layout=compact&theme=tokyonight&langs_count=8" alt="Top languages" height="165" />
</p>

</details>

---

<p align="center">
  <sub>Happy to talk about Garry's Mod server internals, tooling that has to be fast,<br>
  or security in a responsible context.</sub>
</p>

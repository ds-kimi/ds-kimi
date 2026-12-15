```
$ xxd whoami
00000000: 6b69 6d69 206b 7563 2e20 7365 6375 7269  kimi kuc. securi
00000010: 7479 2073 7475 6465 6e74 2c20 6672 616e  ty student, fran
00000020: 6365 2e20 6966 2079 6f75 2072 6561 6420  ce. if you read
00000030: 7468 6520 6865 7820 636f 6c75 6d6e 2066  the hex column f
00000040: 6972 7374 2c20 7361 7920 6869 2e         irst, say hi.
```

I study cybersecurity in France. Most of what I publish is for Garry's Mod, and
most of the work behind it happens lower down, in C++, binaries and packets.

I like attacks I can run on my own hardware and then try to stop.
[keytremor](https://github.com/ds-kimi/keytremor) is the latest one. It reads
what you type on a MacBook from the laptop's motion sensor, with no microphone
and no permission prompt. [BRUTUS](https://arxiv.org/abs/2609.21569) described
the attack without code, so I wrote it, measured it on my own laptop, and added
a few defenses.

On Garry's Mod I work on the server side, because the client belongs to whoever
is cheating. My [anti-ESP](https://github.com/ds-kimi/DSKAC) has the server
decide what each client may know about other players, so a wallhack has nothing
to draw. It has
[a thread on UnknownCheats](https://www.unknowncheats.me/forum/garry-s-mod/739017-gmod-antiesp.html),
which I take as a compliment.

### Right now

prybar, a rewrite of Crowbar (the Source engine model tool) in Rust. It runs as
a CLI or as an MCP server, on Windows, Linux and macOS.

### Tools

C++, Rust, Lua, TypeScript, on Linux. gdb, IDA, x64dbg and Wireshark for the
rest.

### Contact

[ds-kimi.fr](https://ds-kimi.fr) · [email](mailto:digital.services.kimi@gmail.com)

<details>
<summary>GitHub stats</summary>
<br>

<img src="https://gh-stats.work/api?username=ds-kimi&show_icons=true&theme=tokyonight&hide=issues,contribs" alt="GitHub stats" height="165" />
<img src="https://gh-stats.work/api/top-langs/?username=ds-kimi&layout=compact&theme=tokyonight&langs_count=8" alt="Top languages" height="165" />

</details>

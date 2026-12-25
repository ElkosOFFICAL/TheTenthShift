# TheTenthShift 
## Is this a virus? Why does VirusTotal show a warning?

No. **The Tenth Shift** is a free fan game made with [Godot 4.8](https://godotengine.org). As of 25 December 2026, 2 of 69 scanners on VirusTotal flag it, and I believe both are false positives.

| Scanner | Result |
|---|---|
| Gridinsoft | `Trojan.Heur!.0225202F` |
| Trapmine | `Malicious.high.ml.score` |
| Microsoft, Kaspersky, BitDefender, ESET, Malwarebytes, Avast and the others | Nothing found |

Both results are automatic guesses, not matches to a known virus.

**Why this happens**

Every Windows game exported from Godot is built on the same blank program, called an export template. That template gets the same two warnings from the same two scanners, without any of my game's files in it. Compare them yourself:

- [This game on VirusTotal](https://www.virustotal.com/gui/file/03cee0a9ed6f039b5187090de8f868c1b216dfec09a44d8345d134662f9005e4)
- [The blank Godot 4.8 template on VirusTotal](https://www.virustotal.com/gui/file/582330ed96d4981bc408e6db5cf2c46033c5e46c43254f229a6ab1ee1711f9eb)

**What the game does on your PC**

- It has no online features, and its code never connects to the internet.
- Its code doesn't start any other programs.
- Your save, plus Godot's own logs and cache, goes in `%APPDATA%\Godot\app_userdata\The Tenth Shift`.

The source includes a developer script, `tools/make_voice.gd`, that uses PowerShell to record the phone voice with Windows' built-in speech. The game never runs it.

**Don't want to trust the .exe?**

The full source code is in this repository. Open it in Godot 4.8 and run it, or export your own copy.

**Check that your download is the original**

Run this in PowerShell, in the folder with the game:

```powershell
Get-FileHash .\TheTenthShift.exe -Algorithm SHA256
```

It should show:

```
03CEE0A9ED6F039B5187090DE8F868C1B216DFEC09A44D8345D134662F9005E4
```

If it doesn't match, you don't have the original file, so don't run it.

Windows may also say "Unknown publisher". That's because the game isn't signed with a paid certificate.

*This is an unofficial, non-commercial fan game. It is not affiliated with or endorsed by Scott Cawthon or Steel Wool Studios.*

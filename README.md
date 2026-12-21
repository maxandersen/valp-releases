# Valp

Valp is a tiling terminal for macOS, Linux and Windows. Organize terminals in workspaces, split tabs into panes and pick up existing Rex or zmx sessions.

## Download

These are [early-access builds](https://github.com/maxandersen/valp-releases/releases/tag/early-access). The links stay the same as new builds replace older ones. This repository distributes binaries. GitHub’s automatic “Source code” archives don’t contain Valp.

**Not sure which one to pick?** Download the executable for your machine. You don’t need to install Java first.

> [!IMPORTANT]
> **macOS:** Already have JBang? [Run Valp directly](#run-with-jbang) without downloading a native launcher. The native launchers aren’t notarized yet. If Terminal prints `killed` or macOS can’t verify the developer, [check the download and approve it](#if-macos-blocks-the-download).

| Platform | Executable | Small launcher (experimental) | Java 25+ |
| --- | --- | --- | --- |
| macOS · Apple silicon | [Download](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-osx-aarch_64) | [Download jr](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-jr-osx-aarch_64) | [Download JAR](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-osx-aarch_64.jar) |
| macOS · Intel | [Download](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-osx-x86_64) | [Download jr](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-jr-osx-x86_64) | [Download JAR](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-osx-x86_64.jar) |
| Linux · x86-64 | [Download](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-linux-x86_64) | — | [Download JAR](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-linux-x86_64.jar) |
| Linux · ARM64 | [Download](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-linux-aarch_64) | — | [Download JAR](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-linux-aarch_64.jar) |
| Windows · x86-64 | [Download](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-windows-x86_64.exe) | [Download jr](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-jr-windows-x86_64.exe) | [Download JAR](https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-windows-x86_64.jar) |

- **Executable:** unpacks Valp and fetches Java 25 on first run if needed.
- **jr:** downloads Valp and a suitable Java runtime on first run. You don’t need the `.update.json` files.
- **JAR:** use this if you already have Java 25 or newer. Pick the JAR for your platform, not the plain `valp.jar` used by the JBang catalog.

Run without arguments to open a terminal window. Add `--help` for the CLI. Rex and zmx are optional.

## macOS

### Run with JBang

[JBang](https://www.jbang.dev/download/) can fetch Java 25 and run the platform JAR directly. Pick the command for your Mac. Use `--fresh` to get the latest early-access build, or omit it to reuse the cached download.

**Apple silicon**

```sh
jbang --fresh --java 25 -R--enable-native-access=ALL-UNNAMED https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-osx-aarch_64.jar
```

**Intel**

```sh
jbang --fresh --java 25 -R--enable-native-access=ALL-UNNAMED https://github.com/maxandersen/valp-releases/releases/download/early-access/valp-osx-x86_64.jar
```

### Run a downloaded executable or jr launcher

Open Terminal and run `uname -m`. Pick Apple silicon for `arm64` or Intel for `x86_64`. Assuming you downloaded the executable to Downloads:

```sh
cd ~/Downloads
file=valp-osx-aarch_64
chmod +x "$file"
./"$file"
```

For Intel, set `file=valp-osx-x86_64` instead. For jr, use `file=valp-jr-osx-aarch_64` or `file=valp-jr-osx-x86_64`.

### If macOS blocks the download

If the launcher stops before printing anything, first check the file you downloaded. In the same Terminal window, run:

```sh
shasum -a 256 "$file"
```

Compare the result with the line for **that exact filename** in [checksums_sha256.txt](https://github.com/maxandersen/valp-releases/releases/download/early-access/checksums_sha256.txt). If it matches and you trust the download, go to **System Settings → Privacy & Security** after the failed launch. If macOS shows **Open Anyway** for Valp, [follow Apple’s instructions](https://support.apple.com/en-us/102445) and try launching it again.

If that option isn’t available for the command-line executable, you can remove quarantine from just the verified file and run it again:

```sh
xattr -d com.apple.quarantine "$file"
./"$file"
```

If you picked jr, you can optionally install Valp as a macOS app with `./"$file" -Xjr:install`.

## Linux

Run `uname -m` to check your architecture. For `x86_64`:

```sh
cd ~/Downloads
chmod +x valp-linux-x86_64
./valp-linux-x86_64
```

For `aarch64`, use `valp-linux-aarch_64` in both commands. Run Valp from a graphical desktop session.

## Windows

Download the `.exe` and double-click it, or run it from PowerShell:

```powershell
cd "$HOME\Downloads"
.\valp-windows-x86_64.exe
```

For jr, run `.\valp-jr-windows-x86_64.exe` instead. If Windows warns about an unknown publisher, check the download before deciding whether to run it.

## Running a JAR

From the download directory, substitute the filename for your platform:

```sh
java --enable-native-access=ALL-UNNAMED -jar valp-linux-x86_64.jar
```

## Verify a download

Compare the SHA-256 for your file with [checksums_sha256.txt](https://github.com/maxandersen/valp-releases/releases/download/early-access/checksums_sha256.txt). On macOS use `shasum -a 256 FILENAME`, on Linux `sha256sum FILENAME`, or in PowerShell `Get-FileHash FILENAME -Algorithm SHA256`.

If the checksum doesn’t match, don’t run the file. A new build may have replaced the release since you downloaded it. Download the file and checksums again.

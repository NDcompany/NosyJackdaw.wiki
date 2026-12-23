# Installation

NosyJackdaw comes as two programs:

- `nosyjackdaw`: the command line. Every stage, the queue and the MCP server live here.
- `nosyjackdaw-app`: the desktop app, for the same jobs and queue in a window.

You can download a build from the releases page or build both from source.

## Download a build

Go to [the latest release](https://github.com/NDcompany/NosyJackdaw/releases/latest) and pick the file for your system:

| System | File |
|---|---|
| Windows 10 or 11, 64-bit | `nosyjackdaw-x86_64-pc-windows-msvc.zip` |
| Linux, 64-bit (x86_64) | `nosyjackdaw-x86_64-unknown-linux-gnu.tar.gz` |

These links always point at the newest version:

- https://github.com/NDcompany/NosyJackdaw/releases/latest/download/nosyjackdaw-x86_64-pc-windows-msvc.zip
- https://github.com/NDcompany/NosyJackdaw/releases/latest/download/nosyjackdaw-x86_64-unknown-linux-gnu.tar.gz

Each release also has `SHA256SUMS.txt`. Check your download against it before you run it.

From 0.1.1 on, GitHub also records that each file was built from our source code. With the [GitHub CLI](https://cli.github.com) you can check that:

```sh
gh attestation verify nosyjackdaw-x86_64-unknown-linux-gnu.tar.gz --repo NDcompany/NosyJackdaw
```

If you used 0.1.0, update: its first query downloads a DuckDB extension (48 MB) and fails without an internet connection. 0.1.1 has it built in.

### Windows

1. Unzip the file into a folder of its own, such as `C:\Tools\NosyJackdaw`.
2. Open PowerShell in that folder and check it runs:

   ```powershell
   .\nosyjackdaw.exe --version
   ```

3. Double-click `nosyjackdaw-app.exe` for the desktop app.

To check the download first:

```powershell
Get-FileHash .\nosyjackdaw-x86_64-pc-windows-msvc.zip -Algorithm SHA256
```

and compare the hash with the line for that file in `SHA256SUMS.txt`.

Windows may warn that the program is from an unknown publisher, because the builds are not signed yet. Choose **More info**, then **Run anyway**, if the hash matched.

### Linux

```sh
sha256sum -c --ignore-missing SHA256SUMS.txt   # in the folder holding both downloads
tar -xzf nosyjackdaw-x86_64-unknown-linux-gnu.tar.gz
cd nosyjackdaw-x86_64-unknown-linux-gnu
./nosyjackdaw --version
```

Put `nosyjackdaw` somewhere on your `PATH`, for example `~/.local/bin`. The Linux build is made on Ubuntu 22.04, so it needs glibc 2.35 or newer.

## Build from source

You need [Rust](https://www.rust-lang.org/tools/install) (stable) and a C compiler, because DuckDB is compiled into the program. On Windows that means the Visual Studio Build Tools with the C++ workload; on Linux, `gcc` or `clang`.

```sh
git clone https://github.com/NDcompany/NosyJackdaw.git
cd NosyJackdaw
cargo build --release                                       # the command line
cargo build --release --features gui --bin nosyjackdaw-app  # the desktop app
```

The programs land in `target/release/`. The first build compiles DuckDB and takes a long time: 12 to 40 minutes on an ordinary laptop. Later builds are quick.

On a small machine, limit the build so it does not run out of memory:

```sh
CARGO_BUILD_JOBS=2 nice -n 19 cargo build --release
```

## ShoutingToad, for crawls

The `crawl` and `history` stages and the `linkstate` input come from [ShoutingToad](https://github.com/NDcompany/ShoutingToad), our open-source SEO spider. Install it from [its releases](https://github.com/NDcompany/ShoutingToad/releases/latest), then either:

- put `shouting-toad` on your `PATH`, or
- set `SHOUTING_TOAD_BIN` to the full path of the program.

The other stages (frames, DNS, TLS, classify, hand checks, analysis, reports) do not need it.

## Folders

NosyJackdaw does not install anything. It reads job files from wherever you point it and writes data to the folder you pass as `--data-dir`. A layout that works well:

```text
research/
  jobs/        job files (*.toml)
  studies/     study files for analyze run
  reports/     report files for report build
  templates/   job templates for the MCP server
  state/       queue state and logs
  data/        everything the stages write
```

Next: the [Quick start](Quick-Start).

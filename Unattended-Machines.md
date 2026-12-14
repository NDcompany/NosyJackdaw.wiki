# Unattended machines

NosyJackdaw is made to run on a spare machine for days or weeks without anyone watching: an old laptop, a mini PC or a small server. This page sets one up on Linux with systemd.

## What keeps the machine safe

| Guard | What it does |
|---|---|
| Memory and CPU limits | The units below cap NosyJackdaw at 5 GB of memory and three CPU cores, at low priority for the processor and the disk |
| Thermal guard | No new job starts above 85 °C; a running heavy job is paused above 90 °C and resumed below 80 °C |
| Free-disk floor | `job run` skips the run (exit code 0) when the data disk has less than 40 GB free, so a full disk never corrupts a dataset |
| One heavy job | Only one heavy job and one Common Crawl reader run at a time |
| Resume | Every stage carries on where it stopped after a crash, a stop or a reboot |
| Retries | DNS, crawl and history retry failures on our side (a dropped line, a resolver that stopped answering) and mark what still fails as `temp_fail`, never as a dead site |

## 1. Install

Put the `nosyjackdaw` binary somewhere on the machine, for example `/usr/local/bin/nosyjackdaw`, and install [ShoutingToad](https://github.com/NDcompany/ShoutingToad/releases/latest) if your jobs crawl. Make folders for jobs, state and data:

```sh
mkdir -p ~/research/jobs ~/research/state ~/research/data
```

## 2. Write the units

`queue units` writes two systemd unit files for your folders:

```sh
nosyjackdaw queue units --exe /usr/local/bin/nosyjackdaw \
  --jobs-dir /home/research/jobs --state-dir /home/research/state --data-dir /home/research/data \
  --out-dir units
```

Use absolute paths: systemd does not start in your folder.

`nosyjackdaw-queue.service` runs the queue:

```ini
[Unit]
Description=NosyJackdaw job queue scheduler

[Service]
Type=simple
ExecStart=/usr/local/bin/nosyjackdaw queue run --jobs-dir /home/research/jobs --state-dir /home/research/state --data-dir /home/research/data
Restart=on-failure
MemoryMax=5G
CPUQuota=300%
Nice=10
IOSchedulingClass=idle
CPUSchedulingPolicy=batch

[Install]
WantedBy=default.target
```

`nosyjackdaw-job@.service` runs one job by its id, outside the queue:

```ini
[Unit]
Description=NosyJackdaw job runner (%i)

[Service]
Type=oneshot
ExecStart=/usr/local/bin/nosyjackdaw job run --data-dir /home/research/data /home/research/jobs/%i.toml
MemoryMax=5G
CPUQuota=300%
Nice=10
IOSchedulingClass=idle
CPUSchedulingPolicy=batch
```

## 3. Start them

Copy the units to your user's systemd folder and start the queue:

```sh
mkdir -p ~/.config/systemd/user
cp units/*.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now nosyjackdaw-queue.service
loginctl enable-linger "$USER"
```

`enable-linger` keeps your user's services running after you log out and starts them at boot.

If `shouting-toad` is not on the service's `PATH`, tell NosyJackdaw where it is:

```sh
systemctl --user edit nosyjackdaw-queue.service
```

```ini
[Service]
Environment=SHOUTING_TOAD_BIN=/opt/shouting-toad/shouting-toad
```

To run one job right away without the queue:

```sh
systemctl --user start nosyjackdaw-job@email-security.service
```

That runs `/home/research/jobs/email-security.toml`.

## 4. Watch it

```sh
systemctl --user status nosyjackdaw-queue.service
nosyjackdaw queue status --state-dir /home/research/state
nosyjackdaw queue tail --state-dir /home/research/state email-security
journalctl --user -u nosyjackdaw-queue.service -f
```

The [desktop app](Desktop-App) on another computer can show the same jobs if it can read the jobs, state and data folders, for example over a network share.

## Other programs on the same machine

If other programs crawl from the same machine, share a lock file with `queue run --heavy-lock` so only one heavy crawl runs at a time. See [The queue](Queue#sharing-a-machine-with-other-crawlers).

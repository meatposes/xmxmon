# AGENTS.md

Orientation for an agent (or human) working on xmxmon. Read this before changing
code — several design choices look arbitrary but are forced by hardware or by
mistakes already made and corrected.

## What this is, in one paragraph

xmxmon measures Intel Arc matrix-engine (XMX) and general GPU utilization by
opening a **Level Zero metric streamer** on the device and reading hardware
counters. The single most important property: it observes the *device*, never the
*process*. It does not launch, wrap, `LD_PRELOAD`, ptrace, or otherwise attach to
the workload. That is what makes it work identically for any framework, including
workloads inside other containers you don't control.

**Do not add process attachment, injection, or wrapping.** Every prior tool in this
space failed precisely there (see [Dead ends](#dead-ends)). If a feature seems to
need it, it almost certainly belongs somewhere else.

## Repo map

| File | Role |
|---|---|
| `xmxmon.cpp` | The sampler. Single-file C++, links only `libze_loader`. Emits CSV or ndjson. Everything else is downstream of this. |
| `xmx-summary.py` | Reads a CSV, prints an XMX verdict plus utilization stats; `--detailed` adds the overhead section. |
| `xmxderive.py` | **Shared** per-metric-group profiles: derived-metric math, raw grouping, the TUI hero spec, and the web-UI view spec. The daemon, TUI, web UI, and summary all go through it — do not reimplement any of this elsewhere. One profile per Level Zero group; adding a group is a data change here. See `docs/metric-groups.md`. |
| `xmxmond.py` | Daemon: one `xmxmon --json` subprocess per device, aggregates into rates/gauges, serves HTTP. |
| `xmxmon-tui.py` | Terminal UI. Thin HTTP client on the daemon — no GPU access of its own. Renders the active group's `hero` spec; `g` opens the metric-group picker. |
| `wui.html` | Web UI, served by the daemon when enabled. Vanilla JS, SSE, canvas. No build step, no dependencies. Data-driven from the snapshot's `view` spec; the header has the group dropdown and the "sync all" toggle. |
| `xmxmon.yaml.example` | Tracked config template. Users copy it to `xmxmon.yaml`, which is gitignored. |
| `docker-compose.override.yml.example` | Tracked template for machine-specific Compose changes; the real override is gitignored and auto-merged by Compose. |
| `Dockerfile` | Ubuntu + Intel graphics PPA + `g++` build of the sampler. |
| `docker-compose.yml` | Daemon deployment. |
| `grafana-dashboard.json` | Import-ready dashboard (VectorEngineProfile); uses a datasource picker, no hardcoded UID. |
| `grafana-dashboard-{compute,memory,cache}.json` | Hand-built per-group dashboards (ComputeBasic / MemoryProfile / DeviceCacheProfile). Same generic `xmxmon_*` series and templating as the default. |
| `grafana-dashboard-{stalls,render,depth,renderpipe,rt,xve-raster,xve-rt}.json` | Auto-generated dashboards for the remaining switchable groups — hero plus levels/bandwidth/counter panels straight from each group's metric list. Functional, not hand-tuned; promote to a curated `xmxderive` profile if a group earns one. |
| `docs/metric-groups.md` | How the per-group views work and how to add one. |

## Build and test

```sh
g++ -O2 -o xmxmon xmxmon.cpp -lze_loader     # host build
docker build -t xmxmon .                      # container build
```

There is no test suite, and a meaningful one would need a GPU. **Validate changes
against real hardware using controls**, in this order:

1. **Enumeration.** `./xmxmon --list` prints devices and time-based metric groups.
   Fails fast if the environment is wrong.
2. **Negative control.** Sample an idle device. Everything should read zero. If
   idle shows activity, the aggregation or unit handling is broken.
3. **Positive control.** Run a large fp16 matmul loop (PyTorch XPU:
   `a @ b` on 4096³ half tensors) and sample it. `XVE_INST_EXECUTED_XMX_FP16` must
   go strongly non-zero while the other precisions stay at zero. This is the
   canonical proof that per-precision resolution works end to end.
4. **Daemon round trip.** `POST /capture` → run something → `POST /capture/stop` →
   confirm `GET /captures` reports a non-zero row count and the ndjson exists.
5. **Group switch.** `POST /group` to another group; confirm the snapshot's
   `group` and `view` change and the window resets (a metric unique to the new
   group appears). A group not on the device, and a switch during a capture, must
   both return 409.

For reference, a saturating memory copy on an Arc Pro B70 sustains ~585 GB/s
combined read+write; a fp16 matmul loop reaches roughly 7% of XVE slot capacity.
Numbers wildly away from these mean something regressed.

## Platform constraints that shape the design

These are hardware/driver facts, not choices. Don't "fix" them.

- **One metric group active per device at a time.** Sampling `MemoryProfile` and
  `VectorEngineProfile` simultaneously is impossible. Hence one `group` setting,
  not a list.
- **One streamer per device.** The daemon owns the device's counters while it
  runs; the standalone CLI will fail to open against the same GPU. This is worth
  surfacing clearly in any error path you touch.
- **Counters are device-wide.** Two workloads on one GPU are summed with no way to
  separate them. Any per-process attribution feature is not implementable this way.
- **`VectorEngineProfile` is dGPU-only.** It is absent on integrated graphics, so
  code must tolerate a device that lacks the requested group.
- **Requires `dev.xe.observation_paranoid=0`** (or `dev.i915.perf_stream_paranoid=0`
  on the older driver). Without it, `zetMetricStreamerOpen` fails. It's a host
  sysctl — a container cannot set it for you. A `/etc/sysctl.d/` file alone is not enough when the driver
  loads after `systemd-sysctl` runs at boot (seen on a 5-GPU box after every reboot: the samplers emit only
  `xmxmon_capturing`); `contrib/60-gpu-observation.rules` re-applies it when each card appears.

## Level Zero specifics that will trip you

- **`ZET_ENABLE_METRICS=1` must be set before `zeInit`**, not after. `xmxmon.cpp`
  calls `setenv(..., 0)` at the top of `main` precisely for this. Moving `zeInit`
  earlier silently disables all metrics.
- **Pick the driver that has GPU devices.** `get_devices()` iterates drivers rather
  than assuming index 0 — systems with an NPU or multiple L0 drivers otherwise
  enumerate nothing.
- **`zetMetricGroupCalculateMetricValues` returns a flat array** of
  `n_reports × n_metrics`. The loop striding by `nm` depends on that layout.
- **Metric values are typed** (`zet_typed_value_t`); always go through
  `value_as_double`. Assuming one type will produce silently wrong numbers.
- **Time-based sampling only.** `--metric-query` style per-kernel-instance mode
  rejects `VectorEngineProfile` outright. Don't spend time there.
- **The driver may round the sampling period.** The tool prints the actual period
  it was given; a request for 100 ms may come back as ~54 ms.

## Daemon architecture

`xmxmond.py` runs one `xmxmon --json` **subprocess per device** rather than linking
Level Zero itself. That isolates a crashed or wedged sampler to one device and
keeps the C++ side single-purpose.

Lifecycle details that matter:

- **A metric-group switch (`POST /group`) restarts the child**, since the group is
  fixed at streamer-open time: `_run()` breaks its read loop and re-spawns when
  `_want_group` differs, and `_spawn` **clears the rolling window** (mixing two
  groups' metrics would corrupt every derived ratio). In-memory only; config wins
  on restart.
- **Captures do NOT restart the child.** They tee samples at the current rate.
  Reopening the streamer to raise the rate could wedge the OA session on a busy
  device — an uninterruptible driver call that froze telemetry and left the daemon
  respawning against a hung context, the pattern that escalates a GPU hang. So
  `capture_period_ms` is ignored. **Do not reintroduce a per-capture rate change.**
  A timed capture is ended by a wall-clock watchdog (`capture_watchdog` →
  `check_capture_expiry`), not the `until` check on sample arrival — a stalled
  streamer once pinned a zero-row capture open forever.
- **Respawns back off.** A child dying within ~5 s of spawning (a failed or wedged
  streamer open) increments a counter; the loop then sleeps up to 30 s. Never
  tight-retry an OA open — that is what drives a wedge toward a card reset.
- **Switchable groups are enumerated at startup.** `enumerate_groups` parses
  `xmxmon --list` into `AVAILABLE[device]`, minus `UNSWITCHABLE_GROUPS`
  (`EuStallSampling`, `TestOa` — they need a different Level Zero mechanism, not
  the time-based streamer, so they would crash on open). `POST /group` validates
  against that per-device list — the real safety boundary. The UI's "all devices"
  path additionally offers only the intersection across devices (so a mixed
  fleet can't be sent a group one card lacks), but that is a convenience on top of
  the per-device check. `xmxderive.SWITCHABLE` only sets the preferred ordering
  (profiled groups first); a group with no profile falls back to the
  VectorEngineProfile view.
- **Captures are tee'd, not buffered.** Rows are written as they arrive, so a
  killed daemon still leaves a valid partial ndjson. Preserve this — a previous
  generation of tooling lost entire captures by flushing only at exit.
- **`snapshot()` aggregates a rolling `window_s`.** Counters become per-second
  rates (sum ÷ window); levels are averaged. Which is which is decided by
  `xmxderive.is_percent()`, and `SKIP` drops bookkeeping fields (timestamps,
  context IDs). **A metric not recognised as a level is treated as a counter** —
  add new percentage/frequency/pre-computed-rate metrics to `xmxderive.PERCENT`
  (or ensure they match its suffix rules) or they will be divided by time and
  read as huge nonsense numbers.
- **Each snapshot carries its `group` and a `view` spec** (from the group's
  profile in `xmxderive`). The web UI renders that spec; the TUI reads the
  group's `hero`. Downstream code must not hardcode which metrics a group has.

## Interpreting output — the traps

These caused real wrong conclusions during development. Encode them in any
docs, UI copy, or analysis you write.

- **A decode-only capture proves nothing about XMX.** Matrix engines light up on
  matrix-shaped work. An LLM generating one token at a time does matrix-*vector*
  products, so XMX reads zero even in backends that use it heavily for batched
  work. Always capture a batch/prefill-heavy phase before concluding a backend
  "doesn't use XMX."
- **Mixed-precision DPAS is bucketed under the wider operand.** An instruction with
  8-bit activations against 2-bit weights increments `XMX_INT8`, not `XMX_INT2`.
  `XMX_INT2` requires *both* operands at 2-bit, which essentially never happens in
  real workloads. A zero INT2 counter does not mean 2-bit data never reached the
  matrix engine.
- **Derived ratios need a reference, not a spec.** `prep work / XMX` is only
  meaningful against a measured floor — `xmxderive.PREP_REFERENCE` (~0.034) came
  from a dense fp16 matmul, not from documentation. If you add a ratio, measure
  its floor on a known workload and say so; never invent a "good" threshold.
- **Percentages average, counters sum.** When aggregating a capture offline,
  percentage metrics must be averaged and counters converted to per-second, or
  ratios mixing the two are silently wrong. The canonical set is
  `xmxderive.is_percent()`; the daemon and `xmx-summary.py` both use it so live
  and offline numbers agree — verify they still match after touching either. A
  percentage metric missing from that set gets divided by time and reads as a
  huge nonsense number (this bug shipped once for `L3_STALL`).
- **Derived ratios are exported too.** `/metrics` emits `xmxmon_derived` from the
  same `xmxderive.derive()` output the TUI uses, so Grafana graphs identical
  numbers. If you add a derived metric, it appears in Prometheus automatically
  via the `_slug()` of its label — keep labels stable or you rename the series.
- **Nothing here knows a theoretical maximum.** Every "peak"/"max" is empirical:
  WUI charts auto-scale to the rolling window, the TUI peak-holds since launch,
  `xmx-summary.py` reports the largest sample. A full-looking bar means "busiest
  moment observed," not "saturated." Don't add a percentage-of-peak display
  without an explicitly configured ceiling.
- **`GPU_MEMORY_BYTE_*` is VRAM only** — device-local memory, measured at the
  memory controller. Host RAM over PCIe is `SYSMEM_TRANSACTION_*`; cache traffic is
  the `L3_*` family. Don't conflate them.

## Security posture

- **The web UI and Prometheus exporter are off by default and must stay that way.**
  Neither has authentication.
- **The daemon binds loopback by default**; compose publishes to `127.0.0.1`. A
  change that exposes either surface by default is a regression, not a convenience.
- The capture and group-switch (`POST /group`) APIs are unauthenticated too, so
  they inherit the same loopback bind restriction. A group switch is device-wide,
  so anyone who can reach the daemon changes the group for every viewer of that
  GPU — another reason the default bind stays on loopback.
- The container needs only `--device /dev/dri`. **Never add `--privileged`, host PID
  namespace, or host network to make something work** — if that seems necessary,
  the approach is wrong.

## Dead ends

Do not spend time re-attempting these; each was tried and failed for a structural
reason.

- **`xpu-smi` / `xpumcli`.** EU/XMX metrics return `N/A` — not implemented for Arc
  B-series in this driver generation. Its memory-bandwidth metrics are equally
  broken: it reported ~0 during a verified 585 GB/s load. Not a permissions issue.
  Don't cross-check against it.
- **VTune attach mode.** The GPU plugin cannot hook an already-running process by
  design; it must launch the target. Its instruction-count characterization costs
  100–200× slowdown, which is unusable alongside a real benchmark.
- **`unitrace` (pti-gpu).** Reads the right counters, but must launch the target,
  and never reliably flushed results for a long-running server. Superseded
  entirely by the streamer approach here.

## Conventions

- **Style:** match what's there. C++ is single-file with `ZE_CHECK`-wrapped calls.
  Python is stdlib-only except `PyYAML` — **do not add dependencies**; the value of
  this tool is that it drops onto a machine and runs. The web UI is vanilla JS with
  no build step; keep it that way.
- **Comments** explain constraints the code can't show (hardware limits, ordering
  requirements), not what the next line does.
- **License headers:** every source file carries `SPDX-License-Identifier: Apache-2.0`.
- **Commits:** imperative subject, body explaining *why*. Never commit personal
  hostnames, IPs, emails, network names, or captured data — `.gitignore` covers the
  compiled binary, CSVs, ndjson, and `captures/`.
- **Local operational settings are not repo settings.** `xmxmon.yaml` and
  `docker-compose.override.yml` are gitignored user-owned files, created by
  copying the tracked `.example` templates. Machine-specific values (extra
  devices, exposed ports, UI enabled) belong there and must never be committed.
  To change a default, edit the `.example` template — and keep it conservative,
  because it is what a stranger gets.
- **The daemon must survive a missing config.** A fresh clone has no
  `xmxmon.yaml`, and Docker materializes a *directory* at a missing bind-mount
  source — so config loading checks `os.path.isfile` and falls back to built-in
  defaults with a warning instead of crashing. Keep that property.

## Known gaps

- No test suite; validation is manual against hardware (see above).
- No configurable peak-bandwidth ceiling, so bandwidth can't be shown as a
  percentage of hardware capability.
- Multi-group sampling is impossible per device, so comparing e.g. stall data with
  XMX data requires two runs (or two devices with different `groups:`) and manual
  correlation. Views adapt to whichever group is active, but they cannot show two
  groups at once for one device.
- The B-series XVE count is not read from the device, so slot-occupancy estimates
  in external analysis are hand-computed rather than derived.

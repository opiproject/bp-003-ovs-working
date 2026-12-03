# Mentor review — 2026-12-03

**From:** Josh Brooks  
**To:** Yash Singh  
**Covers:** PRs #1–#5 and the wiki through Week 12 (repo `c92cab7`, 2026-11-12). Nothing newer was on `main` when this was written.

I reviewed the validation write-ups, the raw session summaries, and the offload-proof contract. I used Cursor to clean up the language, QC the numbers against the raw iperf and session files, and check NVIDIA’s current DOCA release notes (3.5 and 3.6). The conclusions below are mine.

## What holds

The Arm-side OVS-DOCA proof is real. Under load, data flows show `dp:doca` and `offloaded:yes`, Arm `%soft` stays at 0, and the software path is the negative control. You scored contract item 4 as not met on the September macvtap runs instead of stretching it. Committing the raw data is what made the metric bug checkable. Keep doing that.

The later attach work is useful and mostly careful:

- Single-queue macvtap tops out near 30 Gbit/s because one host vhost thread saturates. Four queues move the offloaded modes to about 51–56 Gbit/s, and the hottest vhost thread is still full.
- mlx5 VF passthrough reaches about 93.5 Gbit/s. At MTU 1500 that is TCP line rate on a 100 Gbit/s link (about 94.1 Gbit/s of payload). That is a ceiling study. It is not the Blueprint guest path. The contract fails if VF passthrough is labeled vDPA.
- Virtio-net emulation drops host vhost to 0 cores and keeps a stock `virtio_net` guest. The November numbers (about 42–47 Gbit/s, ~2 million retransmits per run) are exploratory. Both VFs sat on one static PF, so traffic never crossed the switch, and the controller offered send-side TSO without receive-side TSO. Do not rank those Gbit/s figures against macvtap or VF passthrough.
- TC and OVS-DOCA match on bulk TCP wherever you measured them fairly. They differ in Arm cost: TC is nearly idle, OVS-DOCA keeps about one core polling. OVS-DOCA stays the locked datapath because of the sponsor decision and NVIDIA’s direction, not because it won a speed test.

## The September speed claim

The “OVS-DOCA is 13.5% faster than TC” line in `docs/validation/results/2026-09-28-datapath-comparison.md` is wrong. The harness read iperf3 `sum_received`, which hits [esnet/iperf#836](https://github.com/esnet/iperf/issues/836): in 4 of 9 runs the receiver clock ran long and understated throughput. Sender totals put that matrix at about 28.1 Gbit/s (TC) vs 28.8 Gbit/s (OVS-DOCA), ranges overlapping.

You already did the right first fix. The banner is on that doc and on the `RESULTS.md` row, `opi_bench.sh` and `make_evidence.py` now use `sum_sent`, and issue #2 is closed. Do not reopen the metric. Do rewrite the comparison doc from the sender-side numbers so the banner is not sitting on top of a conclusion we already know is false. Drop “supports the Blueprint’s locked choice” from that table.

## Still open

1. **dh5.** On 11 November a DPF deployment reprovisioned the card (its own BFB, emulation cleared, host reboot). Get a written answer on whether dh5 is still under DPF before trusting any new number. Restore a known image before the next matrix. This is the blocker.
2. **Contract item 4.** The frozen attach in `docs/SPONSOR_DECISIONS.md` (2026-09-09) is still DPDK hardware vDPA plus vhost-user on a host VF. Emulation was your proposal, and it is a real NVIDIA path, but it is not that freeze. “Met in intent” is not a pass. Do not start another attach until we say which one Gate A uses. Kernel `mlx5_vdpa` stays closed: DOCA-Host ships a dummy module.
3. **Contract item 3.** `dpctl/offload-stats-show` is rule bookkeeping, not packet counters. Close item 3 with two samples under load (`ethtool -S` on the uplink and representors, plus `dpif/show` hit/miss and offloaded-packet share). `%soft` 0 is fine for kernel and TC mode. In DOCA mode the poll thread shows up as user time, so it is not the proof.
4. **Package.** `docs/bom.md` is still a stub even though the version strings are in the results. The September comparison body is stale. The deployment guide is still a stub. Gate A needs those caught up to the evidence, not another attach experiment.
5. **Known issue, not a NVIDIA ticket from you.** Leaving OVS-DOCA by editing the live config crashed `ovs-vswitchd` (`conntrack-offload.c` assert). Keep the repro notes. I will take the bug question to OPI. Do not file it yourself.

Live migration stays deferred. One BlueField-3 cannot prove it. A second card is a later conversation, not this sprint.

## DOCA 3.6

Checked against NVIDIA’s 3.6.0 notes (docs updated through late November 2026). 3.6.0 is the LTS release: three years of bug and CVE fixes. Downloads and the [3.6 changes page](https://networking-docs.nvidia.com/doca/archive/3-6-0/changes-and-new-features) are up. Pin the next lab image here once dh5 is ours again. Do not wait on 3.6 to finish Gate A, and do not stay on 3.5 for the published BOM.

What 3.6 changes for this project:

- **OVS gets simpler.** DOCA Ethernet is the default OVS-DOCA datapath (`type=doca`), instead of the DPDK port type, hugepages, and a permanently busy poll core. TCP connections also stick to one ECMP next hop when a load balancer is in the path. That is the cleanup worth taking.
- **`bfb-install` is gone.** 3.5 was the last release that has it. 3.6 uses DOCA Installer. `ofed_info` is on the way out; use the package manager (`apt info doca-networking`).
- **Virtio-net emulation live migration is less brittle.** On the 26.07 controller, `virtio_net_emu` could crash during concurrent VM live migration and take down every VF on the host. 3.6 fixes that, and it fixes a VLAN-filter guest failing migration load. Packed virtqueues are still unsupported on a VF you intend to migrate. Controller “live update” and firmware live patch are not VM live migration. None of this un-defers live migration: we still have one card.
- **Kernel vDPA is not fixed.** The 3.6 hardware-vDPA page is the same DPDK application plus vhost-user recipe. It still tells you to build DPDK v20.11 and QEMU v2.12. Do not follow that literally. Use the DPDK that ships with the DOCA image. Nothing in the 3.6 notes says the dummy `mlx5_vdpa` module was replaced.

## Next push, in order

1. Confirm dh5 is out of DPF. Restore a known BFB. Smoke `sw` and `doca` on the existing macvtap path so we know the card matches the old proof.
2. Move that image to DOCA 3.6 LTS and record the pins in `docs/bom.md`.
3. Wait for the attach call (hardware vDPA, or a written contract change). Then run that one path and file the contract artifacts: guest `virtio_net`, host attach config, Arm representor in OVS-DOCA, mid-run flow dump, negative control.
4. Rewrite `2026-09-28-datapath-comparison.md` from sender totals and take the banner off.
5. One ordered 1a procedure in the deployment guide, taken from commands you actually ran.

Not in this push: another attach matrix, a root-cause hunt on the emulation retransmits, a second BlueField, Phase 1b, or a NVIDIA bug filing.

— Josh

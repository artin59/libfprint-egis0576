# EgisTec EH576 Fingerprint Reader on Ubuntu 24.04

As of 2026-12-08

## Summary

The fingerprint reader works on Ubuntu: enroll, verify, and fingerprint login for the login screen, `sudo` and screen unlock, with the password still available as a fallback. It uses the community `egis0576` libfprint driver (v0.5.1), built locally as an Ubuntu TOD module with the vendor matcher and a local patch that requires 3 matching frames per press.

The stock driver setup was unsafe on this laptop: its default matcher accepted the right thumb as the enrolled right index finger 5 times out of 6. The installed build accepted the enrolled finger 8 of 8 times through fprintd. It rejected the thumb 12 of 13 times with the 3-frame patch. The one acceptance is most likely a test-timing artefact (see Test results).

## Hardware and software

| Item | Value |
| --- | --- |
| Laptop | Lenovo IdeaPad Flex 5 14ALC7 (AMD), dual-boot with Windows |
| OS | Ubuntu 24.04.5 LTS (noble) |
| Sensor | EgisTec EH576, USB ID `1c7a:0576`, firmware `bcdDevice` 15.72 |
| Sensor interface | Vendor-specific USB class; bulk OUT 0x01, bulk IN 0x82, interrupt IN 0x83 and 0x84 |
| Image | 70 × 57 px, match-on-host (the laptop does the matching, not the sensor) |
| fprintd | 1.94.3 (Ubuntu package) |
| libfprint | 1.94.7+tod1 (Ubuntu package, unchanged) |
| Driver | `libfprint-2-tod1-egis0576` 0.5.1+confirm3~24.04, built locally |

## Why it did not work before

Three separate problems stood between the sensor and a working login.

1. **No upstream driver.** Ubuntu's libfprint lists `1c7a:0576` under "Known unsupported devices", so fprintd reported "No devices available". There is no vendor Linux driver. The community has reverse-engineered the USB protocol: Animeshz (EH575), Pengu601 (EH576), tsteppy, then PHILIPPDEV5396's fork.
2. **The default matcher cannot tell fingers apart on this unit.** The community driver ships a clean-room "gabor" matcher by default. It measures ridge flow and spacing, not identity. Here the thumb scored 5,154–5,592 against an accept threshold of 5,000, and the enrolled finger scored 5,727–6,238. The ranges are too close to separate.
3. **The generic source install picks the unsafe matcher.** The project's `install.sh` builds a whole libfprint into `/usr/local` with the gabor matcher. Ubuntu's linker searches `/usr/local/lib` before `/lib/x86_64-linux-gnu`, so fprintd does load it, and wrong fingers get accepted. The project's Ubuntu TOD package (used here) builds the vendor matcher instead.

What failed in the earlier attempt was never captured, so its cause is unknown. Point 3 explains only false accepts, not a reader that does nothing.

The sensor's bring-up was never the problem. Init, exposure calibration (`dc_c 0x1f`) and frame capture all worked on the first try.

## What was installed

One Debian package was added. Nothing from Ubuntu was replaced, so `apt upgrade` keeps working.

```mermaid
flowchart TD
    pam["PAM: login screen, sudo, screen unlock"]
    fprintd["fprintd 1.94.3 (Ubuntu package)"]
    lib["libfprint 1.94.7+tod1 (Ubuntu package, unchanged)"]
    mod["<b>libfprint-tod-egis0576.so</b> (built locally)<br/>egis0576 driver v0.5.1 with the vendor matcher<br/>local patch: 3 matching frames per press"]
    sensor["EgisTec EH576 sensor (USB 1c7a:0576)"]
    pam --> fprintd --> lib
    lib -- "loaded from libfprint-2/tod-1/" --> mod
    mod -- "plaintext USB bulk commands" --> sensor
    classDef added stroke:#1a73e8,stroke-width:3px
    class mod added
```

Only the highlighted module is new. Everything above it is Ubuntu's own packages, unchanged.

fprintd and PAM talk to Ubuntu's own libfprint. That libfprint loads the driver as a plug-in module and passes the sensor to it.

### Build choices

- **Vendor matcher** (`-Degis0576_matcher=vendor`, the Ubuntu package's default). It is Egis' own feature extractor and matcher, translated from the Windows driver. The project's own provenance notes call it a legal grey area and say it is not suitable for upstream.
- **3-frame confirmation (local patch).** Upstream accepts a press when 2 consecutive frames clear the threshold. This build needs 3 in a row, each byte-different from the last. That adds about 35 ms per unlock. The change is the constant `EGIS0576_CONFIRM_FRAMES` and the chain logic in `match_result()` in `driver/egis0576.c`.
```mermaid
flowchart TD
    f["Capture frame"] --> s{"Score ≥ 5,000?"}
    s -- no --> r["Restart the chain"] --> lift{"Finger lifted?"}
    s -- yes --> d{"Differs from the previous frame<br/>and confirmed on the raw image?"}
    d -- no --> r
    d -- yes --> c["Chain + 1"] --> n{"Chain = 3?"}
    n -- yes --> ok(["MATCH"])
    n -- no --> lift
    lift -- no --> f
    lift -- yes --> no(["NO MATCH"])
```

- **Enrollment left at 12 presses.** The translated vendor engine may hold fixed-size buffers for exactly 12, so raising it risked memory corruption.

### Files on disk

| Path | What it is |
| --- | --- |
| `/usr/lib/x86_64-linux-gnu/libfprint-2/tod-1/libfprint-tod-egis0576.so` | The driver module |
| `/usr/lib/systemd/system-sleep/50-egis0576-fp-resume.sh` | Stops fprintd before suspend and re-enumerates the sensor after resume |
| `/usr/libexec/egis0576-fp-wait` | Holds fprintd's start while the sensor re-enumerates (gives up after 15 s) |
| `/usr/lib/systemd/system/fprintd.service.d/10-egis0576-resume-wait.conf` | Hooks that wait into fprintd |
| `/etc/pam.d/common-auth` | `pam_fprintd.so` line added by `pam-auth-update --enable fprintd` |
| `/var/lib/fprint/` | Enrolled prints (root-only) |
| `~/fprint-egis/` | Sources, the built `.deb`, build logs and test scripts |

### Working folder layout

| Path under `~/fprint-egis/` | Contents |
| --- | --- |
| `fork/` | PHILIPPDEV5396/libfprint-egis0576, with the local patch (this repo) |
| `tsteppy/` | tsteppy/egistec-eh576-libfprint, for reference |
| `libfprint/` | libfprint 1.94.100 with the driver, used for local testing |
| `deb/` | The built package `libfprint-2-tod1-egis0576_0.5.1+confirm3~24.04_amd64.deb` |
| `test-gabor/`, `test-vendor/` | Logs from the matcher comparison |
| `*.sh` | Setup, install, upgrade and test scripts |

## Test results

With the vendor matcher, the thumb never scored above 0 where scores were visible. The only thumb acceptance came with no pause to switch fingers. The gabor matcher accepted the thumb in 5 of 6 clean attempts. All tests ran on 2026-12-08, one person, enrolled finger = right index, wrong finger = right thumb.

| # | Build | Run through | Enrolled finger accepted | Thumb rejected | Scores and notes |
| --- | --- | --- | --- | --- | --- |
| 6 | Vendor + 3-frame | Installed fprintd | not tested | **8 / 8** | 10 s pause to switch fingers before the first press |
| 5 | Vendor + 3-frame | Installed fprintd | 5 / 5 | 4 / 5 | The accepted thumb attempt came straight after the last index press, with no switch pause |
| 4 | Vendor, 2-frame | Installed fprintd | 3 / 3 | 3 / 3 | First run through the real system service |
| 3 | Vendor, 2-frame | Local build | 6 / 6 | 6 / 6 | Index best 6,842–8,447; thumb 0 on every frame |
| 2 | Gabor (default) | Local build | 6 / 6 | **1 / 6** | Index best 5,727–6,238; thumb 5,154–5,592; threshold 5,000 |
| 1 | Gabor (default) | Local build | not counted | not counted | Test-script error: one held press matched 7 times |

Accept rule: a score of at least 5,000 on consecutive frames (2 upstream, 3 in this build). fprintd does not log scores, so rounds 4–6 record only match or no match.

Each verify attempt ran as its own process, so each one needed a fresh press. A desktop notification told the tester which finger to press and when.

## Daily use

The enrolled finger is the right index. Press and hold it for about a second, and lift fully between attempts. A press refused during enrollment with "not centered" means it overlapped an earlier press: shift the finger a little and press again.

| Task | Command |
| --- | --- |
| List enrolled fingers | `fprintd-list $USER` |
| Enroll another finger (12 presses) | `fprintd-enroll -f left-index-finger` |
| Test a finger | `fprintd-verify -f right-index-finger` |
| Delete all your prints | `fprintd-delete $USER` |
| Turn fingerprint login off (password only) | `sudo pam-auth-update --disable fprintd` |
| Turn fingerprint login back on | `sudo pam-auth-update --enable fprintd` |
| Restart the fingerprint service | `sudo systemctl restart fprintd` |

Finger names fprintd accepts: `left-thumb`, `left-index-finger`, `left-middle-finger`, `left-ring-finger`, `left-little-finger`, and the same with `right-`.

At the login screen, sudo or unlock you get one attempt and 10 seconds (`max-tries=1 timeout=10` in `/etc/pam.d/common-auth`). If either runs out, the password prompt appears.

## Rebuild, upgrade and uninstall

The package was installed from a file, not from a repository, so `apt upgrade` never updates it. An Ubuntu update to libfprint should not break it: the module loads through libfprint's stable TOD interface.

### Rebuild the package

Rebuild after changing the driver source, or after moving to a new Ubuntu release (`resolute` = 26.04).

1. Bump the version so apt sees an upgrade:
   `cd ~/fprint-egis/fork/packaging/ubuntu-tod && DEBFULLNAME="local build" DEBEMAIL="local@localhost" dch -v 0.5.1+confirm4 "What changed"`
2. Build: `OUTDIR=~/fprint-egis/deb ./build-series.sh noble`
3. Install: `sudo apt install ~/fprint-egis/deb/libfprint-2-tod1-egis0576_<version>~24.04_amd64.deb && sudo systemctl restart fprintd`
4. Test with `fprintd-verify -f right-index-finger`, using both the right finger and a wrong one.

Build dependencies (already installed): `devscripts debhelper meson pkg-config libfprint-2-tod-dev libfprint-2-dev libgusb-dev libglib2.0-dev`.

### Change the strictness

Edit `EGIS0576_CONFIRM_FRAMES` near the top of `driver/egis0576.c` (upstream: 2, now: 3), then rebuild as above. Existing prints keep working, because the template format does not change.

### Change the matcher

Do not switch to `gabor` or `cleanroom` on this laptop: gabor accepted the thumb 5 times out of 6. A matcher change makes every existing print invalid. Run `fprintd-delete $USER` and enroll again.

### Moving to a newer upstream release

The local changes live on branch `ubuntu-24.04-flex5` of [artin59/libfprint-egis0576](https://github.com/artin59/libfprint-egis0576), a fork of PHILIPPDEV5396's repo (remote `origin` = upstream, `fork` = your copy). To take a new upstream release: `git -C ~/fprint-egis/fork fetch origin && git -C ~/fprint-egis/fork rebase origin/main`, resolve any conflict, then `git -C ~/fprint-egis/fork push --force-with-lease fork ubuntu-24.04-flex5`. Rebuild as above. Check the release notes for a template-format change, which means enrolling again.

### Uninstall

`sudo pam-auth-update --disable fprintd && sudo apt remove libfprint-2-tod1-egis0576 && sudo systemctl restart fprintd`

This restores the original state: Ubuntu's libfprint is untouched, and the sensor goes back to "No devices available". Delete `~/fprint-egis/` too if the sources are no longer needed.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `fprintd-list` says "No devices available" | Package removed, or fprintd still running the old code | `dpkg -l libfprint-2-tod1-egis0576`; reinstall if missing; `sudo systemctl restart fprintd` |
| Verify fails for every finger after an upgrade | Template format or matcher changed | `fprintd-delete $USER`, then enroll again |
| "Device was already claimed" | A stale claim, usually after suspend | `sudo systemctl restart fprintd`; check that `/usr/lib/systemd/system-sleep/50-egis0576-fp-resume.sh` exists |
| No fingerprint prompt after resume | Sensor still re-enumerating | Wait a few seconds; the wait helper gives up after 15 s |
| Real finger often rejected | Dry or wet finger, quick taps, or a thin enrollment | Hold for a full second; enroll the same finger again with more varied placement; or set `EGIS0576_CONFIRM_FRAMES` back to 2 |
| Windows cannot start the sensor (Device Manager Code 10) | The TLS mode of driver builds before v0.4.0. This build never uses it | Shut down fully and power off for a few seconds; do not install releases before v0.4.0 |
| Enrollment keeps saying "not centered" | The press overlaps an earlier one | Shift the finger to cover a different part of the pad |

### Getting a debug log

`sudo systemctl stop fprintd; sudo G_MESSAGES_DEBUG=all /usr/libexec/fprintd -t 2>&1 | tee ~/fprint-debug.log`

Run `fprintd-verify` in a second terminal. Lines tagged `libfprint-egis0576` show the score of each frame and why a press was accepted or refused. Press Ctrl+C when done, then `sudo systemctl start fprintd`.

## Security limitations

Treat fingerprint login here as a convenience, not as protection on a par with the password. The reasons:

- **Small test.** 16 thumb attempts and 8 index attempts on the installed builds, from one person. That cannot estimate a false-accept rate. The project's own README reports 1.1 % false accepts at 6.9 % false rejects on another unit.
- **No other people tested.** Every "wrong finger" was the owner's own thumb. A different person's finger was never tried, and neither was a fake fingerprint (a print lifted from glass, a mould). The sensor has no liveness detection.
- **Matching runs on the laptop.** The sensor only sends images. Here the template sits in `/var/lib/fprint/` (root-only), and the matcher is reverse-engineered code compiled with relaxed safety flags.
- **One unexplained accept.** Round 5's single thumb acceptance is most likely the index finger pressed before switching, but this cannot be proven: fprintd does not log scores.
- **Third-party code.** The driver comes from a community project, not from Egis, Lenovo or Ubuntu. The vendor matcher's legal status is unclear, according to the project's own notes.

### Untested

- Login at the GDM login screen after a reboot
- Unlocking after suspend and resume (the package includes the project's fix)
- Long-term reliability over days and weeks
- Windows still working with the sensor after Linux has used it (the project reports this build leaves the sensor in a state Windows accepts)

## Sources and credits

- [PHILIPPDEV5396/libfprint-egis0576](https://github.com/PHILIPPDEV5396/libfprint-egis0576): the driver used, v0.5.1. Its README has the accuracy figures and the tested-platforms list, and `PROVENANCE.md` covers the licensing.
- [Release v0.5.1](https://github.com/PHILIPPDEV5396/libfprint-egis0576/releases/tag/v0.5.1): async I/O, suspend handling, matcher defaults.
- [tsteppy/egistec-eh576-libfprint](https://github.com/tsteppy/egistec-eh576-libfprint): the original working EH576 driver, building on Pengu601's EH576 and Animeshz's EH575 reverse-engineering.
- [libfprint](https://gitlab.freedesktop.org/libfprint/libfprint): upstream library, 1.94.100 used for local testing.
- [Linux fingerprint driver hub](https://fprint.jedbillyb.com/): lists the EH576 as in progress upstream (merge request !571, not merged as of this writing).
- Ubuntu TOD packaging in the driver repo (`packaging/ubuntu-tod/`), contributed by irvingpop.

# Handoff: make this project safe to share `../iso_cache/`

Written 2026-12-11 from the sibling project, `../windows-auto-build-pipeline/`, against this repository at
commit `555020f`. **Nothing in this repository has been changed except for adding this file.**

**Revised 2026-12-11 after a design review.** The review raised five further findings (R1 to R5 below). All five
were confirmed by running this repository's code. The first version of this document included a stage 1 patch.
**That patch is withdrawn: do not apply it from the git history.** It left R1, R3, R4 and R5 open and made R2 worse.

## Summary

- `build.sh` and `build-windows11.sh` treat `../iso_cache/` as "keep only the latest" and delete older media
  after a download. The sibling pins exact versions in the same directory.
- This has caused one real failure. On 2026-09-05 a run of `build.sh` fetched virtio-win 0.1.302 and deleted the
  0.1.285 ISO that the sibling needs. Its default builds would have failed for all four of its OSes.
- **The sibling is already protected.** It now reads its media from `iso_cache/pinned/`, which no code here
  touches. This work is not urgent for it.
- **It is still worth doing for this project.** Most importantly, the Server 2022 checksum pin is not enforced on
  cached media (R1). The same code can also block Server 2022 builds, change drivers between builds without
  asking, and report success for a file that does not exist.
- This document gives requirements, a suggested design and a test script. **It does not include a patch, and the
  suggested design has not been implemented or tested.**

## The rule both projects need

1. `iso_cache/pinned/` belongs to `windows-auto-build-pipeline`. Never write, rename or delete there.
2. Never delete or overwrite shared media as a side effect of a build. Once published, a filename keeps its contents.
3. Never edit an ISO in place. Download to a temporary file and rename it, as the code does today.
4. Leave cached media world-readable (0644).
5. An ISO is usable only when its `.sha256` and `.meta` are complete. Never report success before that.
6. Anything that writes to the cache takes the lock described in stage 1. Locks only protect programs that use them.

Rule 3 matters more now. Three files in `pinned/` (Server 2022, Server 2025, Windows 11) are **hard links** to
the top-level files. Deleting or replacing the top-level name is harmless to the link. Editing the contents, or
changing owner or mode, affects both names.

The sibling's build scripts only read this cache, from fixed paths, so rules 5 and 6 need no change there. Files are
added to `pinned/` by hand.

## What the current code does

Observed by running this repository's own functions against throwaway files, with a fake `curl` that reports
every product as changed. A test script is in the appendix.

| Media | When upstream changes | Deletes the old file? |
|---|---|---|
| virtio-win | Downloads the new release and uses it at once | **Yes** (`build.sh:341`). This is what happened on 2026-09-05 |
| Windows 11 | Downloads the new ISO and uses it at once | **Yes** (`build-windows11.sh:97`) |
| Server 2022 | Downloads about 5 GB, fails the pinned checksum, stops | No, but see finding 1 |
| Server 2025 | Nothing: with `iso_checksum = "none"`, upstream is never contacted | Only if a sidecar is missing, which forces a new download (`build.sh:165`) |

None of these scenarios altered anything in `pinned/`.

On 2026-12-11 all three Windows links still served the cached ETags and virtio-win stable was still 0.1.302, so
nothing is about to trigger.

## Findings

### 1. A Server 2022 republish would block every build

If Microsoft changes the file behind the link, the ETag differs, so `check_windows_iso_cache` calls the cache
stale. `download_windows_iso` then fetches about 5 GB, finds it does not match the checksum in `locals.pkr.hcl`,
and exits. The good cached ISO is still there, but every later run repeats the download and the failure.

Refusing the new file is right. Not falling back to a cached file that *does* match the pin is the fault.

**Connected to existing plans:** `ENGINEERING_GUIDE.md` suggests pinning the Server 2025 checksum. That is a good
idea, but it also turns on this ETag check, so **Server 2025 would gain the same fault**. Fix this first.

### 2. VirtIO drivers change without a decision

Any run of `build.sh` after a virtio-win release uses the new drivers immediately, so two builds of the same
commit can differ. That conflicts with the reproducibility goal in `CLAUDE.md`. `VIRTIO_ISO_PATH` is the only
way to hold a version today. `build-windows11.sh:118` uses the highest version it finds at the top level.

### 3. A failed `mv` is reported as success

The download functions run inside `$(...)`, where bash turns off `set -e`. They delete the old file before moving
the new one into place. With `mv` forced to fail, the old ISO was gone, the new one did not exist, and the
function still wrote sidecars, logged success and returned the path. An interruption between `rm` and `mv` also
leaves the cache without that ISO.

### 4. Downloads end up readable only by their owner

`mktemp` creates files as 0600 and `mv` keeps that mode. If the owner then changes, the user running the build can
no longer read the file. `virtio-win-0.1.302.iso` was found like that: mode 0600, owned by `libvirt-qemu`. The
likely cause is libvirt taking ownership when a VM had the ISO attached, but that was not confirmed. Its mode is
now 0644. `derived/2025-noprompt.iso` is still 0600 but owned by the normal user, so it works today.

### 5. Server 2025 fails on a fresh cache

Nothing creates `iso_cache/derived/`. When it is missing, `mktemp` in `build_noprompt_iso` fails and the run ends
with the misleading message "xorriso failed to rebuild the _noprompt Server 2025 ISO". It works on the current
host only because the directory exists. Confirmed with stand-ins for `7z` and `xorriso`.

### 6. Selection relies on there being only one file

The Windows lookups use `find ... | head -n1`, which returns files in no particular order. Deleting old versions
is what makes that safe today. **So the deletion cannot simply be removed: selection has to change with it.**

## Findings from the design review

### R1. The checksum pin is not enforced on cached media (high)

`locals.pkr.hcl` is checked only after a fresh download. For a cached ISO, `build.sh:365` takes the checksum from the
local `.sha256` sidecar and passes it to Packer, which overrides the pin. An ISO that is not the approved one, with a
sidecar that matches itself, is accepted.

Confirmed for Server 2022 with a matching ETag and with the network down. With a pin added for Server 2025, the
no-prompt ISO was also derived from an unapproved stock ISO. Packer cannot catch that case, because it only sees the
derived file.

The cached Server 2022 ISO **does** match its pin today, so this is a gap in protection, not a live fault.

### R2. File date is the wrong way to choose pinned media (medium)

The withdrawn patch picked the newest file. With an older approved ISO and a newer unapproved one, it chose the
unapproved one and Packer accepted it. The current `head -n1` picks one arbitrarily. Dates also change when files
are copied or restored.

### R3. Same filename, new contents: the old ISO is overwritten (medium)

Downloads are stored under the vendor's filename. The Server 2022 name has no build number
(`SERVER_EVAL_x64FRE_en-us.iso`), so a republished ISO could well reuse it. `mv` then replaces the old file,
which breaks rule 2 even without any `rm`. Confirmed with the Windows 11 code, both as it is now and with the
withdrawn patch. An existing file that the current user cannot read is replaced in the same way, without a warning.

The sibling's hard link in `pinned/` survives this, also confirmed. **This project is the one that loses its earlier
ISO.**

Required handling when the target name already exists:

| Existing file | Action |
|---|---|
| None | Publish the verified download |
| Same checksum | Keep the existing file; repair its sidecars if needed |
| Different checksum | Keep both, under distinct names |
| Cannot be verified, for example unreadable | Stop and report it. Never overwrite |

"Different checksum" could also be rejected outright. Keeping both is suggested because unpinned media can then still be
updated. The existing file's checksum must come from its contents, not its sidecar. A checksum suffix is enough; a full
content-addressed cache is not needed at this stage.

### R4. The derived Server 2025 ISO has the same weaknesses (medium)

Confirmed in `build_noprompt_iso` and `check_noprompt_iso_cache`:

| Case | Result |
|---|---|
| New derived ISO | Mode 0600 |
| Final `mv` fails | The script reports success for a missing file. Packer would reject it |
| `.sha256` missing | Counted as a cache hit, then the script stops on an `awk` error, on every run until someone repairs it |
| `.sha256` cannot be written | The build function reports success; the script then stops on an `awk` error |
| The stock ISO changes | The fixed name `2025-noprompt.iso` means the earlier derived ISO is overwritten |

### R5. An ISO and its sidecars are not published as a set (medium)

| Failure after the download | Result |
|---|---|
| `.meta` cannot be written | Reported as success, and Packer accepts the ISO |
| Checksum calculation fails | Reported as success with an empty checksum. Packer rejects Windows media; **nothing checks virtio-win** |
| `.sha256` cannot be written | The script stops later, on an unrelated `awk` error |

The cause is the one in finding 3: `set -e` is off inside `$(...)`. `shopt -s inherit_errexit` is not enough, because
bash also ignores `set -e` in anything called from an `if` condition, as the cache checks are. Each critical step
needs its own check.

## Recommended work

### Stage 1: make the cache trustworthy

**Requirements**

| # | Requirement | Covers |
|---|---|---|
| 1 | When a pin exists, it decides. The same rule applies whether the ETag matches, has changed or is missing, the network is down, or several ISOs are cached | R1, 1 |
| 2 | Packer receives the **pin** for a stock ISO, never the sidecar's value | R1 |
| 3 | The stock Server 2025 ISO is verified by hashing its contents before anything is derived from it | R1 |
| 4 | Pinned media is never chosen by file date | R2, 6 |
| 5 | If the approved ISO cannot be found or downloaded, stop and say so. Never substitute another | R1, R2 |
| 6 | Nothing published is deleted or overwritten | Shared cache, R3 |
| 7 | One shared publish function handles every download **and** the derived ISO | R4, R5 |
| 8 | Every critical step is checked: `mktemp`, download, checksum, `chmod`, both sidecars, the final move | 3, R5 |
| 9 | A cache hit requires the ISO, a well-formed `.sha256` and a complete `.meta` | R4, R5 |
| 10 | New files are 0644, and `derived/` is created when needed | 4, 5 |

**Choosing an ISO**

1. A file named explicitly by the caller (`WIN_ISO_PATH` or `VIRTIO_ISO_PATH`, as today).
2. If there is a pin: use sidecars to find likely matches, then hash the file to confirm. If none matches, hash the
   remaining candidates before downloading, since a sidecar can be missing or wrong.
3. If still not found: download, and publish only if the contents match the pin.
4. Otherwise stop with a clear error.

With a pin in place, a cached build needs no network. Hashing one of these ISOs should take seconds, not minutes.

For media with no pin (Server 2025 and Windows 11 today), match the recorded ETag where upstream is checked, and
otherwise use the newest complete file. Describe that in a comment as temporary until stage 2.

**Publishing an ISO**

1. Take the lock, then look in the cache again, because another run may have just finished.
2. Download or build into a temporary file in the same directory, and calculate its checksum.
3. If the target name already exists, follow the table in R3. When the contents differ, add part of the new file's
   checksum to its name, for example `2022-SERVER_EVAL_x64FRE_en-us-3e4fa6d8507b.iso`.
4. Write both sidecars to temporary files and move them into place.
5. **Move the ISO into place last.** The lookups search for `*.iso`, so an interruption before this step leaves
   nothing that can be mistaken for usable media.

This gives a consistent set without a transaction system. Because published files never change, programs that only
read need no lock. Writers should use `flock` on a file in the cache directory.

**Derived ISO:** use the same function, and prefer the name `2025-noprompt-<start of source checksum>.iso`. The review
was content to leave the naming to stage 2. Doing it here is simpler, because requirement 6 already rules out
reusing one fixed name. Keep accepting the existing `2025-noprompt.iso` when its recorded source matches, to avoid a
7.6 GB rebuild.

**Cost:** disk space, because old versions stay until a person removes them. `pinned/` is not a cleanup candidate.

### Stage 2: choose versions on purpose (needs a design decision)

Stage 1 does not fix finding 2. If virtio-win's stable link ever moved back to a lower version, the current check
would also download it again on every run. Recommended approach:

- **Pin the virtio-win version** next to the other pins in `locals.pkr.hcl`, with its SHA-256, and download that
  release from its versioned URL rather than through the `stable-virtio` link:
  `https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.302-1/virtio-win-0.1.302.iso`
- **Pin the Server 2025 and Windows 11 checksums** the same way. The values are in each `.sha256` sidecar. The
  Server 2025 pin can go in as soon as stage 1 is done.
- **Make updating a deliberate step.** A normal build uses the pins and at most prints a notice that something
  newer exists. A person changes the pin, builds, tests and commits.

Pinned versions also let a build run offline once the cache is filled.

### Stage 3: documentation

- `ISO_CACHE_INVENTORY.md` lists the Windows 11 ISO as belonging to the sibling and not used here, but
  `build-windows11.sh` downloads, uses and can delete it. It also does not mention `pinned/`.
- The comments in `build.sh` near lines 286 and 322 say no checksum is published for the virtio-win ISO. There is
  one: the matching RPM's header lists the SHA-256 of the ISO inside it. For 0.1.302 it equals the cached file's:
  `303f7ae40dad495d6ae474fdc571df58958a4dbc5c37a522d80f9a203867949d`.
- The inventory says Microsoft's links keep moving to newer builds. Windows 11 did not behave that way: link
  2334167 still serves 25H2, while 26H2 was released under a new link, 2382600. **An unchanged ETag therefore does
  not prove that media is current.**
- `ENGINEERING_GUIDE.md`, "ISO currency, not just presence", describes the automatic re-download and needs to
  match whatever is decided.

To see what is out of date, the sibling has a read-only command that covers all of this media:
`windows-pipeline check-iso-cache`, run from its checkout.

## Decisions to make

| Question | Recommendation |
|---|---|
| Accept the stage 1 requirements? | Yes. Finish them before pinning the Server 2025 checksum |
| Should a pinned build still report that upstream has changed? | Optional. Keep it as a notice that can never change which ISO is used. The sibling's `check-iso-cache` already reports it |
| Pin virtio-win, or keep following the latest? | Pin it |
| Which virtio-win version? | Confirm which one this project's successful builds used. 0.1.302 arrived on 2026-09-05, the day the Server 2025 builds were confirmed, but it was not checked which release they used |
| Move this project to its own cache directory? | Not needed if the rule above is followed. It would store about 20 GB twice |
| Who removes old media? | A person, by hand, after checking both projects' pins |

## How to verify

1. Run the test script below before and after the work. It runs the real cache functions **and the code that calls
   them**, then repeats Packer's checksum comparison. It needs no network and never touches the real cache.

   | Scenario | Today | Required |
   |---|---|---|
   | Vendor changes the file, new filename | Old ISO deleted | Old ISO kept |
   | Server 2022 approved and cached, vendor has moved on | Stops after a 5 GB download | Uses the approved ISO, 0 downloads |
   | `derived/` missing | Stops | Works |
   | R1: unapproved ISO cached, same ETag or network down | Used, and Packer accepts it | Never used. Downloads the approved ISO or stops |
   | R1: the same for a pinned Server 2025 | Derives from it | Never derives from it |
   | R2: approved and unapproved ISOs both cached | Arbitrary | Always the approved one |
   | R3: same filename, new contents | Old ISO overwritten | Both kept |
   | R3: existing file cannot be read | Overwritten | Stops and reports it; file untouched |
   | R4: derived ISO cases | See the R4 table | 0644; failures stop with a clear error; a missing sidecar is repaired or rebuilt; both derived ISOs kept |
   | R5: checksum or sidecar failure | Often reported as success | Stops with a clear error |

   The script finds the code by the markers `profile_field() {`, `WIN11_STABLE_URL=` and `SERVICES_YAML_PATH=`. If the
   functions move to a shared file, source that file between those markers or adjust the script.

2. Add cases for what does not exist yet: the approved ISO with a wrong or missing sidecar, an interrupted publish, and
   two runs at once (one download, both succeed).
3. Keep `shellcheck -S warning build.sh build-windows11.sh` clean, as it is now.
4. Run one real build each for Server 2022 and Server 2025. Windows 11 is blocked here for other reasons
   (`WINDOWS11_UNATTENDED.md`), so the script is the only check for `build-windows11.sh`.
5. Confirm that `ls -li ../iso_cache/pinned/` is the same before and after.

## Appendix: test script

From the root of this repository:

```bash
sed -n '/^```bash findings$/,/^```$/p' HANDOFF_ISO_CACHE_SAFETY.md | sed '1d;$d' > /tmp/findings.sh
bash /tmp/findings.sh .
```

```bash findings
#!/usr/bin/env bash
# Runs build.sh / build-windows11.sh's real cache functions AND the code that calls them,
# against throwaway files, fake pins and a fake upstream. Usage: bash findings.sh <repo-dir>
# Needs no network and writes only inside its own temp directory.
set -uo pipefail
REPO="$(realpath "${1:?repo dir}")"; T="$(mktemp -d)"; trap 'rm -rf "$T"' EXIT
C="$T/cache"; mkdir -p "$T/bin" "$T/packer"
sed -n '/^profile_field() {/,/^SERVICES_YAML_PATH=/p' "$REPO/build.sh" | sed '$d' > "$T/server.sh"
sed -n '/^WIN11_STABLE_URL=/,/^SERVICES_YAML_PATH=/p' "$REPO/build-windows11.sh" | sed '$d' > "$T/win11.sh"
cat > "$T/bin/curl" <<'EOF'
#!/usr/bin/env bash
# UP_ETAG empty = network down. A download returns UP_BODY, offered under the name UP_NAME.
out=""; prev=""; for a in "$@"; do [[ "$prev" == -o ]] && out="$a"; prev="$a"; done
[[ -n "$UP_ETAG" ]] || exit 6
if [[ -n "$out" ]]; then echo "$UP_BODY" > "$out"; echo GET >> "$CURL_LOG"; exit; fi
if [[ "$*" == *fedora* ]]; then printf 'Location: http://x/virtio-win-%s.iso\r\n' "$UP_VIRTIO"
else printf 'ETag: "%s"\r\nContent-Disposition: attachment; filename=%s\r\n' "$UP_ETAG" "$UP_NAME"; fi
EOF
cat > "$T/bin/7z" <<'EOF'
#!/usr/bin/env bash
for a in "$@"; do [[ "$a" == -o* ]] && o="${a#-o}"; done
mkdir -p "$o/efi/microsoft/boot" "$o/boot"; : > "$o/boot/etfsboot.com"
for f in efisys.bin efisys_noprompt.bin cdboot.efi cdboot_noprompt.efi; do : > "$o/efi/microsoft/boot/$f"; done
EOF
cat > "$T/bin/xorriso" <<'EOF'
#!/usr/bin/env bash
while [[ "$1" != -o ]]; do shift; done; echo "derived $RANDOM" > "$2"
EOF
chmod +x "$T"/bin/*
sum() { echo "$1" | sha256sum | cut -d' ' -f1; }
put() { # path, contents, etag, [contents the sidecar describes]
  echo "$2" > "$1"; echo "$(sum "${4:-$2}")  $(basename "$1")" > "$1.sha256"
  printf 'etag=%s\nresolved_name=%s\n' "$3" "$(basename "$1")" > "$1.meta"; }
reset() { # pin for 2022, pin for 2025
  rm -rf "$C"; mkdir -p "$C/derived"; export CURL_LOG="$T/log"; : > "$CURL_LOG"
  export UP_ETAG=E1 UP_NAME=up.iso UP_BODY=upstream UP_VIRTIO=0.1.302
  put "$C/virtio-win-0.1.302.iso" virtio x
  printf '"2022" = {\n iso_url = "http://ms/2022"\n iso_checksum = "%s"\n}\n"2025" = {\n iso_url = "http://ms/2025"\n iso_checksum = "%s"\n}\n' "$1" "$2" > "$T/packer/locals.pkr.hcl"; }
go() { # functions file, windows version, [override]: run it, then do what Packer does
  ( set -euo pipefail; PATH="$T/bin:$PATH"; PACKER_DIR="$T/packer"; REPO_ROOT="$REPO"; ISO_CACHE_DIR="$C"; WINDOWS_VERSION="$2"
    unset WIN_ISO_PATH WIN_ISO_CHECKSUM VIRTIO_ISO_PATH
    fail() { echo "ERROR: $*" >&2; exit 1; }; log() { :; }
    eval "${3:-}"; source "$T/$1"
    p="${WIN11_ISO_PATH:-${WIN_ISO_PATH:-}}"; s="${WIN11_ISO_CHECKSUM:-${WIN_ISO_CHECKSUM:-}}"
    [[ -f "$p" ]] && got="sha256:$(sha256sum "$p" | cut -d' ' -f1)" || got="no such file"
    [[ "$s" == "$got" ]] && v=accepts || v=REJECTS
    echo "script: success | uses: $(basename "$p") ($(cat "$p" 2>/dev/null)) | Packer $v it"
  ) 2>&1 | sed "s#$C/##g; s#$T/##g" | cut -c1-170 | sed 's/^/    /'; echo "    downloads: $(wc -l < "$CURL_LOG")"; }
A="sha256:$(sum approved)"

echo "BASELINE: vendor changes the file, new filename. Is the old ISO kept?"
echo "  Windows 11"; reset "$A" none; put "$C/win11ent-x.iso" old E1; UP_ETAG=E2; go win11.sh -; echo "    files: $(cd "$C" && echo win11ent*.iso)"
echo "  virtio-win"; reset "$A" none; put "$C/2022-x.iso" approved E1; UP_VIRTIO=0.1.999; go server.sh 2022; echo "    files: $(cd "$C" && echo virtio*.iso) | newest mode: $(stat -c %a "$C/virtio-win-0.1.999.iso")"
echo "  Server 2022, approved ISO cached, vendor has moved on"; reset "$A" none; put "$C/2022-x.iso" approved E1; UP_ETAG=E2; go server.sh 2022
echo "  Server 2025, derived/ does not exist"; reset "$A" none; put "$C/2025-x.iso" stock E1; rmdir "$C/derived"; go server.sh 2025
echo "FINDING 1: 2022 pin is 'approved'; the cache holds 'other' with its own valid sidecar"
for case in "same ETag:E1" "network down:" "changed ETag:E2"; do
  reset "$A" none; put "$C/2022-x.iso" other E1; UP_ETAG="${case#*:}"; echo "  ${case%%:*}"; go server.sh 2022; done
echo "  2025 with a pin set, same ETag (stock ISO is then used to derive)"
reset "$A" "$A"; put "$C/2025-x.iso" other E1; go server.sh 2025
echo "FINDING 2: approved ISO (older) and another ISO (newer) both cached, same ETag"
reset "$A" none; put "$C/2022-b.iso" other E1; put "$C/2022-a.iso" approved E1; touch -d 2026-09-05 "$C/2022-a.iso"; touch -d 2026-12-11 "$C/2022-b.iso"; go server.sh 2022
echo "FINDING 3: new contents published under the same filename"
reset "$A" none; put "$C/win11ent-x.iso" old E1; mkdir "$C/pinned"; ln "$C/win11ent-x.iso" "$C/pinned/"; UP_ETAG=E2 UP_NAME=x.iso; go win11.sh -
echo "    files: $(cd "$C" && echo win11ent*.iso) | hard link in pinned/ holds: $(cat "$C/pinned/win11ent-x.iso")"
echo "  the existing file cannot be read"
reset "$A" none; put "$C/win11ent-x.iso" old E1; chmod 000 "$C/win11ent-x.iso"; UP_ETAG=E2 UP_NAME=x.iso; go win11.sh -
echo "    existing file: $([[ -r "$C/win11ent-x.iso" ]] && echo replaced || echo untouched)"
echo "FINDING 4: derived Server 2025 ISO"
D25='reset "$A" none; put "$C/2025-x.iso" stock E1'
eval "$D25"; echo "  mode of a new derived ISO"; go server.sh 2025; echo "    mode: $(stat -c %a "$C"/derived/*.iso)"
echo "  checksum sidecar missing"; rm "$C"/derived/*.sha256; go server.sh 2025
echo "  final mv fails"; eval "$D25"; go server.sh 2025 'mv() { return 1; }'
echo "  sidecar write fails"; eval "$D25"; mkdir "$C/derived/2025-noprompt.iso.sha256"; go server.sh 2025
echo "  stock ISO changes: is the earlier derived ISO kept?"; eval "$D25"; go server.sh 2025; put "$C/2025-x.iso" stock2 E1; go server.sh 2025; echo "    derived files: $(cd "$C/derived" && ls ./*.iso | wc -l)"
echo "FINDING 5: publication of the ISO and its sidecars"
echo "  Windows 11, .meta cannot be written"; reset "$A" none; mkdir "$C/win11ent-up.iso.meta"; go win11.sh -
echo "  Windows 11, checksum computation fails"; reset "$A" none; go win11.sh - 'sha256sum() { return 1; }'
echo "  Windows 11, .sha256 cannot be written"; reset "$A" none; mkdir "$C/win11ent-up.iso.sha256"; go win11.sh -
```

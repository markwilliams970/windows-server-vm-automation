# Handoff: make this project safe to share `../iso_cache/`

Written 2026-12-11 from the sibling project, `../windows-auto-build-pipeline/`, against this repository at
commit `555020f`. **Nothing in this repository has been changed except for adding this file.**

## Summary

- `build.sh` and `build-windows11.sh` treat `../iso_cache/` as "keep only the latest" and delete older media
  after a download. The sibling pins exact versions in the same directory.
- This has caused one real failure. On 2026-09-05 a run of `build.sh` fetched virtio-win 0.1.302 and deleted the
  0.1.285 ISO that the sibling needs. Its default builds would have failed for all four of its OSes.
- **The sibling is already protected.** It now reads its media from `iso_cache/pinned/`, which no code here
  touches. This work is not urgent for it.
- **It is still worth doing for this project.** The same code can block Server 2022 builds, changes drivers
  between builds without asking, and can report success for a file that does not exist.
- A small patch for the first stage is below. It was tested on scratch copies with a fake upstream. **No real
  build has been run with it.**

## The rule both projects need

1. `iso_cache/pinned/` belongs to `windows-auto-build-pipeline`. Never write, rename or delete there.
2. Never delete or overwrite shared media as a side effect of a build.
3. Never edit an ISO in place. Download to a temporary file and rename it, as the code does today.
4. Leave cached media world-readable (0644).

Rule 3 matters more now. Three files in `pinned/` (Server 2022, Server 2025, Windows 11) are **hard links** to
the top-level files. Deleting or replacing the top-level name is harmless to the link. Editing the contents, or
changing owner or mode, affects both names.

## What the current code does

Observed by running this repository's own functions against throwaway files, with a fake `curl` that reports
every product as changed. The harness is in the appendix.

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

## Recommended work

### Stage 1: stop the damage (small, patch ready)

| Change | Finding |
|---|---|
| Remove the three `rm -f` lines, so old versions are kept | Shared cache |
| Choose the most recently downloaded Windows ISO explicitly | 6 |
| Use the cached Windows ISO, with a notice, when it matches the pinned checksum | 1 |
| Set 0644, then move into place, and stop if either fails | 3, 4 |
| Create `derived/` | 5 |

The only new cost is disk space, because old versions now stay until a person removes them. `pinned/` is not a
cleanup candidate.

To leave for stage 2: if virtio-win's stable link ever moved *back* to a lower version, the check would still
pick the highest cached one and download again on every run.

### Stage 2: choose versions on purpose (needs a design decision)

Stage 1 does not fix finding 2. Recommended approach:

- **Pin the virtio-win version** next to the other pins in `locals.pkr.hcl`, with its SHA-256, and download that
  release from its versioned URL rather than through the `stable-virtio` link:
  `https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.302-1/virtio-win-0.1.302.iso`
- **Pin the Server 2025 and Windows 11 checksums** the same way. The values are in each `.sha256` sidecar.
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
| Apply stage 1 as written? | Yes. It is small, and it comes before pinning the Server 2025 checksum |
| Pin virtio-win, or keep following the latest? | Pin it |
| Which virtio-win version? | Confirm which one this project's successful builds used. 0.1.302 arrived on 2026-09-05, the day the Server 2025 builds were confirmed, but it was not checked which release they used |
| Move this project to its own cache directory? | Not needed if the rule above is followed. It would store about 20 GB twice |
| Who removes old media? | A person, by hand, after checking both projects' pins |

## How to verify

1. Run the harness before and after the patch. It needs no network and never touches the real cache.

   | Scenario | Before | After stage 1 |
   |---|---|---|
   | Server 2022 changed | Error after 1 download | Uses the cached ISO, 0 downloads |
   | Server 2025 changed | Uses the cached ISO | Same |
   | Server 2025, sidecar missing | Old ISO deleted, new one 0600 | Old ISO kept, new one 0644 and used |
   | virtio-win changed | Old ISO deleted, new one 0600 | Old ISO kept, new one 0644 and used |
   | Windows 11 changed | Old ISO deleted, new one 0600 | Old ISO kept, new one 0644 and used |
   | Final `mv` fails | Reports success for a missing file | Stops with an error, old ISO kept |

2. `shellcheck -S warning build.sh build-windows11.sh` is clean both before and after.
3. Run one real build each for Server 2022 and Server 2025. **This has not been done.** Windows 11 is blocked here
   for other reasons (`WINDOWS11_UNATTENDED.md`), so the harness is the only check for that script.
4. Confirm that `ls -li ../iso_cache/pinned/` is the same before and after.

## Appendix A: stage 1 patch

Save both appendices as files, from the root of this repository:

```bash
sed -n '/^```diff$/,/^```$/p' HANDOFF_ISO_CACHE_SAFETY.md | sed '1d;$d' > /tmp/stage1.patch
sed -n '/^```bash harness$/,/^```$/p' HANDOFF_ISO_CACHE_SAFETY.md | sed '1d;$d' > /tmp/harness.sh

bash /tmp/harness.sh .                  # current behaviour
git apply --check /tmp/stage1.patch     # then without --check to apply it
bash /tmp/harness.sh .                  # patched behaviour
```

```diff
--- a/build.sh
+++ b/build.sh
@@ -97,7 +97,7 @@
   local version="$1" cache_dir="$2"
   local cached_iso cached_sum_file cached_meta pinned_checksum fwlink_url headers remote_etag recorded_etag
 
-  cached_iso="$(find "${cache_dir}" -maxdepth 1 -name "${version}-*.iso" 2>/dev/null | head -n1)"
+  cached_iso="$(find "${cache_dir}" -maxdepth 1 -name "${version}-*.iso" -printf '%T@ %p\n' 2>/dev/null | sort -n | tail -n1 | cut -d' ' -f2-)"
   [[ -n "${cached_iso}" ]] || return 1
 
   cached_sum_file="${cached_iso}.sha256"
@@ -131,6 +131,12 @@
     return 0
   fi
 
+  if [[ "$(awk '{print $1}' "${cached_sum_file}")" == "${pinned_checksum}" ]]; then
+    log "NOTICE: Microsoft now publishes a different Windows ${version} ISO. Using the cached one, which matches the checksum pinned in locals.pkr.hcl"
+    echo "${cached_iso}"
+    return 0
+  fi
+
   log "Published Windows ${version} ISO has changed since it was cached (ETag differs) — cache is stale"
   return 1
 }
@@ -162,8 +168,8 @@
     fail "Downloaded Windows ${version} ISO checksum (${actual_sum}) does not match the pinned checksum in locals.pkr.hcl (${pinned_checksum}). Refusing to use a file that doesn't match the known-good value — if Microsoft has legitimately republished this ISO, verify independently and update locals.pkr.hcl's iso_checksum before retrying."
   fi
 
-  rm -f "${cache_dir}/${version}"-*.iso "${cache_dir}/${version}"-*.iso.sha256 "${cache_dir}/${version}"-*.iso.meta
-  mv "${tmp}" "${dest}"
+  # Keep superseded media: this directory is shared, and other versions may be pinned.
+  chmod 0644 "${tmp}" && mv -f "${tmp}" "${dest}" || { rm -f "${tmp}"; fail "Could not move the download into place at ${dest}"; }
   echo "${actual_sum}  $(basename "${dest}")" > "${dest}.sha256"
   {
     echo "source_url=${fwlink_url}"
@@ -338,8 +344,8 @@
   curl -fL --max-time 1800 -o "${tmp}" "${VIRTIO_STABLE_URL}" || { rm -f "${tmp}"; fail "Failed to download virtio-win ISO from ${VIRTIO_STABLE_URL}"; }
 
   actual_sum="$(sha256sum "${tmp}" | awk '{print $1}')"
-  rm -f "${cache_dir}"/virtio-win-*.iso "${cache_dir}"/virtio-win-*.iso.sha256 "${cache_dir}"/virtio-win-*.iso.meta
-  mv "${tmp}" "${dest}"
+  # Keep superseded media: this directory is shared, and other versions may be pinned.
+  chmod 0644 "${tmp}" && mv -f "${tmp}" "${dest}" || { rm -f "${tmp}"; fail "Could not move the download into place at ${dest}"; }
   echo "${actual_sum}  $(basename "${dest}")" > "${dest}.sha256"
   {
     echo "source_url=${VIRTIO_STABLE_URL}"
@@ -366,6 +372,7 @@
 
   if [[ "${WINDOWS_VERSION}" == "2025" ]]; then
     NOPROMPT_CACHE_DIR="${ISO_CACHE_DIR}/${NOPROMPT_CACHE_DIR_NAME}"
+    mkdir -p "${NOPROMPT_CACHE_DIR}"
     STOCK_ISO_CHECKSUM="${WIN_ISO_CHECKSUM#sha256:}"
     log "Windows Server 2025: preparing _noprompt-patched install media (Finding 15)"
     if ! NOPROMPT_ISO_PATH="$(check_noprompt_iso_cache "${STOCK_ISO_CHECKSUM}" "${NOPROMPT_CACHE_DIR}")"; then
--- a/build-windows11.sh
+++ b/build-windows11.sh
@@ -45,7 +45,7 @@
   local cache_dir="$1"
   local cached_iso cached_sum_file cached_meta headers remote_etag recorded_etag
 
-  cached_iso="$(find "${cache_dir}" -maxdepth 1 -name "win11ent-*.iso" 2>/dev/null | head -n1)"
+  cached_iso="$(find "${cache_dir}" -maxdepth 1 -name "win11ent-*.iso" -printf '%T@ %p\n' 2>/dev/null | sort -n | tail -n1 | cut -d' ' -f2-)"
   [[ -n "${cached_iso}" ]] || return 1
 
   cached_sum_file="${cached_iso}.sha256"
@@ -94,8 +94,8 @@
   curl -fL --max-time 3600 -o "${tmp}" "${WIN11_STABLE_URL}" || { rm -f "${tmp}"; fail "Failed to download Windows 11 ISO"; }
 
   actual_sum="$(sha256sum "${tmp}" | awk '{print $1}')"
-  rm -f "${cache_dir}"/win11ent-*.iso "${cache_dir}"/win11ent-*.iso.sha256 "${cache_dir}"/win11ent-*.iso.meta
-  mv "${tmp}" "${dest}"
+  # Keep superseded media: this directory is shared, and other versions may be pinned.
+  chmod 0644 "${tmp}" && mv -f "${tmp}" "${dest}" || { rm -f "${tmp}"; fail "Could not move the download into place at ${dest}"; }
   echo "${actual_sum}  $(basename "${dest}")" > "${dest}.sha256"
   {
     echo "source_url=${WIN11_STABLE_URL}"
```

## Appendix B: test harness

```bash harness
#!/usr/bin/env bash
# Runs the repo's real cache functions against throwaway files and a fake curl.
# Usage: bash harness.sh <repo-dir>      Touches nothing outside its own temp directory.
set -uo pipefail
REPO="$(realpath "${1:?repo dir}")"; T="$(mktemp -d)"; trap 'rm -rf "$T"' EXIT; C="$T/cache"; mkdir "$T/bin"
sed -n '/^profile_field() {/,/^# WIN_ISO_PATH\/WIN_ISO_CHECKSUM, if/p' "$REPO/build.sh" > "$T/server.sh"
sed -n '/^WIN11_STABLE_URL=/,/^log "Checking Windows 11/p' "$REPO/build-windows11.sh" | sed '$d' > "$T/win11.sh"
cat > "$T/bin/curl" <<'EOF'
#!/usr/bin/env bash
# Fake upstream on which every product has just changed.
url="${*: -1}"; out=""; prev=""
for a in "$@"; do [[ "$prev" == -o ]] && out="$a"; prev="$a"; done
if [[ -z "$out" ]]; then
  [[ "$url" == *fedora* ]] && printf 'Location: http://x/virtio-win-0.1.999.iso\r\n' \
    || printf 'ETag: "NEW"\r\nContent-Disposition: attachment; filename=99999.NEW.iso\r\n'
else echo GET >> "$CURL_LOG"; echo "new bytes" > "$out"; fi
EOF
chmod +x "$T/bin/curl"; export CURL_LOG="$T/log"
PIN2022="$(grep -oE 'sha256:[0-9a-f]{64}' "$REPO/packer/locals.pkr.hcl" | head -n1 | cut -d: -f2)"
scenario() { # name, functions file, command, optional setup
  rm -rf "$C"; mkdir -p "$C/pinned"; : > "$CURL_LOG"
  for f in 2019-x.iso 2022-x.iso 2025-x.iso virtio-win-0.1.302.iso win11ent-x.iso; do
    echo "old $f" > "$C/$f"; ln "$C/$f" "$C/pinned/$f"
    (cd "$C" && sha256sum "$f" > "$f.sha256"); printf 'etag=OLD\nresolved_name=%s\n' "$f" > "$C/$f.meta"
  done
  echo "$PIN2022  2022-x.iso" > "$C/2022-x.iso.sha256"   # as if it were the real pinned ISO
  eval "${4:-}"
  echo "## $1"
  ( set -euo pipefail; PATH="$T/bin:$PATH"; PACKER_DIR="$REPO/packer"
    fail() { echo "ERROR: $*" >&2; exit 1; }; log() { :; }
    source "$T/$2"; eval "$3" ) 2>&1 | sed "s#$C/##g" | cut -c1-110
  echo "   downloads=$(wc -l < "$CURL_LOG") pinned=$(ls "$C/pinned" | wc -l)/5 top: $(cd "$C" && stat -c '%n(%a)' ./*.iso | sed 's#^\./##' | tr '\n' ' ')"
}
S22='p=$(check_windows_iso_cache 2022 "$C") || p=$(download_windows_iso 2022 "$C") && echo "uses $p"'
S25="${S22//2022/2025}"
scenario "Server 2022 changed upstream" server.sh "$S22"
scenario "Server 2025 changed upstream" server.sh "$S25"
scenario "Server 2025, sidecar missing" server.sh "$S25" 'rm "$C/2025-x.iso.meta"'
scenario "virtio-win changed upstream"  server.sh 'p=$(check_virtio_iso_cache "$C") || p=$(download_virtio_iso "$C") && echo "uses $p"'
scenario "Windows 11 changed upstream"  win11.sh  'p=$(check_win11_iso_cache "$C") || p=$(download_win11_iso "$C") && echo "uses $p"'
scenario "virtio-win, final mv fails"   server.sh 'mv() { return 1; }; p=$(download_virtio_iso "$C") && { echo "reports success: $p"; [[ -f "$p" ]] || echo "but that file does not exist"; }'
```

# NIU 2.2.0b1 status

Updated 2026-12-08.

- Upstream is `marcelwestrahome/home-assistant-niu-component`. The personal
  fork is `Fitosoft/home-assistant-niu-component`.
- Stable NIU is 2.1.10. Beta candidate `543ba5f` is on the fork branch
  `release/2.2.0b1`. It includes PRs #80 (NIU simulator), #81 (vehicle
  selection and migration) and #86 (last-trip camera).
- All 49 unit tests passed on `543ba5f` in Cloud. Earlier local Podman tests
  covered parts of #81. The user ran a build matching #86 at `041570a` with
  their NIU e-moped and reported correct last-trip images and sensor values.
  The combined candidate still needs the final review and upgrade test.
- Next test is 2.1.10 to 2.2.0b1 on Home Assistant 2026.12.1 with the NIU
  simulator. Use the existing Compose setup and pin
  `HA_IMAGE=ghcr.io/home-assistant/home-assistant:2026.12.1`. Use a separate
  local Podman configuration volume. Cloud currently lacks Podman and access
  to its Docker daemon failed. See the candidate branch's `podman/README.md`.
- Once the isolated upgrade passes, arrange the production trial with the
  user and verify a fresh backup first. The battery is removed for winter.
  Registry changes can be checked if the integration can still load, but
  fresh SOC and trip images may have to wait for the vehicle to report again.
- Planned discussion title is “Test NIU 2.2.0b1 in Home Assistant”. Use
  Marketplace wording from HA 2026.11 onward. The official integration
  documentation places the opt-in on the repository device page under
  Settings > Devices & services > Marketplace. Enable the Pre-release
  entity and then turn on the switch. Verify the NIU installation path in
  the test environment. See https://www.home-assistant.io/integrations/marketplace/.
- Prepare a B1 English release, discussion and invitations for review. Include
  everyone recently active in relevant issues and PRs, including those who can
  test when their vehicles return to service. Track missing independent
  review and live telemetry. Keep a forward-fix path for beta reports and
  explain that a full backup restore is the recovery option if needed.
  Publication requires the user's approval.

## Windows Podman upgrade test on 2026-12-08

- HA 2026.12.1, Podman 6.1.0, podman-compose 1.6.0, rootless WSL machine.
  The user verified 2.2.0b1 in the running container's NIU manifest.
- Compared before and after reports for one simulated dual-battery vehicle.
  Only the timestamps changed. All 27 sensor entities and the camera kept
  their entity IDs, states and device assignment. The config entry and
  device IDs also matched. The HA template reports visible entity and device
  identity, rather than the registry unique IDs.
- The camera dialog displayed a black screen and stayed at “Connecting”
  on both versions. On 2.2.0b1, a fresh request to the HA camera proxy returned
  HTTP 200, image/png and 68 bytes, consistent with the simulator's 1-by-1 PNG.
  The simulated still-image endpoint works. The camera dialog remains open
  for investigation. Next test the second vehicle, reload and restart.
- The second simulated vehicle also returned HTTP 200, image/png and 68 bytes
  from its HA still-image endpoint. Its camera dialog also stayed at “Connecting”.
- A direct Podman restart of the HA container failed on a stopped dependency.
  Repeat the restart test with Compose down and up using the same project and
  named volume. Reload and restart registry comparisons are still pending.
- Completed the two-vehicle reload and Compose restart test on 2.2.0b1.
  Prepare exited successfully. HA and the NIU simulator were running.
  All 56 reported entity IDs, states and device assignments matched across
  all three snapshots. Both config entries and device IDs remained distinct.
  Battery A stayed at 78% for vehicle one and 54% for vehicle two.
  The camera dialog observation remains open.

## Candidate update after review

The fork release branch now points to fd891da. Review found that the camera
reader indexed data[0] before its helper could handle a nested data.items list.
A regression test failed with None, then passed after the fix. All 50 unit
tests and the simulator self-test passed. The Windows Podman migration,
reload, restart and still-image checks above apply to 543ba5f. Repeat the
camera smoke test with fd891da before the production backup and trial.
The dialog observation and independent review remain open.
- Both fd891da still-image requests passed (HTTP 200, image/png, 68 bytes).
  The user-facing dialog still shows Connecting. Hold the production trial
  until normal dialog use is verified. The mock PNG decodes to one opaque
  black pixel. Compare the stream part headers and bytes with a visible
  fixture before attributing the symptom to the integration or frontend.

## Windows camera dialog check, 2026-12-09

On the fd891da lab candidate (HA 2026.12.1), the embedded browser showed
Live with the original black pixel on vehicle two. Replaced only the lab
fixture with a static 480 x 240 PNG route at the same URL. Rebuilt the mock
and restarted Compose with the existing volume. Opening Last Track Camera
from each device page showed the blue route and green Live indicator,
including the first device-page check after restart. No integration change.
Next compare the same visible fixture in the Chrome or Edge session that
previously stayed on Connecting. The cause of that difference is still open.

Chrome comparison: on the same second device page the user saw the colored
PNG in the preview, but the normal dialog stayed black on Connecting. The
embedded browser showed Live there. HA 2026.12.1 sends the first static
frame twice and suppresses further identical frames. The earlier capture of
two parts therefore matches the server implementation. Next compare the
same route encoded as JPEG at the same mock URL in the affected browser.

JPEG comparison: the user still saw Connecting in Chrome Incognito. A
separate authenticated request to the same camera returned HTTP 200 and
two multipart frames, each labeled image/jpeg with 9414 bytes and a JPEG
signature. The still endpoint also returned HTTP 200 and valid JPEG bytes.
This capture was after the browser attempt and does not verify the MIME
type of the first frame after a cold start or what Chrome actually read.
Next inspect the affected browser request for response headers and bytes.

Chrome Incognito DevTools showed both the camera image request and its
service-worker fetch pending at 0.0 kB. The installed frontend worker routes
camera_proxy_stream through fetch(request) after checking credentials. Its
handler does not read the response body. The timing phase and whether
response headers arrived in this browser remain unknown. Compare the same
request with a verified service-worker bypass and inspect the Timing tab.

Chrome's Timing tab shows Connection start / Stalled for the worker fetch,
with no request-sent or response phase shown. At one sampling point the
Chrome process had seven established loopback connections to port 8123.
Both localhost and 127.0.0.1 returned HTTP 200 over HTTP/1.1 and connected
to the same loopback address. Connection reuse or contention is plausible,
but the socket count alone cannot identify the cause. Next test the camera
in the affected Chrome over 127.0.0.1 as a separate origin.

Chrome Incognito also stayed on Connecting over 127.0.0.1 and over the
Windows WLAN address via a temporary TCP relay. Removed the relay and
verified loopback HA still responds. Added a built-in Local File camera
in the lab using the same JPEG to compare the native camera dialog in Chrome.

The built-in Local File camera also showed a black dialog and Connecting
in Chrome Incognito on 127.0.0.1. This reproduces the symptom without the
NIU camera implementation. The embedded browser previously showed both NIU
camera images and Live. The underlying browser/HA stream issue remains open.
No NIU change is justified by this symptom alone. A production trial remains
a separate decision and requires a verified backup before any upgrade.

The user also observed Connecting in the existing production NIU camera
dialog. The existing production setup showed the correct real trip image in
the device-page preview, as the lab did with its test image. This verifies
the visible preview. A fresh production image fetch and the production stream
response were not measured. The built-in Local File comparison shows that the
same dialog symptom can occur independently of the NIU integration.

## Production trial authorization, 2026-12-09

The user recorded the installed versions, entity migration report, dashboard
SOC and camera preview, and confirmed the external S3 backup and key.
The user approved the production trial of fd891da. Installation and
post-upgrade verification are pending. Publication requires separate approval.

## Production migration result, 2026-12-09

The user installed the fd891da package on production, confirmed manifest
version 2.2.0b1 and restarted HA. Compared the before and after reports:
all 25 sensors and the camera retained their entity IDs, states and device
assignment. The config entry and device ID matched. Only the recorded
version, timestamp and whitespace changed. The user confirmed the existing
dashboard and last-trip preview still worked. Fresh vehicle telemetry and
a new trip image remain untested while the vehicle is stored for winter.
The production migration check passed. Public release and posts await
separate approval.

## Release authorization, 2026-12-09

The user approved publishing fd891da as upstream pre-release 2.2.0b1 and
posting comments after publication. The cloud GitHub integration returned
HTTP 403 on release creation. No beta release or tag was found afterwards.
Discussions are disabled upstream. The prepared release body includes the
approved Marketplace instructions directly. Use an authorized upstream login
for publication, verify the tag and stable channel, then post invitations.

## Publication and outreach, 2026-12-09

The user confirmed the upstream pre-release is public at
https://github.com/marcelwestrahome/home-assistant-niu-component/releases/tag/2.2.0b1.
Its tag points to fd891da and the latest stable release remains 2.1.10.
Cloud attempts to post the approved comments on #82 and #86 both received
HTTP 403. Use the authorized local login and check for duplicates first.
The Marketplace installation test and wider invitations are pending.

## Marketplace upgrade on Windows

HA 2026.12.1, isolated project niu-marketplace-beta on loopback port 8125,
with a new volume and no prepare service. Added the upstream repository
by link after connecting GitHub in Marketplace. Installed 2.1.10 from its
repository page and verified the manifest. Used a separate simulator and
changed only the two NIU base URLs after the download, before setup.
Saved the pre-update registry and a copy of the test configuration.

With prereleases excluded, the repository showed installed 2.1.10 and no
update. Repository menu > Include pre-releases > Include offered 2.2.0b1.
Update opened a dialog showing the GitHub release notes inline and a
direct link before installation. The existing release also describes
the route via the prerelease entity. The repository menu is the tested route.
Installed via that dialog, verified 2.2.0b1 in UI and manifest, reapplied
the two simulator URLs to the new download, and restarted the container.
All 28 entity IDs retained their device and config-entry links, including
sensor.niu_e_scooter_niu_scooter_mock_niu_one_batterychargea and
camera.niu_e_scooter_mock_niu_one_last_track_camera.
Battery A showed 78 percent and the camera dialog showed Live in the embedded
browser. No new live-vehicle test was performed.

Confirmed existing personal invitations:
- https://github.com/marcelwestrahome/home-assistant-niu-component/issues/82#issuecomment-7536636509
- https://github.com/marcelwestrahome/home-assistant-niu-component/pull/86#issuecomment-7536637275

Discussions are disabled. After user approval, the wider invitation and
tested Marketplace instructions were published in the central feedback issue:
https://github.com/marcelwestrahome/home-assistant-niu-component/issues/93.
It mentions dathosim, marcelwestrahome, robbinonline, scapman and syssi.
The existing personal invitations above were kept separate.
An approved follow-up invited Daniel120475, ionni73, guilhem, doneltremp,
cristoforocervino and alexruperez without repeating earlier mentions:
https://github.com/marcelwestrahome/home-assistant-niu-component/issues/93#issuecomment-7536970507.

## Follow-up after outreach

GitHub still lists 2.1.10 as stable and 2.2.0b1 as a prerelease at
fd891da084313a0a46257d6dc890926c2f0212e2. In #93, ionni73 reported a
successful login, Daniel120475 reported success without naming a test step,
and cristoforocervino reported that it looked good and attached a screenshot.
These reports do not establish the version and full test scope for each
setup. Fresh production telemetry and a new trip image remain unverified.

The follow-up asks beta testers to check fresh sensor values and the
preview of a new trip, and welcomes reports from accounts with two vehicles:
https://github.com/marcelwestrahome/home-assistant-niu-component/issues/93#issuecomment-7963925142

TPMS remains separate. PR #94 is open without assignment or review request.
The author reports both endpoints worked on an NQiX 500 with TYQ-31 sensors.
Comparison with the NIU app remains unchecked in the PR checklist.

## NIU 2.2.0b2 API regression follow-up, 2026-12-29

- Production files identify 2.2.0b1 at fd891da; Marketplace reported 2.1.10,
  so the installed-version display is not reliable for this installation.
- Issues #98 and #99 concern the v5 API changes and missing battery data.
  PR #98 by override80 is included in the fork-only 2.2.0b2 candidate at
  97f987a8f66d93c772af1df51d329b609a57590b. Keep the original contribution
  and coordinate upstream integration instead of duplicating the PR.
- The candidate changes the battery and overall tally requests, maps the
  v5 battery fields to the existing layout, and returns None for empty
  battery strings. Sensor definitions and entity/device IDs are unchanged.
- Five regression tests were run RED then GREEN; all 55 unit tests passed
  locally. GitHub Unit tests, hassfest and HACS checks passed on 97f987a.
  Positive external reports concern the API patch, not necessarily this
  exact candidate.
- Assistant and user code reviews found no blocker. Live API behavior,
  actual battery grade and single-battery telemetry remain to be checked.
- The agreed test approach is direct production testing after backup rather
  than setting up Podman on the current Windows computer: Podman/Docker CLI
  was not found and mocks cannot validate the real NIU API. The earlier
  b1 migration test is not a b2 smoke test.
- The user confirmed the local full HA backup is complete. External backup
  upload was still in progress at the last report. Before installation,
  keep a separate copy of the current NIU component; prefer a targeted
  rollback or forward fix and reserve full restore for an emergency.
- Production installation and verification of b2 are still pending. No
  upstream merge, public comment, or upstream release is approved by
  this status entry. The fork pre-release already exists; further
  publication requires explicit approval.
- The user approved using GitHub-generated release notes, including
  contributor credit and the appropriate previous (pre-)release baseline.

## NIU 2.2.0b2 production smoke test, 2026-12-30

- Installed commit 97f987a8f66d93c772af1df51d329b609a57590b
  on Home Assistant OS from the personal fork.
- Verified installed files against the Git checkout.
- Full HA backup and separate component backup available.
- HA configuration check and restart successful.
- Battery charge and total mileage restored and confirmed
  as plausible by the vehicle user.
- Five consecutive successful coordinator updates,
  averaging 1.12 seconds, without logged errors.
- Live last-track thumbnail retrieval successful.
- Production smoke test passed.
- BatteryGrade, TimesCharged, Distance and RidingTime
  remain open for further real-vehicle testing.
- Keep debug logging enabled until the next driving test.
- Upstream publication requires separate approval.

## NIU 2.2.0b2 upstream publication, 2026-12-30

- Published the approved pre-release in the upstream repository:
  https://github.com/marcelwestrahome/home-assistant-niu-component/releases/tag/2.2.0b2
- Verified the release tag and upstream branch `release/2.2.0b2` point to
  `97f987a8f66d93c772af1df51d329b609a57590b`.
- Verified that 2.1.10 remains the latest stable release and upstream
  master is unchanged. No PR was merged.
- Published the approved beta-testing announcement in #93:
  https://github.com/marcelwestrahome/home-assistant-niu-component/issues/93#issuecomment-8204398392

The user installed official 2.2.0b2 through Marketplace and reports that it continues to work as before. #98 and #99 test comments were published and verified. ROADMAP.md contains the approved development and recovered historical plans. The next step is to seek timely independent review and prepare upstream integration, then publish stable 2.2.0 subject to approval and absence of relevant regressions.

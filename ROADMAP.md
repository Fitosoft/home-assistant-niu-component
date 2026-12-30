# NIU integration roadmap

## 2.2.0 stabilization
- Keep 2.2.0 focused on #80, #81, #86 and #98. Validate single/dual-battery and multi-vehicle scenarios; investigate remaining missing values. Integrate the tested fixes into upstream master before stable publication. Keep the beta feedback issue #93 open until stable release.
- Prioritize #92 next: expose last vehicle report as a timestamp; validate online-state semantics separately. Avoid claiming stale cloud data is live.

## Usability and Home Assistant standards
- Replace the initial sensor picker with sensible default-enabled and default-disabled entities. Consider an optional camera choice. Allow users to enable new entities later in Home Assistant. Preserve existing choices on upgrade.
- Use clear model-neutral entity names, without redundant NIU or generic scooter prefixes; preserve unique IDs, existing entity IDs, device identity and automations.
- Add translations, starting with #95; coordinate #96 and #97 rather than duplicating contributor work.
- Review entity classes and types: device_tracker for position where appropriate, binary sensors for read-only boolean states, switches only for actual supported controls; diagnostic categories for debugging and technical data. Preserve backwards compatibility through explicit migration where necessary.
- Review battery compartment handling (#88, #97), charging (#87), TPMS (#71, #94), and endpoint reliability (#90, #91, #100) separately. Use strict TDD and real-vehicle testing where practical.

## Collaboration and maintenance
- Invite active contributors to collaborate on focused changes and independent reviews without pressure. No commitment to formal roles or access changes.
- Prefer focused issues and PRs; link related work. Close confirmed issues with a reason; follow up on stale reports before closing. Merge or explicitly supersede PRs rather than closing unmerged fixes silently.
- New betas may precede the stable release. Avoid feature creep; larger usability improvements belong in a separate release cycle.

## Workflow
- Check whether authenticated GitHub CLI or direct connector actions can complete GitHub operations reliably and faster than browser automation. Use the browser when the direct route is unavailable; verify all writes and preserve existing approval requirements.

## Recovered earlier plans (reconciled on 2026-12-30)
- Camera diagnosis: done (#59 closed; #78 merged; #86 in beta). Native HA Local File camera reproduced the Chrome detail-view symptom. Keep privacy-safe debug of fetch success, size, MIME and image format; do not treat Chrome alone as an NIU release blocker.
- Authentication/config flow (fix/config-flow-auth-errors): #57 closed and #79 merged; typed exceptions now distinguish authentication, connection and unexpected responses. Revisit UI login wording, email versus phone login (#100), special characters and the reported 20-character password limit (unverified NIU restriction); verify rather than impose it. Also review invalid legacy vehicle-index handling and session recovery (#56/#75).
- Multi-vehicle identity (fix/device-registry-identifiers): #81 in beta, #82 open. Preserve the legacy zero-based index as a migration compatibility input, not a required new setup field; stable vehicle identifiers and registry migration must preserve existing devices and automations. Check API semantics of centreCtrlBatt, HDOP, Isconnected and legacy ScooterConnected before renaming. Keep API keys unchanged, use has_entity_name and translation_key, English and German translations, and the vehicle nickname as device name only. Check Location/device_tracker and binary sensors for IsCharging and IsLocked.
- Privacy-safe HA diagnostics (feat/diagnostics): include last update time/success, active data groups, error class, HTTP status, token expiry (not token), vehicle count and track URL presence only. Redact credentials, identifiers, location and private telemetry. TPMS #71/#94 remains separate from stabilization.
- Temporary zeros and partial responses (fix/preserve-valid-sensor-data): #64 closed and #76 merged; review partial endpoint errors (#90) and formal success with incomplete or zero-filled responses. Do not discard valid 0 or false states; obtain anonymized fixtures or long-term logs. Track freshness (#92).
- Dual battery (fix/dual-battery-entities, only if a defect is confirmed): #58 closed; existing A/B support, #88/#97 overlap and #98/#100 changes require single/dual-battery fixtures and real N-GT or equivalent testing. Check whether third-slot support is needed before implementing it.
- CI (test/run-unit-tests-in-ci): current Python 3.12 CI exists and 55 tests passed. Earlier 24-test milestone and lack of CI are historical. Recheck isolated test execution and requests stub ordering; evaluate multiple supported Python versions and tests using real HA classes where useful.
- PR strategy: keep stacked changes focused; rebase dependent branches after their base lands or submit against the correct dependency, avoiding duplicate changes. #75–#79 were merged; #80/#81/#86/#98 are included in beta but remain open against master. Preserve contributor authorship and review history. Test the session refresh path over 24–48 hours when needed; a short smoke test is insufficient.
- #92: review historical HA data from the period when the NQiX 150 battery was removed. Distinguish recorder history from raw cloud timestamps; do not claim raw historical data is available without evidence.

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

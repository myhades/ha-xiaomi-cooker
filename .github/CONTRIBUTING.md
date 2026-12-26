# Commits and releases

Use a short English imperative subject in the form `type: description` or `type(scope): description`. Keep each commit focused. The release notes preserve the full subject, including the prefix.

| Commit example | Release section |
| --- | --- |
| `feat: add scheduled cooking` | New |
| `fix(cmc301): refresh temperature during cooking` | Fixes |
| `ci: update Home Assistant test matrix` | Maintenance |

Other types such as docs, test, build and refactor also appear under Maintenance. Merge commits and the matching version bump are omitted. Squash titles should follow the same convention.

1. Preview with Actions → Release. Enter a newer stable version without the v prefix and leave publish unchecked. Review the job summary. Locally, fetch tags and run `python .github/scripts/release_notes.py v0.6.0 0.6.1` with the appropriate versions.
2. Update the integration manifest on main through the usual review process. Use the exact subject `build: bump integration version to 0.6.1` with the chosen version.
3. Run Release on main with publish checked. It reruns both HA test environments, checks the manifest, refuses an existing tag and verifies main still points at the tested commit. The release title is the tag, for example `v0.6.1`.

Notes cover non-merge commits since the latest published release in chronological order within each section. Empty sections are omitted. A higher minimum HA version adds a requirement notice. The last line links to the full GitHub comparison.

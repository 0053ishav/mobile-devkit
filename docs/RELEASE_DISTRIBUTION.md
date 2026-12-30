# Release and distribution

## 1. Initial distribution

- Publish source on GitHub.
- Provide Windows installer through GitHub Releases.
- Publish checksums and release notes.
- Sign installer and update artifacts before broad public distribution.
- Document supported Windows and toolchain versions.

## 2. Packaging

Evaluate Tauri's Windows installer options and select one supported format for initial releases. Keep application data and user projects outside installation directories.

## 3. Updates

- Check for updates through a signed update manifest.
- Verify signatures before applying updates.
- Allow user-controlled update timing.
- Preserve database and credentials across updates.
- Provide recovery guidance for failed updates.

## 4. Release channels

- Stable: recommended public release.
- Preview: opt-in early access.
- Nightly: development builds for contributors, clearly marked unstable.

## 5. Versioning

Use semantic versioning for the desktop product. Maintain a changelog with user-visible changes, fixes, breaking changes and known issues.

## 6. Open-source governance

- Publish contribution guide and code of conduct.
- Use issue templates for bugs and feature requests.
- Require tests for core behavior changes.
- Document security reporting privately.
- Track third-party licenses and notices.
- Define maintainers and release approval process.

## 7. Monetization boundaries

Do not make local builds, basic signing or device installation require a subscription. Any future Pro/cloud functionality must be clearly separated and must not weaken local privacy.
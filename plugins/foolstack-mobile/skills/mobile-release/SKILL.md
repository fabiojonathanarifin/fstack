---
name: mobile-release
description: Prepare and verify Expo EAS releases for TestFlight, App Store Connect, and Google Play. Use for mobile release preflight, store build and submission, beta distribution, and rollout checks.
---

# Mobile release

Use [Expo release steps](references/expo-release.md) for commands and [store evidence](references/store-evidence.md) for native privacy, listing assets, and subscription checks. For a repo with an existing Fastlane workflow, inspect its Fastfile and use the verified repo commands for its lanes. The bundled validator expects EAS config.

## Plan the release

1. Identify the app directory, platform, version, and destination. Find the repo's release instructions, EAS config and profiles, CI workflow, and Expo app config. Record the expected store identity from a known-good source such as the store record or last verified release. An expected identifier copied from the current build config cannot detect drift.
2. Separate preflight, build, upload to a named destination, and publication. Run the requested stage and its prerequisites. Before uploading or promoting, identify the exact build and confirm the user's authorization covers the app and destination. For a preflight request, stop with findings and the next command.
3. Run the validator from the Expo app directory when the project has a release target file. If it has none, use [the template](examples/mobile-release.json) to assemble the expected values from existing evidence. Mark any unconfirmed target values as pending.

```bash
bash /path/to/mobile-release/scripts/check_env.sh ios production mobile-release.json
```

Treat a local pass as config evidence. For an app with checked-in native projects, confirm the actual build target and variants there. Check the final artifact and the store's latest accepted build numbers before upload. When an OTA update is requested instead of a binary, confirm that the installed build has Expo Updates, and that its channel and runtime version match. Ship a new binary for native changes. See [Expo Updates](https://docs.expo.dev/eas-update/runtime-versions/).

## Verify the requested stage

- For a beta candidate, identify the exact TestFlight group or Play track before distribution. Smoke-test the installed store build on a device, including one core flow and any auth, purchases, notifications, or migrations changed by the update.
- Before review or rollout, validate store metadata, screenshots, privacy disclosures, and access for reviewers. If the app uses RevenueCat, verify the entitlement on the installed build and check downstream state if the app uses webhooks.
- After an authorized upload, verify processing and the destination. After an authorized release, verify the live version and rollout status, then inspect the project's crash and purchase signals.
- Report the build profile, version, build ID if available, destination, and evidence for each completed check. List anything that still needs the store console, a device, or the operator. Keep credentials, raw resolved config, and payment event bodies out of the report.

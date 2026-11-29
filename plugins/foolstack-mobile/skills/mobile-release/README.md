# mobile-release

Catch a wrong bundle ID before you spend an EAS build on it.

`mobile-release` is an agent skill for shipping Expo apps to TestFlight and Google Play. It checks the resolved build config against a small file you keep in your app repo, then walks through the checks that need the store or an installed build.

## Try it locally

Clone fstack and run the sample with Bash and Node.js 20+. The sample uses saved EAS output and needs no store account.

```bash
git clone https://github.com/fabiojonathanarifin/fstack.git
cd fstack/plugins/foolstack-mobile/skills/mobile-release
EXPO_PUBLIC_API_URL=https://api.example.com bash scripts/check_env.sh ios production \
  examples/mobile-release.json --stdin < examples/eas-config.ios-preview.json
```

```text
FAIL ios.bundleIdentifier differs from the expected identifier.
```

Run it again with `examples/eas-config.ios.json`. The same check passes.

## Use it on your app

Install the skill from the [fstack README](../../../../README.md), or copy this whole `mobile-release` directory into your project's `.agents/skills/` for Codex. Open the Expo app directory and copy [the example config](examples/mobile-release.json) into it as `mobile-release.json`. Replace the example values with the ones you expect to ship. Keep that file in version control with your EAS config.

With your project's EAS CLI on PATH and authenticated, run the check from the app directory.

```bash
bash /path/to/mobile-release/scripts/check_env.sh ios production mobile-release.json
```

Use `android` for Android and replace `production` with the name of your build profile. You can also ask your agent to use `mobile-release`.

> Run the mobile-release preflight for iOS using the production build profile. We're targeting internal TestFlight.

## What the check covers

| In the script | In the release checklist |
| --- | --- |
| iOS bundle ID or Android package against your expected value | Final signed binary, build number, and version in the store |
| Store distribution, simulator and development flags, and explicit APK settings | TestFlight group or Play track, review, and rollout |
| Optional version, EAS project ID, environment, and update channel | Screenshot dimensions, permission strings, and privacy manifests |
| Optional local environment variable presence | RevenueCat entitlement, test purchase, and webhook delivery |

The only required target field is `identifier`. Set `buildVersion` only when you want to compare the local Expo value. Use a string for iOS and a positive integer for Android. EAS remote versioning and native settings can change what ships. `requiredLocalEnv` contains variable names from the shell that runs the check. Keep their values outside the config.

A failing check exits `1`. Invalid inputs or an unavailable EAS config exit `2`. The script prints field names and check results. Build, upload, and publication are separate steps in the [skill](SKILL.md).

## Make it yours

Fork [fstack](https://github.com/fabiojonathanarifin/fstack) or copy the skill into your app repo. Use your own profile names and add the device checks your app needs. Run `node --test scripts/check-env.test.mjs` to check changes to the validator. The [Expo runbook](references/expo-release.md) and [store checklist](references/store-evidence.md) link to the current vendor requirements.

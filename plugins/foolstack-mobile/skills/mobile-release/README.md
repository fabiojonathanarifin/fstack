# mobile-release

Prepare an Expo app for its first App Store or Google Play submission. Use the [first-release checklist](references/first-release.md), the [review readiness checklist](references/review-readiness.md), and the [EAS preflight](SKILL.md) before starting a build.

To try the config check offline from this directory, run this sample with Bash and Node.js 20+.

```bash
EXPO_PUBLIC_API_URL=https://api.example.com bash scripts/check_env.sh ios production \
  examples/mobile-release.json --stdin < examples/eas-config.ios-preview.json
```

The sample reports an unexpected bundle ID. Using `examples/eas-config.ios.json` passes.

For independent installation, see the [standalone mobile-release repository](https://github.com/fabiojonathanarifin/mobile-release).

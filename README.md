# JamsrPay documentation

Run `npx mint@latest dev` locally. Before opening a PR, run `npx mint@latest validate` and `npx mint@latest broken-links`.

The sandbox reference comes from [JamsrPay/sdks](https://github.com/JamsrPay/sdks/blob/a4de86bf90eb8e30c80e1e29213e948d3d70ed09/specs/public.openapi.json). Copy the pinned specification into openapi.json and set the servers array to the sandbox origin from the TypeScript client configuration. Keep all path definitions and schemas unchanged. Review the direct invoice authentication note against the SDK source and verify webhook changes against specs/webhook-events.schema.json.

Use test credentials only. Check the current asset catalog before updating currency examples or icons. The two older example apps use a different API.

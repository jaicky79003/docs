# JamsrPay documentation

Run `npx mint@latest dev` locally. Before opening a PR, run `npx mint@latest validate` and `npx mint@latest broken-links`.

The sandbox reference comes from [JamsrPay/sdks](https://github.com/JamsrPay/sdks/blob/a4de86bf90eb8e30c80e1e29213e948d3d70ed09/specs/public.openapi.json). When refreshing `openapi.json`, preserve the upstream paths, methods, response codes, and component schemas. Set `servers` to the sandbox URL from the TypeScript client configuration.

Reapply the documentation examples and the two SDK-backed header additions. The [invoice client](https://github.com/JamsrPay/sdks/blob/main/packages/typescript/src/resources/invoices.ts) requires `x-api-key` for direct invoice creation, which the upstream operation omits. The [HTTP client](https://github.com/JamsrPay/sdks/blob/main/packages/typescript/src/http.ts) sends `Idempotency-Key` on supported POST requests. Preserve the custom stream and store query examples so generated clients avoid parsing SSE as JSON or omitting `store_id`. Verify webhook changes against `specs/webhook-events.schema.json`.

Use test credentials only. Check the current asset catalog before updating currency examples or icons. The two older example apps use a different API.

# Dependency security verification

## Dependency audit

On 2026-12-26, `npm run audit:dependencies` reported **0 known vulnerabilities** across development and production dependencies. `npm audit signatures` verified the registry signatures of all audited packages. Recheck the lockfile whenever dependencies change.

This sample uses no dependency overrides.

## Reproduce

Use Node.js 24.24.0 and npm 11.21.3. The lockfile records integrity hashes. The project disables install-time lifecycle scripts in `.npmrc`, so run the build explicitly.

```sh
npm ci
npm run verify:scss
npm run lint:scss
npm run build
npm run audit:dependencies
npm audit signatures
```

# Dependency compatibility

- Astro 7.5.1 handles MDX asset propagation upstream. The old 7.3.5 patch has been retired. Keep the real CSS and script regression in [scripts/astro.test.ts](../scripts/astro.test.ts).
- Astro Check 0.9.12 supports TypeScript 5 or 6. Keep TypeScript 6 until its peer range changes.
- The Cloudflare 14 adapter reads the current Wrangler configuration. Version 15 requires a separate deployment configuration migration.
- The temporary `css-what` 8.1.0 override covers three audit advisories inherited through SVGO and css-select. Both request 7.x. Remove the override when both allow a patched release, then run `bun audit` and the full build gate.

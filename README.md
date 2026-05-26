# svelte-check-rs bug: duplicate `PageProps` import

## Bug

When a `+page.svelte` file imports `PageProps` from `./$types` and uses it to type `$props()`, `svelte-check-rs` hoists the import to module scope but also leaves the original in the render function body, creating a duplicate declaration:

```
src/routes/+page.svelte:2:17
Error: Duplicate identifier 'PageProps'. (ts(TS2300))

src/routes/+page.svelte:4:15
Error: Duplicate identifier 'PageProps'. (ts(TS2300))
```

Native `svelte-check` hoists the import and removes the original, avoiding the duplicate.

## Minimal example

```svelte
<script lang="ts">
  import type { PageProps } from "./$types";
  let { data }: PageProps = $props();
</script>
<p>{data.message}</p>
```

## Generated TypeScript (`--emit-ts`)

```ts
// Hoisted by transformer
import type { PageProps } from './$types';

async function __svelte_render() {
  // Original left in place — this is the duplicate
  import type { PageProps } from "./$types";
  let { data }: PageProps = $props();
}
```

The second import should be removed since it was already hoisted.

## Reproduce

```bash
pnpm install
npx svelte-check-rs
```

## Environment

- svelte-check-rs 0.9.16
- Svelte 5 / SvelteKit 2

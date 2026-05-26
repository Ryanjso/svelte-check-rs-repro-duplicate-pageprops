# Repro: Duplicate identifier `PageProps`

## Bug

`svelte-check-rs` produces `Error: Duplicate identifier 'PageProps'` when a
`.svelte` file imports a type from `$types` and uses it in a `$props()`
destructure:

```svelte
<script lang="ts">
  import type { PageProps } from "./$types";
  let { data }: PageProps = $props();
</script>
```

## Root cause

The Svelte-to-TypeScript transformer hoists the `import type { PageProps }`
statement to the top-level module scope (outside the render function) so that
TypeScript can resolve it. However, it also leaves the original import in the
function body. The emitted `.ts` therefore contains two declarations of
`PageProps`, which TypeScript rejects as a duplicate identifier.

## How to observe

1. Install dependencies: `pnpm install`
2. Generate the `.svelte-kit` types: `pnpm exec svelte-kit sync`
3. Run the checker: `pnpm check`

You will see an error like:

```
src/routes/+page.svelte:2:17 - error TS2300: Duplicate identifier 'PageProps'.
```

### Inspecting the emitted TypeScript

Run with `--emit-ts` (if supported) or look at the transformed output. You will
see both copies of the import:

```ts
// Hoisted to top level by the transformer
import type { PageProps } from "./$types";

function render() {
  // Original left in place — this is the duplicate
  import type { PageProps } from "./$types";
  let { data }: PageProps = $props();
}
```

## Expected behavior

Native `svelte-check` (the original JS-based checker) handles this correctly: it
hoists the import and removes the original from the function body, so only one
declaration of `PageProps` exists in the emitted TypeScript.

`svelte-check-rs` should do the same.

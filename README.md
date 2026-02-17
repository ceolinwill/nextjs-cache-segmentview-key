SegmentViewNode produces "unique key" error when passing shared object reference:

```
## Error Type
Console Error

## Error Message
Each child in a list should have a unique "key" prop.

Check the top-level render call using <SegmentViewNode>. It was passed a child from Page. See https://react.dev/link/warning-keys for more information.

Next.js version: 16.2.0-canary.48 (Turbopack)
```

## To Reproduce

When the same object reference (containing a non-empty array property) is passed in multiple positions of the props to a client component from a `"use cache"` page, React produces a "unique key" error.

### Minimal reproduction

**`app/page.tsx`**

```tsx
"use cache";

import { Display } from "./client";

export default async function Page() {
  const item = { id: "1", name: "Apple", tags: ["fruit"] };
  return <Display item={item} items={[item]} />;
}
```

**`app/client.tsx`**

```tsx
"use client";

type Item = { id: string; name: string; tags: string[] };

export function Display({ item, items }: { item: Item; items: Item[] }) {
  return (
    <p>
      {item.name}: {items.length} items
    </p>
  );
}
```

### Steps

1. Run `npm run dev` in the terminal.
2. Open the browser and navigate to `http://localhost:3000`.

## Expected Behavior

No React warning. The data is plain props, not a list of React elements. There is no list rendering at the page level.

## Actual Behavior

React produces a spurious "unique key" warning at the `SegmentViewNode` boundary.

### Workaround

Deep-copy the shared objects before passing them through the `"use cache"` boundary:

```tsx
return (
  <Display item={{ ...item, tags: [...item.tags] }} items={[{ ...item, tags: [...item.tags] }]} />
);
```

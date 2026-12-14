# shadcn/ui monorepo template

a starter for setting up a monorepo with shadcn/ui.

## usage

```bash
pnpm dlx shadcn@latest init
```

## adding components

to add components to your app, run the following command at the root of your `web` app:

```bash
pnpm dlx shadcn@latest add button -c apps/web
```

this puts the ui components in the `packages/ui/src/components` directory.

## tailwind

your `tailwind.config.ts` and `globals.css` are already set up to use the components from the `ui` package.

## using components

to use the components in your app, import them from the `ui` package.

```tsx
import { Button } from "@workspace/ui/components/button"
```

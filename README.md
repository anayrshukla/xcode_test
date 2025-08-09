Shopify Minis SDK demo

This repo installs `@shopify/shop-minis-platform-sdk` and includes a minimal demo product payload you can pass to components like `ProductCard`.

Install

- Already installed: `@shopify/shop-minis-platform-sdk` (installed with `--legacy-peer-deps` to bypass React Native peer dependency pinning)
- Reinstall if needed: `npm i @shopify/shop-minis-platform-sdk --legacy-peer-deps`

Demo product payload

- See `demo-product.json` for a ready-to-use product object matching the props expected by `ProductCard`.

Minimal usage example (inside a Mini / React Native app)

```tsx
import React from "react";
import { ProductCard } from "@shopify/shop-minis-platform-sdk/src/components/ProductCard";
import demo from "./demo-product.json";

export default function Example() {
  return (
    <ProductCard
      shopId={demo.shopId}
      product={demo.product}
      variant="default"
    />
  );
}
```

Notes

- Components in this SDK target Shopify Minis (React Native). For a smooth setup, scaffold a Mini with `npm init @shopify/shop-mini` and drop this example in.
- Web usage requires a React Native-compatible environment (e.g., Expo or react-native-web).

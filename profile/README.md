<p align="center">
  <img src="./logo.svg" alt="Parla" width="280">
</p>

<p align="center">Type-safe i18n: one API, per-locale lazy loading, ICU and MessageFormat 2.</p>

```tsx
import { checkout } from './parla/namespaces/checkout.js';

const { t } = useParla([checkout]);

t.checkout.cart.items({ count: 3 }); // count: number, required
```

**[Documentation](https://parlajs.github.io/parla/)** ·
[Getting started](https://parlajs.github.io/parla/getting-started) ·
[Why Parla](https://parlajs.github.io/parla/why) ·
[Blog](https://parlajs.github.io/parla/blog)

| Repository                                                        |                                                               |
| ----------------------------------------------------------------- | ------------------------------------------------------------- |
| [parla](https://github.com/parlajs/parla)                         | The packages and the docs site                                |
| [parla-playground](https://github.com/parlajs/parla-playground)   | One app per adapter, [live](https://parlajs.github.io/parla-playground/) |
| [parla-benchmark](https://github.com/parlajs/parla-benchmark)     | Parla against other i18n libraries                            |

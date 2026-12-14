# TradeDeck

A stock trading app with a market list, portfolio, and buy and sell orders, built on bare React Native.

> Based on [steppannws/stock-marketplace-app-example](https://github.com/steppannws/stock-marketplace-app-example) by Stepan Nikulenko, released under the MIT License. Renamed and polished by Vazir Singh.

## Screenshots

<p>
  <img src="docs/screenshots/portfolio.png" width="220" />
  <img src="docs/screenshots/market.png" width="220" />
  <img src="docs/screenshots/market-search.png" width="220" />
  <img src="docs/screenshots/order-form.png" width="220" />
  <img src="docs/screenshots/order-result.png" width="220" />
  <img src="docs/screenshots/orders.png" width="220" />
</p>

## Features

- Market list with top movers and ticker search
- Portfolio with market value, profit and loss, return and allocation
- Buy and sell orders (market or limit) with order history and order details

## Tech stack

Bare React Native 0.88 (New Architecture, Hermes), TypeScript strict, TanStack Query, Zustand, zod, i18next, MMKV, Vitest, Maestro

## Getting started

```bash
pnpm install
cd ios && pod install && cd ..
pnpm android   # or: pnpm ios
```

It runs against a mock backend by default, so no server is needed.

Full setup details, architecture notes and scripts are in [docs/PROJECT_NOTES.md](docs/PROJECT_NOTES.md).

## Credits

This app started from [steppannws/stock-marketplace-app-example](https://github.com/steppannws/stock-marketplace-app-example) by Stepan Nikulenko. Thanks to the original author for publishing it under the MIT License.

## License

MIT. See [LICENSE](LICENSE). The original copyright notice is kept as the license requires.

# Ionikon Depth

Native Windows and Mac crypto trading terminal in Rust (egui): order books from 13 venues on one screen, a multi-chain wallet, DeFi swaps, a P2P market with escrow and a demo account.

![Ionikon Depth](https://defi.ionikon.com/assets/img/depth/terminal.webp)

**[Free app for Windows and Mac](https://defi.ionikon.com/?s=github)** · **[Guide](https://defi.ionikon.com/assets/guide.html)** · **[Website](https://defi.ionikon.com)** · **[Source code of each version](https://trader.ionikon.com/descargar)**

The demo mode uses virtual money at live prices. It needs no API keys.

## What it does

- **Aggregated market data:** Binance, Bybit, OKX, Bitget, Gate, Kraken, MEXC, Coinbase, Bitfinex, Bitstamp, Hyperliquid, Lighter and Deribit options. Heatmap, trade tape, CVD, open interest, funding, volume profile.
- **Trading with your own API key** on Binance, Bybit, OKX, Bitget, Gate, Kraken, Deribit and Lighter. On Windows, keys are stored in the Credential Manager.
- **Wallet-signed futures** on Hyperliquid and Aster, with keys that cannot withdraw.
- **Non-custodial wallet:** 12/24-word phrase with standard derivation paths, plus WalletConnect.
- **Swaps and bridges** through LI.FI, KyberSwap and Jupiter.
- **P2P market with escrow** (new in 1.5.0): chat, disputes and an admin panel inside the app. The Demo button opens a private copy with sample users and seven trade models, no account needed. The escrow contract has no external audit and is not open with real funds yet. The DeFi and P2P screens are in Spanish for now.
- **Custom indicators** in TypeScript, and an interface in 11 languages.

## Fees

LI.FI and KyberSwap swaps carry a 0.30 % commission. Hyperliquid futures orders carry 0.025 %, only after you approve it once with a signature. Both are shown before you sign.

## White-label package

Want it under your own brand? The $2,500 package includes your name, logo, colors and commission wallet, a compiled installer, the source code, developer docs and 30 days of email support. You pay half to start and half before delivery. [Details](https://defi.ionikon.com/#pricing)

## License and origin

Ionikon Depth is a derivative of [Depth](https://github.com/ChloePike/depth) (© its authors), distributed under GPL-3.0 or later. The package price covers the branding, build and support work, not exclusive rights to the code.

## Risk

This is software, not financial advice. It does not guarantee profits, and leveraged trading can lose your whole margin. Exchange names and logos belong to their owners.

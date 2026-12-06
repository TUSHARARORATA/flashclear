<div align="center">

# ⚡ FlashClear

**Turn a small shop's dead stock into cash in 24 hours.**

Top 3 finalist out of 800+ participants · Bluehost AI Builder Vibeathon, Bengaluru (24 Nov 2026) · one HTML file, no server

[**Live app**](https://app-04e6b.4f7c0.app.bluehost.ai/) · [**Demo video**](https://youtu.be/AxWnMMHcxQs) · [**On stage at the Bluehost AI Builder Tour (6:56:14)**](https://youtu.be/M7CFTGhLwV4?t=24974)

<a href="https://youtu.be/AxWnMMHcxQs"><img src="docs/img/video-poster.png" alt="Watch the FlashClear demo video on YouTube (2 minutes 39 seconds)" width="720"></a>

<sub>▶ Click the picture to watch the demo on YouTube.</sub>

</div>

## Contents

- [The problem](#the-problem)
- [What it does](#what-it-does)
- [Screenshots](#screenshots)
- [Try it in 60 seconds](#try-it-in-60-seconds)
- [How it works](#how-it-works)
- [The test case](#the-test-case)
- [Honest limits and next steps](#honest-limits-and-next-steps)
- [Credits](#credits)

## The problem

Small shops have cash trapped in stock that is not selling, such as winter jackets in summer or last year's gadgets. That money cannot pay rent or buy new stock. Owners either wait and hope, or discount at random and sometimes sell below cost. A 3-person shop has no pricing or marketing team to run a proper clearance sale.

## What it does

| Step | What the owner gets |
|---|---|
| 1. Enter stuck stock | Item name, MRP, cost price, units left and months unsold, for up to 10 items |
| 2. Get safe flash prices | **Margin Guard** lowers the discount in 5% steps until each price clears the owner's profit floor |
| 3. Send the promos | Ready-to-send WhatsApp, Instagram and SMS messages, with copy and share buttons |
| 4. Sell in 24 hours | A live store with countdown, stock left, cart, combo deal, checkout checks and order confirmation |
| Track the cash | Owner dashboard: cash recovered, units cleared, profit earned, order status and CSV export |

## Screenshots

| Margin Guard pricing plan | Live 24-hour store |
|---|---|
| ![Flash pricing plan with Margin Guard](docs/img/margin-guard.jpg) | ![Flash store with countdown](docs/img/flash-store.jpg) |
| **Home page** | **Owner dashboard** |
| ![Home page](docs/img/home.jpg) | ![Owner dashboard](docs/img/owner-dashboard.jpg) |

## Try it in 60 seconds

1. Open the [live app](https://app-04e6b.4f7c0.app.bluehost.ai/) (hosted on Bluehost).
2. Click **Rescue my stock**. Sample data for a shop called Urban Threads is already loaded.
3. Click **Launch Flash Store**, add items to the cart and check out with dummy details.
4. Open **Owner Dashboard** to see the order and the cash recovered.

Or run it locally: download `index.html` and open it in Chrome, Safari or Edge. Nothing to install.

`index.html` is the page that was pasted into the Bluehost AI Builder on the day. The live link runs the version that the builder generated and hosts from it: the same screens and features, served by Bluehost.

## How it works

```mermaid
flowchart LR
  A[Owner enters stuck items] --> B[Pricing engine]
  B -->|"Margin Guard: step the discount down 5% until the price clears cost + min margin"| C[Flash pricing plan]
  C --> D[Promo writer: WhatsApp, Instagram, SMS]
  C --> E[24-hour flash store]
  E --> F[Checkout checks: name, Indian mobile, address, stock]
  F --> G[Owner dashboard]
  B -. saved in .-> H[(Browser localStorage)]
  G -. saved in .-> H
```

- **One page, no server.** HTML, CSS and plain JavaScript in `index.html`. The plan, the store and its orders are saved in the browser's `localStorage`.
- **Margin Guard.** Each item starts at the owner's chosen discount. If that price is below cost plus the minimum profit margin, the discount drops by 5% at a time until it clears.
- **Smart combo.** Pairs the slowest-moving item with the best-margin item, at 10% (or 5%) extra off, only if the combo still clears the profit floor.
- **Projected recovery.** Flash price times the expected sell-through (40% to 80%, the owner picks).
- **Checkout checks.** Name, a valid 10-digit Indian mobile number, an address for home delivery, and live stock levels.

## The test case

Sample shop: **Urban Threads**, Indiranagar, Bengaluru. Settings: 40% starting discount, 10% minimum profit, 60% expected sell-through.

| Item | MRP | Cost | Units | Flash price | Note |
|---|---|---|---|---|---|
| Winter Puffer Jacket (XL) | ₹2,400 | ₹1,200 | 45 | ₹1,440 (40% off) | 6 months unsold |
| Slim Fit Denim Jeans (32) | ₹1,800 | ₹700 | 30 | ₹1,080 (40% off) | |
| Wireless Earbuds Pro | ₹3,000 | ₹1,900 | 12 | ₹2,100 (30% off) | Margin Guard stepped down from 40% |

Result: **₹97,800** of cash trapped on shelves, **₹73,020** projected recovery (75%), and a combo of jacket + jeans for ₹2,270.

## Honest limits and next steps

- The store and its orders live in one browser for now. Customers on other phones cannot see it yet.
- No online payments: orders are paid by UPI or cash on delivery or pickup.
- WhatsApp sharing opens WhatsApp with the message ready; the owner sends it.
- Next: a shared, hosted store for every customer, real payments, and order alerts to the shop's WhatsApp.

## Credits

- Built on-site in one day at the Bluehost Small Business AI Builder Tour, Bengaluru, and published with the Bluehost AI Builder.
- Code written with AI assistance (Cursor).

## License

[MIT](LICENSE)

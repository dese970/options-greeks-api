# Options Greeks API: Which Greeks You Actually Get, Whether They Survive After Hours, and What Each Plan Costs (Field-Level Comparison and Plan Table)

Three things decide whether an options Greeks API survives contact with your code: which orders of Greeks the response carries, whether values come back outside the regular session, and whether you are billed per chain or per option symbol returned. MarketData.app returns implied volatility plus delta, gamma, theta and vega, keeps real-time option quotes and chains on Trader and above, and charges chain requests per symbol in the response. A full SPX chain runs past 20,000 symbols, so the filter parameters matter more than the price tag.

Below: the plan table with verified rates, the field-level differences between the main Greeks APIs, and the credit math that decides whether an afternoon of testing eats your daily quota.

> Most readers building a research script or a small execution tool should start on Free Forever (100 credits a day, delayed options) to check response shapes, then move to **Trader**, the cheapest plan that returns real-time options data. If 15-minute-delayed option quotes are enough, **Starter** carries 10,000 daily credits and five years of history. Quant runs **$125/month** and Prime **$250/month**, both on monthly billing only.
> 👉 [Compare the current plans and pick a tier](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## Every MarketData.app plan at a glance

| Plan | Credits and throughput | Options data and Greeks | Price and billing | Get it |
| --- | --- | --- | --- | --- |
| Free Forever | 100 credits/day, 1-year history, standard endpoints only | Delayed options; IV, delta, gamma, theta, vega | $0 | [Start on the free tier](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Starter | 10,000 credits/day, 5-year history, premium endpoints | 15-minute delayed options | Monthly or annual; current rate on the pricing page | [Open a Starter subscription](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Trader | 100,000 credits/day, unlimited history | Real-time options | Monthly or annual | [Get real-time options on Trader](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Quant | No daily cap, 10,000 credits/minute, custom endpoints | Real-time options, unlimited Sheets formulas | $125/month, no annual billing | [Take the Quant plan](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Prime | No daily cap, 100,000 credits/minute, custom endpoints | Real-time options, unlimited Sheets formulas | $250/month, no annual billing | [Take the Prime plan](https://www.marketdata.app/marketdata/aff/go/frvpsa) |

Three conditions sit under that table. Each account may connect from one IP address at a time. The free trial on self-service plans excludes real-time data, because exchange rules block trial access for non-professional users. A monthly subscription can be refunded in full if you ask within two weeks.

## What a Greeks API should actually return

Start with the count. MarketData.app documents delta, gamma, theta, vega and implied volatility, which is the standard first-order set minus rho. Intrinio returns the same five fields plus a derived synthetic price, and also skips rho and every second-order Greek. OrderMap goes furthest: first order (delta, theta, vega, rho, epsilon, lambda), second order (gamma, vanna, charm, vomma, veta), third order (speed, zomma, color, ultima), and an "all" mode that adds vera, d1, d2 and the dual Greeks. Orders you did not request come back null. Eulerpool returns delta, gamma, theta, vega and rho per contract, with no second-order values.

So when does the extra set earn its place?

- **Rho** matters on long-dated contracts and anything you hold through a rate move. If your book is 0–45 DTE, its contribution is small enough to ignore.
- **Vanna and charm** drive delta drift when volatility moves or a day passes. Portfolio hedging that rebalances on a schedule rather than on spot price needs both.
- **Vomma** shows how vega itself responds to a vol shift, which is the number you want when you are long wings and short the body.
- **Speed and zomma** matter if you rehedge gamma intraday and want to know how fast that gamma decays.
- **Dual delta and dual gamma** measure sensitivity to the strike, useful in relative-value work across a chain.

If your strategy never touches anything past 60 DTE and rehedges on spot, delta through vega plus IV covers it. If you run vol arbitrage, the second-order set is not optional, and MarketData.app is not the API for it.

## Real-time, delayed, and end-of-day are three different products

These labels get compared as if they were the same thing at different latencies. They aren't.

Intrinio exposes a `source` parameter on its Greeks endpoint that switches between real-time and delayed, with a separate `stock_price_source` parameter choosing which feed supplies the underlying price. OrderMap takes a harder line: Greeks are computed during the regular session only, and outside it every value is null, with a coverage note explaining why. Reading SPX, SPXW, XSP, VIX, VIXW, RUT or RUTW outside 09:30–16:15 ET, curb session included, requires an overnight entitlement. Massive publishes daily end-of-day Greeks and implied volatility, one row per listed contract per session.

MarketData.app splits along plan lines: delayed on Free Forever, 15-minute delayed options on Starter, real-time options on Trader, Quant and Prime. Its historical Greeks, added in November 2026, are a separate product again. They are computed from each session's closing chain at 4:00 PM ET, back to July 1, 2010, and they ship with every plan as far back as that plan's history goes.

One detail affects how you schedule your jobs: options data rolls to the historical bucket at 9:30 AM ET the next trading day, not at the prior close. A request at 4:30 PM ET for "today's" chain returns a live-session snapshot, not a settled one. Plan your EOD pulls for the following morning.

## Request granularity decides how your code is written, and what you pay

The four common shapes:

- **Whole chain by underlying.** Intrinio's by-ticker endpoint returns every contract of a symbol in one call, with expiration and strike filters plus `page_size` and a `next_page` token.
- **One contract at a time.** Intrinio also takes a single contract identifier and returns a single option object.
- **A list of symbols.** Public accepts up to 250 contracts per request in OSI normalized format, repeated as `osiSymbols`.
- **Underlying plus expiration.** Eulerpool defaults to the nearest upcoming expiration, accepts a specific date, or takes `all` for the full chain.

MarketData.app uses the chain shape with filters doing the work. Its own documentation example finds a 30-delta call about a month out as it closed on a past date:


GET /v1/options/chain/AAPL/
  ?date=2026-10-05
  &dte=30
  &delta=.30
  &side=call


That returns a handful of rows. The unfiltered version of the same request on SPX is the expensive one: each option symbol in the response consumes a credit, so a 20,000-symbol chain against a 100-credit daily allowance fails on the first call. Filter by `dte`, `delta`, `side` and strike range before you worry about anything else.

Symbol formats trip people up. The OCC format pads the root to six characters, appends the expiration as YYMMDD, then C or P, then the strike in thousandths over eight digits. Several APIs accept only this form; MarketData.app lets you pass the plain underlying root to the chain endpoint and names the root of each contract in the response.

## Pricing models and IV conventions

MarketData.app picks the model by exercise style: American-style contracts default to Bjerksund-Stensland, European-style to Black-Scholes-Merton. Paid plans can switch to `bsm`, `bjs`, `crr` (Cox-Ross-Rubinstein) or `baw` (Barone-Adesi-Whaley). The four models agree closely near the money and diverge most on deep in-the-money American puts and long-dated contracts, which is exactly where a European-only model gives you a wrong number on a US equity ETF option.

Intrinio offers `black_scholes` or `bjerk`, with an `iv_mode` of `out_of_the_money`. OrderMap offers BSM for European exercise or a binomial tree for American. If you trade SPY or QQQ options and the API only speaks Black-Scholes, your deep ITM values carry a modeling error you did not choose.

On implied volatility, MarketData.app solves for the vol that matches the mid of the session's closing bid and ask, never the last trade, using the underlying price, time to expiration, that day's risk-free rate curve, and the carry implied by the chain's own calls and puts. Values it cannot compute come back as null, never as 0. That last convention saves you from a silent zero in a downstream average.

## Wiring it up

Historical chain Greeks need one extra parameter: add `date` to a chain request and the rows come back populated. Before November 2026 those same fields returned null on historical requests. To follow a single contract through time, the options quotes endpoint takes `from` and `to` and returns one row per session.

If you work in Sheets, the add-on exposes the same data. A formula like `=OPTIONCHAIN("AAPL","strike,mid,iv,delta,gamma,theta,vega","30 DTE",".30","calls","10/05/2026")` returns a past chain with Greeks attached. Full add-on access and unlimited formula usage sit on Quant and Prime.

The first real decision most readers face is whether delayed data is enough. A 15-minute lag is fine for research and useless for anything that quotes. 👉 [Check what real-time options access costs on Trader](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## Where MarketData.app is the wrong pick

- **You need second- or third-order Greeks.** Vanna, charm, vomma, speed, zomma and the dual Greeks are documented on OrderMap and absent here.
- **You need rho.** Eulerpool and OrderMap both return it per contract; MarketData.app's documented Greek set does not include it.
- **You want a bulk daily EOD dump of every contract.** Massive's product is built around one row per contract per session, which is a cleaner fit than assembling it from chain calls.
- **You need to batch 250 arbitrary OSI symbols in one call.** Public takes that shape directly.
- **You need Greeks for index options outside market hours without a plan that carries them.** OrderMap gates overnight reads behind an entitlement; MarketData.app's overnight handling is not something its public material documents in the same detail, so verify before you depend on it.

None of these are defects in the product. They are scope, and knowing the scope saves you a month of integration work.

## FAQ

**Can I get Greeks after the close?**
Yes, as historical data. Pass a `date` to a chain request and you get that session's closing Greeks, back to July 1, 2010, as far as your plan's history reaches. Live options data rolls at 9:30 AM ET the next trading day.

**Which underlying price do the Greeks use?**
The session's underlying price, combined with the risk-free rate curve for that day and carry implied by the chain's own calls and puts. Intrinio takes a different approach, letting you pick from a long list of stock price feeds including several delayed SIP variants.

**How do I keep a chain request cheap?**
Filter. `dte` caps how far out the chain reaches, `delta` selects a moneyness band, `side` cuts the response in half, and strike and expiration filters narrow it further. Every symbol in the response is a credit.

**What comes back when a Greek cannot be computed?**
Null. Not zero. Design your pipeline to handle it.

**Do I get implied volatility alongside the Greeks?**
Yes, as a decimal, and the vol is the input the Greeks are derived from rather than a separate estimate.

## How to decide

Need real-time option chains with Greeks and a per-symbol credit model you can reason about: Trader, or Quant if you keep hitting daily ceilings. Need to prototype parsing before spending: Free Forever, accepting delayed data. Need 15-minute-delayed options with five years of history: Starter. Need vanna, charm, speed or dual Greeks: look at OrderMap instead. Need a decade of EOD Greeks for backtesting: MarketData.app covers it from 2010, and a two-week refund window on monthly billing means you can check the coverage against your own universe before committing.

Before you order, confirm three things: whether your strategy tolerates 15-minute delay, whether your daily credit budget survives the chain sizes you actually pull, and whether your infrastructure sits behind a single IP, since one IP per account is the rule.

👉 [Start with the plan that matches your data freshness needs](https://www.marketdata.app/marketdata/aff/go/frvpsa)

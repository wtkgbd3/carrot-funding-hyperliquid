# carrot funding hyperliquid: Fees, Challenge Rules, 5x Leverage, Payouts and Whether It Is Worth Buying

**Short answer:** CarrotFunding is a good fit if you specifically want to trade Hyperliquid perpetuals with a one-time evaluation fee, no time limit, and a defined amount of money at risk. It is not a way to deposit funds directly into your own Hyperliquid account, and it is not an on-chain prop account in the sense many buyers assume. The evaluation runs in a **simulated trading environment**, while CarrotFunding decides whether funded risk is placed on Hyperliquid, kept internally, or split between the two.

That distinction matters more than the marketing headline. So do the trailing loss floor, the fee drag at 5x leverage, and the difference between a $100,000 account balance and $100,000 of cash sitting in a reserve vault.

**Affiliate disclosure:** Links in this article use my CarrotFunding referral link. If you buy through it, I can receive 10% of the revenue generated from your account. CarrotFunding’s published referral terms also give a referred trader **10% off their first evaluation**. Confirm that the discount is visibly applied at checkout before paying; I cannot guarantee that a particular code will remain active. You do not pay extra for using the link, and later challenge purchases are not covered by the first-evaluation discount.

If you already understand the model and want to see the live builder and checkout price, you can [👉 check current CarrotFunding challenges and apply the referral link](https://app.carrotfunding.io/join/CASH10).

## CarrotFunding packages and current pricing: what is actually published

CarrotFunding’s official product page confirms **one-time fees, no time limit, no minimum trading days, and the option to choose a ready setup or build your own challenge**. It does not publish a complete static price grid on that page. The price ranges below are therefore the last documented figures from the September 27, 2026 review of the official product, not a live quote. Use them for budgeting and treat the challenge builder or checkout page as the final authority.

There is no recurring billing cycle for a challenge: the fee is paid once per evaluation, not monthly. Passing does not require another subscription, although later challenges you choose to buy are separate purchases.

| Challenge option | One-time price | Account size and main difference | Buy or check live price |
| --- | ---: | --- | --- |
| **2-Phase challenge** | **$65–$699** in the last documented pricing | Reported range: **$5,000–$100,000**. Two evaluation stages; the documented examples used a 5% first-stage target and an 8% verification-stage target. | [ View the 2-Phase setup at checkout](https://app.carrotfunding.io/join/CASH10) |
| **1-Phase challenge** | **$75–$799** in the last documented pricing | Reported range: **$5,000–$100,000**. One evaluation stage, but the documented rules included a Best Day Rule: your best day must remain under half of total profit. | [ View the 1-Phase setup at checkout](https://app.carrotfunding.io/join/CASH10) |
| **Build your own challenge** | Quoted in the builder; no complete official price matrix is published on the product page | Lets you choose a configuration instead of taking only a ready-made setup. Exact account size, limits, and fee must be checked in the live builder. | [ Open the custom challenge builder](https://app.carrotfunding.io/join/CASH10) |

Before paying, take a screenshot of four checkout or configuration items: **account size, challenge price after any discount, profit targets, and Maximum Loss Limit**. Those four values determine whether a cheap-looking challenge is actually good value.

A note on account sizes: older third-party pages have advertised accounts up to $500,000, while the September 2026 review of the current rulebook found **$100,000 per account**. Do not buy based on an old $500,000 figure unless that exact size appears in your live configuration.

## What you get after you pay

The path has three stages:

1. **Buy an evaluation.** You can register with a Web3 wallet such as MetaMask or Rabby, a Google account, or email and password. Payment can be made by card through Stripe or by crypto through DePay.
2. **Trade in CarrotFunding’s own terminal.** The evaluation runs in a simulated environment designed to reflect live conditions on the selected venue. You do not need an external Hyperliquid login and do not switch between MetaTrader and another platform.
3. **Pass, verify your identity, and receive a funded account.** The funded account has the same Starting Balance. Profit targets are removed, and payout requests become available from the dashboard. CarrotFunding states that risk rules remain, with your Maximum Loss Limit becoming the Loss Floor.

A passed challenge therefore does **not** produce a personal Hyperliquid account containing $100,000 of your money. Your relationship is with CarrotFunding: you hold its funded-account contract and its risk rules, not a separately capitalized exchange account.

The upside is simple. If you fail, CarrotFunding says the challenge fee is the only money you can lose. The trade-off is that a funded balance is not the same thing as owning that capital outright.

## How Hyperliquid actually works inside CarrotFunding

Hyperliquid is the native execution venue in the CarrotFunding terminal. The exchange runs a fully on-chain central limit order book with strict price-time priority: best price first, then oldest order at the same price. CarrotFunding states that matching runs inside the chain’s consensus, preventing an operator, validator, or bot from reordering trades, with fills settling in the same block.

Orders, fills, and liquidations on the exchange can be inspected on the Hyperliquid explorer. That is genuinely useful—but apply it to the correct layer. **Hyperliquid’s on-chain order book does not turn your simulated evaluation ledger into an on-chain account.** During evaluation, you are trading CarrotFunding’s simulated environment reflecting Hyperliquid conditions.

### Markets and trading hours

CarrotFunding advertises **175+ perpetual pairs**, spanning crypto, commodities, stocks, indices, and forex-related exposure. Exact availability follows Hyperliquid’s listed markets and can change. The CarrotFunding page also names crypto, forex, commodities, and stocks among its market categories; check the asset universe in the terminal for the precise pair you want.

Trading runs **24/7**, including weekends. Even tokenized stocks, indices, and commodities are offered as perpetual contracts rather than conventional exchange-listed shares. CarrotFunding does not impose a general news-trading blackout, which suits traders whose strategy depends on macro releases—provided their risk sizing can survive sharp moves and spread widening.

### Leverage is capped at 5x for now

The standard maximum is **5x per position**, or Hyperliquid’s own market cap if that is lower. Some markets can therefore cap below 5x.

You are never required to use the maximum. Leverage is selected per position. A higher-leverage add-on that would allow up to Hyperliquid’s market maximum is described as **coming soon**, so do not pay for a challenge on the assumption that you will trade above 5x today.

### Open interest and market parameters can move

Hyperliquid enforces dynamic open-interest caps—the maximum combined long and short open interest in a market. CarrotFunding also warns that asset availability, leverage limits, and other market parameters can change with market conditions and liquidity.

For a normal-sized retail position this may rarely matter. For someone trying to hold a large position in a thinner market, it means the maximum position you can open is not necessarily fixed by your account size alone.

## Fees, funding, and the leverage math most reviews skip

CarrotFunding says traders pay standard Hyperliquid maker/taker fees based on its volume-tiered schedule. The documented base tier is VIP 0, for 14-day volume below $5 million.

| Fee tier | 14-day volume | Taker | Maker |
| --- | --- | ---: | ---: |
| VIP 0 | Under $5M | 0.045% | 0.015% |
| VIP 6, highest tier | Highest tier | 0.024% | 0% |

Fees are only part of the cost. You can also pay the spread, and positions held longer incur funding.

Funding has a fixed component of **0.01% per 8 hours**, plus a variable premium tied to the difference between the perpetual price and the oracle price. Funding is exchanged between long and short holders, paid hourly, and capped at **4% per hour**. It is not a separate platform fee kept by CarrotFunding.

### Why a full-size 5x position can eat the daily allowance quickly

Take a $100,000 account at the full 5x:

- Maximum notional exposure: **$500,000**
- One adverse move of 1% on that position: **$5,000**, or 5% of account equity before fees
- One round trip with both sides charged the 0.045% taker rate: **$450**

At a documented $5,000 daily loss allowance, that $450 of round-trip taker fees alone consumes **9% of the allowance before price movement, spread, or funding**. The calculation assumes $500,000 of constant notional and taker execution on both entry and exit; your actual fill rate and tier can differ.

A theoretical round trip with both orders filled as maker at the base rate would cost $150 at that same notional, but assuming every order earns maker execution is unrealistic for many strategies. Market orders that cross the spread are exactly where a seemingly small leverage setting becomes expensive.

Liquidation is separate from the challenge loss limit. A position can be liquidated once losses erode its required maintenance margin, and exact thresholds vary by asset and leverage. In practice, a strict daily drawdown rule may stop you well before Hyperliquid-style liquidation—another reason not to size from the exchange liquidation price.

## The rules that decide whether you pass

Official product pages summarize the appeal—no time limit, no minimum trading days, transparent rules—but your pass/fail outcome depends on the detailed rulebook. The figures below were documented in the September 27, 2026 review. Verify each one in the live rulebook before buying, because CarrotFunding has changed rules before; it removed the consistency score from the 2-Phase challenge in May 2026.

### Documented loss limits and profit targets

The review used a $100,000 account as its example:

- **2-Phase, first evaluation:** closed balance target of $105,000.
- **Daily loss boundary:** equity could not touch $95,000 based on the 5% daily calculation from midnight UTC.
- **Static balance boundary:** balance could not fall to $90,000.
- **Verification stage:** a new $100,000 account needed $108,000 in closed balance under the documented limits.

Those numbers are examples, not a promise that every live setup still uses them.

### The trailing floor can turn a profitable account into a failed one

If closed balance reaches $106,000, the documented maximum-loss floor moves to $96,000. At $110,000, it locks at $100,000—the original starting balance.

Consider an evaluation balance that reaches **$108,000**. Under the documented trailing structure, its floor is **$98,000**. A $4,000 pullback leaves you with $104,000, still 4% above starting balance, yet below the floor. Traders who focus only on “maximum loss = 10%” miss this because the usable buffer shrinks after profits.

The daily limit also needs to be read from **midnight equity**, not casually from the day’s highest point or your current mood. CarrotFunding’s own example says that on a day starting at $100,000 and rising to $104,000, the floor stays at $95,000. That leaves more room than a simple “5% below the high” rule—but you should never rely on mental arithmetic during a drawdown. Check the live dashboard’s remaining-loss figure.

### Other rules worth checking before checkout

The September review documented several restrictions and conditions that can surprise an otherwise profitable trader:

- **1-Phase Best Day Rule:** your best day must be under half of total profit before passing or taking a payout. With $1,000 total profit and a $600 best day, the ratio fails; total profit would need to exceed $1,200 at that best-day figure.
- **Position-size discretion:** although the rulebook lists “No Risk per trade Rule,” clause 9.11 prohibited positions “materially disproportionate to your prior trading activity,” with CarrotFunding judging reasonableness and penalties potentially reaching forfeited payouts. Going from small evaluation size to maximum funded size is exactly where this clause matters.
- **Prohibited practices:** hedging the same instrument across two challenges, copy or group trading, trading for someone else, high-frequency or AI tools judged to confer an unfair advantage, and exploiting price or platform errors—even unintentionally.
- **Payout preparation:** positions must be closed, there is a documented 15-minute wait, and payouts are requested for the full withdrawable amount rather than partially. The review also stated that the registered payout wallet cannot later be changed and that funds sent to a wrong address are not recoverable.

The Best Day Rule is especially important for someone whose strategy makes most of its money on one exceptional trend day. A trader with consistent daily returns may barely notice it.

## A-book, B-book, and what “hybrid” means for your payout

CarrotFunding states that it decides, at its sole discretion, whether to:

- **A-book:** place a matching trade on Hyperliquid using its own vault capital;
- **B-book:** retain the risk internally; or
- **Do partly both.**

Your displayed P&L is supposed to be identical whichever route a trade takes. The company therefore is not simply promising that every dollar of your position is hedged on Hyperliquid.

This is a reasonable business model for a prop firm, and it is more honest than implying every simulated order is automatically mirrored. But it creates two practical consequences:

1. **You have counterparty exposure to CarrotFunding’s funded-account operation.** Your claim is based on its rules and ability to pay, not on a segregated $100,000 exchange balance in your name.
2. **Seeing trades on Hyperliquid does not let you reconcile your own order.** A reviewer could inspect the published vault account’s fills, but could not match them cleanly to an individual trader’s orders. That is weaker verification than personally owning an on-chain position, even though payouts themselves can be verified.

## Payouts: what is verifiable, and what is self-reported

CarrotFunding pays in **USDC directly to your wallet** after you request a payout from the dashboard. Its payout page publishes wallet addresses, payout counts, amounts, and transaction links on Arbitrum and HyperEVM. That lets anyone check whether listed transfers occurred rather than relying only on testimonials.

The figures shown on the official page **as of December 21, 2026** were:

- **$500K+** in funding capital allocated
- **$110K+** paid out to traders
- **70+** funded challenges
- **$10K+** largest payout
- **450+** challenges sold

The five largest wallet summaries displayed on that page totaled **$66,832** in all-time payouts to those particular wallets. They are wallet-level totals, not five single payouts; the “$10K+” largest-payout figure refers to an individual payout size.

Treat the company-wide headline numbers as **self-published platform metrics**, even when individual payout transactions are verifiable. “Funding capital allocated” also should not be read as cash sitting idle in a vault, and you cannot calculate a reliable pass rate by dividing 70 funded challenges by 450 challenges sold. Those are different populations measured at different points in time.

For context, an independent review on September 27 reported approximately **$23,500 in lifetime payouts** and a vault net asset value of **$37,424** on September 26. It found about **$25,400** directly across three of four reserve locations, against that reported NAV. Later official figures suggest payouts and allocation grew substantially in the following months, which is plausible given the time gap—but a snapshot is not an audit.

Why vault size matters: a $100,000 funded account does not require $100,000 to sit in cash at all times under a hybrid model. Yet a $100,000 account that earns 5% gross profit would generate $5,000 of profit. At the documented **80% trader split**, the trader receives **$4,000 in USDC** and CarrotFunding keeps $1,000. Checking current reserves against aggregate obligations is sensible before buying the largest accounts.

The September review documented a **100 USDC minimum trader payout**, an **80% split**, and on-demand requests. Confirm the current minimum in the live rulebook; do not confuse it with the separate $100 minimum payout for referral commissions.

### What customer reviews do—and do not—establish

Trustpilot showed **4.7 from 27 reviews** in a December 14 snapshot, up from 4.6 from 25 reviews on September 27. Recent reviewers frequently praised the terminal, interface, transparency, and ability to verify payouts.

That is encouraging, but 27 reviews are a small, self-selected sample. The September review found no public complaints about denied payouts on Trustpilot or in web searches at that time, which reflects both platform conduct and a relatively small user base. It is evidence, not a guarantee about your own payout six months from now.

If public proof matters to you, prioritize the on-chain payout records and live reserve snapshots over the star average.

## Is CarrotFunding better than trading Hyperliquid directly?

Not automatically. The better choice depends on why you want the prop structure.

| Your situation | Better fit | Why |
| --- | --- | --- |
| You have sufficient capital, want no profit targets, and want every position under your own control | **Direct Hyperliquid trading** | No evaluation, simulated ledger, trailing challenge rules, or payout approval. You can use your own custody and control your exact Hyperliquid account. |
| You want risk limited to a fixed fee and like the idea of trading larger notional without posting the full margin yourself | **CarrotFunding** | A failed evaluation costs the challenge fee rather than a corresponding loss of your own trading capital. |
| You rely on high leverage, very large positions, copy trading, or hedging across challenges | **Direct trading, or another firm whose rules explicitly allow it** | CarrotFunding caps standard leverage at 5x and restricts several practices common among aggressive prop strategies. |
| You trade infrequently and need weeks or months without a time pressure | **CarrotFunding, if its loss rules suit you** | No time limit and no minimum trading days remove two common sources of forced overtrading. |
| You use MT5-style tools and want a conventional multi-asset prop platform rather than crypto perpetuals | **A classic MT5-style prop firm may suit you better** | CarrotFunding’s workflow centers on its own terminal and Hyperliquid perpetual markets, not a conventional MT5 setup. |

Compared with a classic MT5-style prop firm, CarrotFunding’s clearest differences are the native Hyperliquid venue, Web3 wallet signup, crypto payouts, 24/7 perpetual markets, and publicly inspectable payout transactions. A classic firm can be more familiar for MT5 strategies, traditional instruments, or established toolchains. Rules, payout reliability, and drawdown calculations still differ firm by firm, so the venue alone does not make one better.

## Who should buy—and who should close the checkout page

**Buy it** if you already understand Hyperliquid perpetuals, can make your strategy work within 5x leverage, value no time limit, and are comfortable with simulated evaluation plus discretionary A-book/B-book execution. It makes particular sense for a disciplined trader whose main constraint is capital rather than a lack of strategy.

**Do not buy it** if any of these describe your plan:

- You believe the evaluation itself is funded with your money on-chain.
- You plan to use more than 5x leverage immediately.
- Your strategy depends on one huge day passing the 1-Phase test.
- You routinely increase size sharply once an account becomes funded.
- You want to hedge across two challenges, copy another trader, or run unapproved high-frequency automation.
- You are sizing positions from liquidation distance instead of the trailing loss floor and daily loss boundary.
- You are choosing a $100,000 account based on a fee discount without first checking the live vault transparency figures and rulebook.

My practical choice for most interested buyers would be the **smallest account size that lets you trade your normal position size comfortably**, not the largest account the discount makes feel affordable. Position-size consistency is not just a trading preference here; disproportionate sizing is specifically addressed in the terms.

For a 2-Phase buyer, also decide in advance how you will handle profits after the first trailing-floor step. Continuing to risk maximum size after a good run can give back the challenge even while the account remains above starting balance.

## A five-minute check before you pay

1. Open the live builder and write down the exact account size and price.
2. Confirm the **10% first-evaluation discount** appears if you are using the referral offer.
3. Open the current rulebook and record the profit target, daily loss calculation, initial Maximum Loss Limit, and trailing-floor rules.
4. For a 1-Phase challenge, read the current Best Day Rule. For any setup, read the position-size and prohibited-practices clauses.
5. Check the live transparency page for recent payouts and current reserves—not only the headline “funding capital allocated.”

If those five items match your strategy, the offer is straightforward: pay once, trade Hyperliquid markets through CarrotFunding’s terminal, keep the risk rules intact, and withdraw funded profits in USDC. If you want direct ownership of an exchange balance or unrestricted position sizing, skip the challenge and trade Hyperliquid directly.

You can [👉 start with the live CarrotFunding challenge page through my referral link](https://app.carrotfunding.io/join/CASH10). Check the discounted checkout total and the current rulebook one last time before confirming payment.

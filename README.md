# TradeTrack

A full-stack trading app for futures traders who run more than one account. It sends one signal to many accounts as
real broker orders, applies each funded-account program's rules to every order, copies trades between accounts, and
keeps a journal that matches the broker to the cent.

**[Live demos on the TradeTrack page →](https://gigisk.github.io/tradetrack-landing/#demo)** · **[Portfolio →](https://gigisk.github.io/)**

https://github.com/user-attachments/assets/7bdd4d08-ae84-4faf-a478-406718e4876c

<p align="center"><sub>▶ The 31-second tour, recorded on a demo-data copy of the app: made-up accounts and signals, the signal router
and the drawdown lab. Firm names, balances, sizes and profit and loss are blurred.</sub></p>

<p align="center">
  <img src="assets/router-demo.webp" alt="Signal router demo: nine made-up accounts, which ones took a buy signal, at what size, and why the others were skipped" width="860"/>
</p>
<p align="center"><sub>The router demo from the TradeTrack page: made-up accounts and programs, the same decision rules as the app.</sub></p>

---

## 🔍 What it does

- **Multi-account routing.** One signal goes to many accounts. Each account takes it or skips it by its own rules,
  and every skip has a reason: already in a position, today's loss limit, payout day, an opposite position open
  elsewhere (hedging across your own accounts is not allowed), no answer from the broker.
- **Funded-account rules engine.** End-of-day and intraday trailing drawdowns, daily loss limits, consistency rules,
  payout progress, news blackouts and holiday early closes. The rules are data; one engine applies them all.
- **A journal that matches the broker.** Fills and fees come from the broker. Each position is one trade, flat to
  flat, at the real average price, and a daily check compares the journal with the broker's records.
- **Trade copier** from a leader account to followers, a **TradingView webhook bot** that turns alerts into bracket
  orders, **Telegram alerts** and multi-user accounts.
- **Shadow mode.** Every signal is routed and logged as if it were live, but nothing goes to the broker.

<p align="center">
  <img src="assets/drawdown-demo.webp" alt="Drawdown lab demo: the same trade blows an account under an intraday trailing drawdown at 6 MNQ but not under an end-of-day trail" width="860"/>
</p>
<p align="center"><sub>The drawdown lab: why the same trade can close an account under an intraday trail and not under an end-of-day trail. Made-up price paths, the rules engine's logic.</sub></p>

---

## ⚙️ How it works

```mermaid
flowchart LR
    TV["TradingView alerts"] -->|webhook| IN
    PL["Trading platform signals"] -->|events| IN

    subgraph TT["TradeTrack backend · Node.js / Express"]
        IN["Signal intake<br/>saved first, duplicates dropped"] --> BR["Router"]
        BR --> RE["Rules engine<br/>each program's rules as data"]
        RE --> SZ["Per-account sizing<br/>stop must fit today's loss limit"]
        CP["Trade copier<br/>leader to followers"]
        SY["Broker sync"]
        LG["Fill ledger<br/>checked against the broker daily"]
    end

    SZ --> GATE
    CP --> GATE
    GATE{"Fresh position read<br/>no answer = no order"} --> TDV["Tradovate API<br/>REST + WebSocket"]
    GATE --> PX["ProjectX API<br/>REST + SignalR"]
    TDV --> LG
    PX --> LG
    SY --> LG

    TT <--> DB[("MongoDB")]
    TT -->|Socket.io| UI["React app"]
    TT --> TG["Telegram alerts"]
```

One order, step by step:

```mermaid
sequenceDiagram
    participant S as Signal source
    participant T as TradeTrack
    participant B as Broker API
    S->>T: signal (webhook or platform event)
    T->>T: save it first, so a retry is caught as a duplicate
    T->>T: rules engine picks the accounts and each one's size
    loop each chosen account
        T->>B: read the position now
        alt no answer, or already in a position
            T->>T: skip and log the reason
        else flat
            T->>B: market order with a take-profit / stop-loss bracket
            B-->>T: fill
            T->>T: ledger entry, live update in the app
        end
    end
```

It runs as three Docker Compose containers (MongoDB, the Node backend, Nginx serving the React build) and can update
itself from a release branch.

---

## 📏 Numbers

| | |
|---|---|
| Plan engine against the research simulator | **900 of 900** simulated years identical, account by account |
| Live signals sent against the research backtest | **598 of 598** trades with the same entry, exit and points |
| Fill ledger | checked against the broker **to the cent**, daily |
| Broker APIs in production | **2**: Tradovate and ProjectX |
| Automated tests | **371** |

---

## 🛡️ Engineering practices

- **Fail-safe execution.** The app reads the position from the broker right before every order. No answer, no order.
  Accounts already in a position are skipped, and opposite positions across accounts are blocked.
- **Signals are saved before any order**, so a repeated webhook is a duplicate, not a second order.
- **Reconciliation.** Every fill and fee goes into a ledger that is compared with the broker's records each day.
- **Parity with research.** The research simulator and the app's own plan engine run the same 900 simulated years,
  and every account, purchase and payout has to come out identical.
- **Every change ships with an off switch.** A rollback flag, a before / after probe, then a check on the running
  server.
- **Broker sign-in by OAuth**, so the app never sees a broker password. Credentials and tokens are encrypted at rest.
- **Self-updating installs.** Each Docker install watches a release branch: it pulls, rebuilds and waits for a
  health check. Rolling back means moving the branch back.

---

## 🛠 Tech stack

`React 19` · `Vite` · `Tailwind CSS` · `Node.js` · `Express 5` · `MongoDB / Mongoose` · `Socket.io` ·
`Microsoft SignalR` · `Tradovate API` · `ProjectX API` · `OAuth 2.0` · `JWT` · `bcrypt` · `Docker Compose` ·
`Nginx` · `Telegram Bot API`

---

> 🔒 Source code is private (company IP of Edge Capital Research). Happy to walk through the code on a call.

[Portfolio](https://gigisk.github.io/) · [TradeTrack page](https://gigisk.github.io/tradetrack-landing/) · [Trading platform](https://github.com/Gigisk/futures-trading-platform) · [GitHub profile](https://github.com/Gigisk)

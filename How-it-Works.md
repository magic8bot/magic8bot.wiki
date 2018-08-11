```diff
- This document and the bot are a work in progress.
```

# Key Concepts

- [Core](#core)
- [Engine](#engine)
- Exchange
- [EventBus](#event-bus)
- [Lib](#lib)
- [Store](#store)
- Strategy
- [Wallet](#wallet)

## Core

`Cores` are a the basic workers/runners of the entire bot. They orchestrate most of the internal operations and instantiations.

### Magic8bot Cores

- `Core`
  - This is the main entry point into the bot
  - Initializes an `ExchangeCore` for each configured exchange
- `ExchangeCore`
  - This is the main entry point into the exchange
  - Initializes a `StrategyCore` for each configured strategy
- `StrategyCore`
  - This is the main entry point into the strategy

## Engine

`Engines` are layers of abstraction that are responsible for discrete pieces of functionality relating to an exchange. An `Engine` does not hold any internal state except for some initialization configurations and those properties should be read-only/immutable.

There are several `Engines` in magic8bot.

### Magic8bot Engines

- `OrderEngine`
  - Initializes the `QuoteEngine`
  - Creates new orders on an exchange
  - Monitors and adjusts open orders
- `QuoteEngine`
  - Returns a new buy or sell quote for a specific exchange + symbol combination
- `TradeEngine`
  - Backfills exchange trade data
  - After backfill, it will poll the exchange for new trades

## EventBus

The [EventBus](/magic8bot/event-bus) is magic8bot's internal messaging system. This allows for communication between parts of the bot that are not intrinsically linked or associated with each other via dependency injection or instantiation. More details on how to use the `EventBus` can be found in it's [readme](/magic8bot/event-bus/blob/master/readme.md).

Magic8bot leverages the nested nature of the `EventBus` to create a tree of `topics` that can be listened to.

### pseudo-code example:

```typescript
const trades = await this.exchangeProvider.getTrades("gdax", "btc/usd");

trades.forEach(trade => {
  eventBus
    .get("new trade")("gdax")("btc/usd")
    .emit(trade);
});
```

## Lib

`Libs` are a sort of catch-all category. Currently they encompass database connection/initialization, `EventBus`, `Core`, and `WsServer`. There are no hard lines in the sand as to what should and should not be in `Lib`. A general rule-of-thumb would be to place a new module here _only if_ it does not fall into another category listed on this page.

## Store

All of the bot's internal run-time memory is kept in a `Store`. This should be the only place in the code that directly reads and writes to the database. There should be no business logic in a `Store` it's sole responsibilities are to read, save, keep, and emit data.

Store are singletons and should never be directly instantiated.

### Magic8bots Stores

- `AdjustmentStore`
  - Keeps track of all changes made to a [Wallet](#wallet)
- `MarkerStore`
  - Keeps track of the current cursor (last trade received from the exchange) for an exchange + symbol combination
  - Saves and Loads markers from the database
- `OptionStore` _(not yet implemented)_
  - Keeps the configuration of the bot
- `OrderStore`
  - Keeps track of open orders order statuses
- `PeriodStore`
  - Keeps track of series of [timebucket](/magic8bot/timebucket) sorted periods for each exchange + symbol + strategy combination
- `SessionStore`
  - Currently only used to create a new `SessionId` if none exists or load the most recent one
  - The `SessionId` is used as an identifier in other stores
- `TradeStore`
  - Saves new trades to the DB
  - Loads trades in `ASC` chronological order
  - Emits trades in `ASC` chronological order
- `WalletStore`
  - Keeps track of `Wallets`
  - See [Wallet](#wallet)

## Wallet

A `Wallet` is a configured amount of `currency` and `asset` for each exchange + symbol + strategy.

- Each exchange + symbol + strategy can have exactly 1 `Wallet` at any given moment.
- A `Wallet` can only be reset through user action, explicitly
- A strategy can never lose more than it is configured in it's `Wallet`
- Profits are kept in the `Wallet` and no other strategy has access to them
- `Wallets` are a mutable data store that are initialized and updated via `Adjustments`

### Adjustment

An `Adjustment` needs to be created in order to init or update a `Wallet`. There is an internal `adjustments` collection/table that keeps track of each adjustment made on a wallet. This enables `time travel` debugging of a `Wallet`.

```typescript
interface Adjustment {
  currency: number;
  asset: number;
  type: "init" | "newOrder" | "cancelOrder" | "fillOrder";
}
```

# 🔔 Streaming Ticks

> **Stream:** a tick for each price update on one or more symbols (`MrpcSubscriptionMqlTick`). Push, not poll.

**Check the first MT5 quote.** Match the exact broker symbol, including any suffix. For a bid of 1.08420, an ask of 1.08432 and a point size of 0.00001, the spread is 12 points. Convert both prices to integer points before subtracting (`108432 - 108420`).

The [offline Ruby example](https://github.com/MetaRPC/MetaRPC/blob/1ef1c6dbab8c80caa2a58cc87d8b22f184f969ae/quote-check/quote.rb) uses a clock at 10,000 ms. A quote stamped 9,800 ms is 200 ms old. Change the timestamp to 7,999 ms to see `stale`. The two-second cutoff is just for this exercise. Compare timestamps on the same clock and in the same units.

[Watch the MT5 WebSocket walkthrough](https://mrpc.pro/tutorials/console/websocket?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quote_stream&utm_content=rubymt5_en) to compare the subscription, incoming quotes and cleanup in the console. Use the SDK calls below in your application.

<details>
<summary>MT5 WebSocket walkthrough in 15 more languages</summary>
<p><a lang="es" hreflang="es" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_es">Español</a> · <a lang="pt" hreflang="pt" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_pt">Português</a> · <a lang="fr" hreflang="fr" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_fr">Français</a> · <a lang="ru" hreflang="ru" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_ru">Русский</a> · <a lang="zh" hreflang="zh" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_zh">中文</a> · <a lang="ja" hreflang="ja" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_ja">日本語</a> · <a lang="ko" hreflang="ko" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_ko">한국어</a> · <a lang="vi" hreflang="vi" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_vi">Tiếng Việt</a> · <a lang="id" hreflang="id" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_id">Bahasa Indonesia</a> · <a lang="th" hreflang="th" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_th">ไทย</a> · <a lang="tr" hreflang="tr" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_tr">Türkçe</a> · <a lang="ar" hreflang="ar" dir="rtl" href="https://mrpc.pro/tutorials/console/websocket?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_ar">العربية</a> · <a lang="hi" hreflang="hi" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_hi">हिन्दी</a> · <a lang="bn" hreflang="bn" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_bn">বাংলা</a> · <a lang="ur" hreflang="ur" dir="rtl" href="https://mrpc.pro/tutorials/console/websocket?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rubymt5_ur">اردو</a></p>
</details>

**API Information:**

* **Low-level API:** `MT5Account#on_symbol_tick(symbols) { |tick| ... }` (from the `metarpc_mt5` gem)
* **gRPC service:** `mt5_term_api.SubscriptionService`
* **Proto definition:** `OnSymbolTick` (defined in `mt5-term-api-subscriptions.proto`)

### RPC

* **Service:** `mt5_term_api.SubscriptionService`
* **Method:** `OnSymbolTick(OnSymbolTickRequest) → stream OnSymbolTickReply`
* **Low-level client (generated):** `Mt5TermApi::SubscriptionService::Stub#on_symbol_tick(request, metadata:, return_op:)`

---

## 💬 Just the essentials

* **What it is.** A server stream that fires your block on every price change, on a background thread.
* **Why you need it.** A live feed without polling — drive a dashboard, a trailing stop, or a signal.
* **Sanity check.** `sub.count` climbs while an active symbol trades; `sub.cancel` stops it.

---

## 🎯 Purpose

`on_symbol_tick` is the **real-time price source**. Prefer it over polling [`symbol_info_tick`](../2.%20Symbol_Information/SymbolInfoTick.md) in a loop: lower latency, less load, and it pushes only when something changes.

---

## 🧱 Signature

```ruby
class MetaRPC::MT5::MT5Account
  # `symbols` is a String or Array. Returns a Subscription; call .cancel to stop.
  def on_symbol_tick(symbols, &block) -> MetaRPC::MT5::Subscription
end
```

## 🔽 Input

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `symbols` | `String` or `[String]` | Symbol(s) to subscribe. |
| `&block` | `proc(tick)` | Called per tick. |

## ⬆️ Yielded — `MrpcSubscriptionMqlTick`

| Ruby accessor | Type | Description |
| ------------- | ---- | ----------- |
| `symbol` | `String` | Which symbol. |
| `bid` / `ask` / `last` | `Float` | Prices. |
| `volume` / `volume_real` | `Integer` / `Float` | Tick volume. |
| `time` / `time_utc` | `Timestamp` | Tick time (broker / UTC) — read `.seconds`. |
| `time_msc` / `time_msc_utc` | `Integer` | Milliseconds. |
| `flags` | `Integer` | Change flags bitmask. |

---

## 🧩 Notes & Tips

* **Keep the block short** — it runs on the reader thread; hand heavy work to a `Queue`.
* **Control handle:** `sub.cancel` to stop, `sub.count` for ticks received, `sub.error` for a stored non-`Cancelled` error.
* **Blocking helper:** for "collect for N seconds" use [`MT5Service#each_tick`](../../MT5Service/6.%20Streaming_Methods.md).

---

## 🔗 Usage Examples

### 1) Live bid/ask for a basket

```ruby
sub = acct.on_symbol_tick(%w[EURUSD GBPUSD]) do |t|
  puts format("%-8s %s / %s", t.symbol, t.bid, t.ask)
end
sleep 5
sub.cancel
```

### 2) Count ticks over a window

```ruby
n = 0
sub = acct.on_symbol_tick("EURUSD") { n += 1 }
sleep 3; sub.cancel
puts "#{n} ticks in 3s (sub.count=#{sub.count})"
```

### 3) Track the session high/low

```ruby
hi, lo = -Float::INFINITY, Float::INFINITY
sub = acct.on_symbol_tick("EURUSD") { |t| hi = [hi, t.ask].max; lo = [lo, t.bid].min }
sleep 10; sub.cancel
puts "high #{hi}  low #{lo}"
```

---

## 🔧 Common Patterns

### Hand ticks to a worker via a queue

```ruby
q = Queue.new
sub = acct.on_symbol_tick("EURUSD") { |t| q << t }     # short: just enqueue
Thread.new { loop { tick = q.pop; heavy_process(tick) } }
```

---

## 📚 See Also

* [OnTrade](./OnTrade.md) · [SymbolInfoTick](../2.%20Symbol_Information/SymbolInfoTick.md) — one-shot tick.
* **Friendly layer:** [`MT5Service#subscribe_ticks` / `#each_tick`](../../MT5Service/6.%20Streaming_Methods.md).

---

**Back to:** [Streaming Methods — Overview](./Streaming_Methods.Overview.md) · [MT5Account — Master Overview](../MT5Account.Master.Overview.md)

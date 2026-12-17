# RubyMT5 SDK

> Idiomatic Ruby gem SDK for MetaTrader 5 algorithmic trading automation — a TLS gRPC client for `mt5.mrpc.pro:443` (connect, account summary, quotes, bars, tick streams, orders, history).

[![Docs](https://img.shields.io/badge/docs-RubyMT5-blue.svg)](https://metarpc.github.io/RubyMT5/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

📄 **Full Documentation**: [https://metarpc.github.io/RubyMT5/](https://metarpc.github.io/RubyMT5/)

**Test a connected demo terminal.** [Read the account summary with Ruby over REST](https://mrpc.pro/sdks/ruby?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_en&platform=mt5#request). [Preview the Ruby REST request](https://livecodes.io/?mode=result&config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&htmlAttrs=data-lab%3D%22mt5--ruby%22) without credentials, or run it on your server with your API key and MT5 terminal ID. [Compare broker server latency](https://mrpc.pro/broker-ping?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_en) from Germany and Singapore.

In VS Code, use the [MetaTrader documentation MCP server](https://github.com/MetaRPC/MetaRPC/tree/main/docs-mcp#vs-code) to compare `GET /SymbolInfoTick` in MT5 with `GET /Quote` in MT4 offline. To check a connected demo terminal, use the [read-only Ruby snippet](https://github.com/MetaRPC/MetaRPC/tree/main/editor) `mrpc-mt5`.

[Check five sample quotes in Ruby](https://godbolt.org/clientstate/eyJzZXNzaW9ucyI6W3siaWQiOjEsImxhbmd1YWdlIjoicnVieSIsInNvdXJjZSI6IiMgTWV0YVJQQyB8IFN5bnRoZXRpYyBxdW90ZXMgaW4gaW50ZWdlciBwb2ludHMsIHRpbWVzIGluIG1zLiBObyBhY2NvdW50IG5lZWRlZC5cbmRlZiBjaGVjayhiaWQsIGFzaywgYWdlX21zKVxuICByZXR1cm4gJ2Z1dHVyZScgaWYgYWdlX21zIDwgMFxuICByZXR1cm4gJ3N0YWxlJyBpZiBhZ2VfbXMgPiAyMDAwXG4gIHJldHVybiAnY3Jvc3NlZCcgaWYgYXNrIDwgYmlkXG5cbiAgXCJzcHJlYWQ9I3thc2sgLSBiaWR9XCJcbmVuZFxuXG5bXG4gIFsxMDg0MjAsIDEwODQzMiwgOTgwMF0sIFsxMDg0MjAsIDEwODQzMiwgNzk5OV0sXG4gIFsxMDg0MzIsIDEwODQyMCwgOTkwMF0sIFsxMDg0MjAsIDEwODQzMiwgMTAwMDFdLFxuICBbMTA4NDIwLCAxMDg0MjAsIDgwMDBdXG5dLmVhY2ggZG8gfGJpZCwgYXNrLCB0aW1lfFxuICBwdXRzIGNoZWNrKGJpZCwgYXNrLCAxMDAwMCAtIHRpbWUpXG5lbmRcbiIsImV4ZWN1dG9ycyI6W3siY29tcGlsZXIiOnsiaWQiOiJydWJ5MzM0IiwibGlicyI6W10sIm9wdGlvbnMiOiIifSwic3RkaW4iOiIiLCJhcmd1bWVudHMiOiIifV19XX0=) in Compiler Explorer. See how a stale MT5 tick differs from a crossed quote. Use synthetic data only. [Local code and 16 language guides](https://github.com/MetaRPC/MetaRPC/tree/main/quote-check). [Check a live MT5 tick with OnSymbolTick](docs/MT5Account/7.%20Streaming_Methods/OnSymbolTick.md).

<details>
<summary>Read-only guide in 16 languages</summary>

[English](https://mrpc.pro/sdks/ruby?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_en&platform=mt5#request) · [Русский](https://mrpc.pro/sdks/ruby?lang=ru&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_ru&platform=mt5#request) · [中文](https://mrpc.pro/sdks/ruby?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_zh&platform=mt5#request) · [日本語](https://mrpc.pro/sdks/ruby?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_ja&platform=mt5#request) · [한국어](https://mrpc.pro/sdks/ruby?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_ko&platform=mt5#request) · [Español](https://mrpc.pro/sdks/ruby?lang=es&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_es&platform=mt5#request) · [हिन्दी](https://mrpc.pro/sdks/ruby?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_hi&platform=mt5#request) · [Français](https://mrpc.pro/sdks/ruby?lang=fr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_fr&platform=mt5#request) · [العربية](https://mrpc.pro/sdks/ruby?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_ar&platform=mt5#request) · [Português](https://mrpc.pro/sdks/ruby?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_pt&platform=mt5#request) · [ไทย](https://mrpc.pro/sdks/ruby?lang=th&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_th&platform=mt5#request) · [বাংলা](https://mrpc.pro/sdks/ruby?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_bn&platform=mt5#request) · [اردو](https://mrpc.pro/sdks/ruby?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_ur&platform=mt5#request) · [Tiếng Việt](https://mrpc.pro/sdks/ruby?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_vi&platform=mt5#request) · [Türkçe](https://mrpc.pro/sdks/ruby?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_tr&platform=mt5#request) · [Bahasa Indonesia](https://mrpc.pro/sdks/ruby?lang=id&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rubymt5_id&platform=mt5#request)

</details>

---

## 📦 Installation

The gem is not published on rubygems. Get it from the repository and reference it by path from your `Gemfile`:

```bash
git clone https://github.com/MetaRPC/RubyMT5.git
```

```ruby
source "https://rubygems.org"
gem "metarpc_mt5", path: "/path/to/RubyMT5"
gem "grpc", "~> 1.84.1" if Gem.win_platform?   # Windows: pin to the last version with a prebuilt binary
```

Runtime dependencies: `grpc` (>= 1.60), `google-protobuf` (>= 4.26), `googleapis-common-protos-types`
(>= 1.4); Ruby >= 3.1. `require "metarpc_mt5"` loads the three layers — `MetaRPC::MT5::MT5Account`
→ `MT5Service` → `MT5Sugar` (alias `Client`) — and the generated `Mt5TermApi::*` gRPC messages.
See the [full documentation](https://metarpc.github.io/RubyMT5/) for every method and call signature.

> 🪟 **Windows:** the `grpc` gem ships a prebuilt binary (`x64-mingw-ucrt`) only **through 1.84.1** —
> 1.85.0+ is source-only and needs a full C/C++ build toolchain. Pin it in **your** Gemfile as shown
> above, or `bundle install` will try (and fail) to compile grpc from source.

---

## 🧱 Architecture & first call

RubyMT5 is three decoupled layers — enter at whichever level you need, and drop down when a one-liner is too narrow:

- **`MT5Sugar`** — high-level one-liners (`buy_market`, `close_all_positions`, risk sizing). Alias `Client`.
- **`MT5Service`** — typed facade: plain args in, Ruby Structs out (`Quote`, `Account`).
- **`MT5Account`** — raw gRPC: protobuf in/out, connect/session, reconnect, streaming. Alias `Account`.

```ruby
require "metarpc_mt5"
MT5 = MetaRPC::MT5

mt5 = MT5::MT5Sugar.create("mt5.mrpc.pro", 443, api_key: ENV["MRPC_API_KEY"])
mt5.connect(5057947437, "password", server: "MetaQuotes-Demo")

a = mt5.account_info                 # high: Struct(login, balance, currency, …)
q = mt5.price("EURUSD")              # mid (via sugar): Quote(bid, ask, spread)
r = mt5.buy_market("EURUSD", 0.01)   # trade — returns OrderSendData; 10009 = done
puts "#{a.balance} #{a.currency} · #{q.bid}/#{q.ask} · #{r.returned_code}"

mt5.service   # reach the typed facade   (MT5Service)
mt5.account   # reach the raw gRPC layer (MT5Account)
```

See the [full docs](https://metarpc.github.io/RubyMT5/) for every method, and the [Project Map](https://metarpc.github.io/RubyMT5/All_Guides/PROJECT_MAP/) for how the layers fit together.

---

## 🏃 How to Run Examples

**Why does copying 0.03 lots at 1.5× fail on a 0.01 step?** Run a Ruby check without credentials or orders. [English](docs/All_Guides/SDK_Ecosystem.md) · [Español](docs/All_Guides/SDK_Ecosystem.es.md) · [日本語](docs/All_Guides/SDK_Ecosystem.ja.md) · [Português do Brasil](docs/All_Guides/SDK_Ecosystem.pt-BR.md)

Clone the repository, install, and run. The quickstart connects to a **demo account**, so it needs an
API key **and** a login / password / server:

```bash
git clone https://github.com/MetaRPC/RubyMT5.git
cd RubyMT5
bundle install

# quickstart.rb — pass the API key as ARGV[0] or MRPC_API_KEY; login/password/server via env:
MRPC_API_KEY=your_api_key MT5_LOGIN=5057947437 MT5_PASSWORD=your_password MT5_SERVER=MetaQuotes-Demo \
  bundle exec ruby examples/quickstart.rb

# the interactive demo suite (15 demos across all three layers):
ruby examples/demos/main.rb          # menu
ruby examples/demos/main.rb 6        # run demo 6 (sugar basics) directly
```

```powershell
# Windows PowerShell:
$env:MRPC_API_KEY="your_api_key"; $env:MT5_LOGIN="5057947437"
$env:MT5_PASSWORD="your_password"; $env:MT5_SERVER="MetaQuotes-Demo"
bundle exec ruby examples/quickstart.rb
```

> Demo credentials (login / password / server) come from the MetaRPC Portal or the one-click
> **[$1 demo in the MT5 Client API Explorer](https://mrpc.pro/explorer/mt5-client)**. The demos can also
> read `examples/demos/config/config.json` instead of env vars.

---

## 🔑 API Key & Authentication

Connecting to MetaRPC production endpoints (`mt5.mrpc.pro:443`) requires an API key:

1. **Sign Up**: Create an account for free at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_signup&utm_content=rubymt5_en).
2. **Copy your key**: It's **provisioned automatically** — nothing to generate. Open the [MT5 Client API Explorer](https://mrpc.pro/explorer/mt5-client) (or the [Portal](https://mrpc.pro/my)) and copy the key shown at the top. For a keyless first look you can also pass the literal value `"TRIAL"`.
3. **Use it**: Pass the key to `MT5Sugar.create("mt5.mrpc.pro", 443, api_key: ...)`, or set the `MRPC_API_KEY` environment variable.

---

## 🆔 Automatic Account ID & Authentication

MetaRPC endpoints route calls using a terminal session identifier (`id`):
- When connecting via `Connect` / `ConnectEx`, the server automatically generates and returns a session GUID (`terminalInstanceGuid`).
- The SDK automatically captures this session ID and attaches both the `id` and `APIKey` headers on all subsequent calls (`AccountSummary`, `OrderSend`, streaming, etc.) — no manual `GetId` or `curl` calls required.
- Pass your API key directly to the Account/Client constructor or via the `MRPC_API_KEY` environment variable.

## 🌐 Production Endpoints

| Environment | Host | Port | Protocol |
| :--- | :--- | :--- | :--- |
| **Production** | `mt5.mrpc.pro` | `443` | TLS / gRPC |
| **Direct API UI (Swagger)** | `https://mt5.mrpc.pro/apiui` | `443` | HTTPS |
| **Portal Dashboard** | `https://mrpc.pro/my` | `443` | HTTPS |
| **Registration / API Key** | `https://mrpc.pro/signup` | `443` | HTTPS |

---

## 📄 Documentation & Guides

Explore comprehensive documentation at [https://metarpc.github.io/RubyMT5/](https://metarpc.github.io/RubyMT5/):
- 🚀 **Quick Start & First Project**
- 🔑 **Authentication & API Keys**
- 📡 **Live Market Data & gRPC Streaming**
- 💼 **Account Management & Order Execution**
- 📊 **Return Codes & Error Handling Reference**

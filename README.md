# FakeWatch Crypto Phishing and Impersonation Check

## Short public summary

FakeWatch is a Telegraph Season II miner for `URL_SAFE_GENERAL`. It gives personal agents and payment tools a domain reputation check before they open a crypto link or approve a payment. It combines phishing feeds, known project domains and lookalike detection to return **Safe**, **Suspicious**, **Malicious** or **Unknown**, with a short explanation. The miner was verified in a paid Telegraph test, and Praman Desk independently integrated the free public API.

The [miner manifest](fakewatch-url-safe.yaml) identifies the miner as `fakewatch-url-safe`, with manifest ID `42420`. Use registration ID `5280` for current direct requests. See the [public API reference](https://fakewatch.pro/tools/url-check-api).

## Demo video

[Watch or download the 2:32 demo](FakeWatch-Telegraph-Season-II.mp4). It shows the paid Telegraph request and the Praman Desk integration.

## How to run it

1. Open the [free URL check example](https://fakewatch.pro/api/v1/url-safe?url=https%3A%2F%2Fapp.uniswap.org). No account or wallet is required. The expected verdict for this example is `Safe` with `detections: 0`.
2. To test the registered miner, use a testnet wallet funded for a payment option advertised by the node. Send a direct request:

   ```http
   POST https://devnode.telegraphprotocol.com/engine/v1/ask/5280
   Content-Type: application/json

   {"intent":"URL_SAFE_GENERAL","params":{"url":"https://app.uniswap.org"}}
   ```

3. An unsigned request returns HTTP 402 with a payment challenge. The quote checked on 4 December 2026 was 0.01 test USDC. Use the network, asset and price in the current challenge. See [Anjoman's payment guide](https://anjoman.ai/docs/using/x402-inference).

FakeWatch evaluates the domain's reputation without opening the submitted page. An `Unknown` verdict means there is insufficient evidence to classify the domain.

## Evidence

- [Telegraph registration 5280](https://devnode.telegraphprotocol.com/api/miners/5280) serves `URL_SAFE_GENERAL`. The [registered manifest](https://fakewatch.pro/static/telegraph/fakewatch-url-safe.yaml) is hosted on FakeWatch.
- In the project-funded direct test on 16 November 2026, FakeWatch returned HTTP 200, `Safe` for `app.uniswap.org`, and zero detections. The [0.01 test USDC settlement](https://sepolia.etherscan.io/tx/0x42765347e8b36a56b3c606c4db1716b1b014f1d6b87389d82625da0705d92bac) was confirmed on Ethereum Sepolia.
- [Praman Desk's deployed bridge](https://praman-desk.vercel.app/api/bridge/fakewatch?domain=unisvvap.org&vendor=Stripe%2C+LLC) returned `BLOCKED_PHISHING` and included FakeWatch's `Malicious` verdict with ScamSniffer attribution. This external integration uses the free FakeWatch API.

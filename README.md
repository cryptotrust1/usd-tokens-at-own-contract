# US dollar tokens held by their own token contracts

Four CSV files built from public blockchain data.

- balances: what 76 dollar-pegged tokens hold at their own contract address on Ethereum, BNB Chain, Polygon, TRON, Arbitrum, Optimism, Base and Avalanche, read on 27 December 2026. The 32 tokens with a balance and a price between $0.97 and $1.03 hold $32,055,227 together.
- usdt_burns: 79 events in which USDT held by the USDT contract was destroyed (Ethereum since December 2018, TRON since June 2020).
- usdt_tron_repayments: 87 repayments on TRON, each exactly 90% of an earlier transfer to the contract.
- usdt_sent_by_year: USDT sent to the contract per year, 2022 to 2026.

Limits: a transfer to the contract is not always a mistake; Solana and smaller networks are not included; repayments to another address would not show up.

Author: Marcus Richardson, AceChange. AceChange is a crypto swap service; this is its own data.
Method and source: https://www.acechange.io/sent-usdt-to-contract-address/
License: CC BY 4.0. Name AceChange as the source.

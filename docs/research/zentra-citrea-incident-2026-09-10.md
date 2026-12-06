# Zentra Finance / Citrea incident review — 2026-09-10

Status: research / not canonical
Issue: #409
Successor review: 2026-12-07 (supersedes the staging note in #410; #410 is left open and untouched)

This note does not change canonical platform/event/evidence/outcome data. It records the incident boundary, the follow-up reporting located since the original staging note, unsupported claims, and the evidence gate that still applies before any canonical mutation.

## Verified scope

Zentra Finance describes itself as a decentralized/native money market on Citrea using Aave V3 architecture, with supply/borrow/yield markets including ctUSD.

On 2026-09-09, Citrea stated that it temporarily paused bridging for ctUSD, USDC, USDT, WBTC, and CTR following a security incident at third-party application Zentra Finance. Citrea stated that the pause was precautionary and that Citrea protocol and bridge contracts were not affected. Funds outside Zentra Finance were stated not to be at risk.

On 2026-09-10, Citrea stated that bridging had resumed for those assets after review. Solver-based routes were still returning progressively. Citrea also stated that the Zentra team had identified the root cause and contained the incident by pausing its contracts.

Citrea said a separate follow-up would cover ecosystem-wide impact, including the ctUSD Earn Vault and next steps for affected depositors. No such follow-up was located in the 2026-12-07 review.

## Follow-up located since the original staging note

The following points come from secondary reporting of Zentra's 2026-09-11 post-mortem and from independent security analysis. The primary post-mortem text itself has not been captured into this repository, so these points are staged research, not canonical findings:

- Zentra's post-mortem reportedly put the incident at 2026-09-09 12:59:37 UTC, affecting the ctUSD reserve on Citrea Mainnet, with losses estimated at approximately US$143,000 and the associated transaction identified as `0x9ac5df7e93988cd977e4b1b0564f559ec3096db2fe1abdd97e45c348e3074aa1`.
- Zentra reportedly paused its lending markets, traced the funds to a specific wallet, offered a negotiable bounty for their return, and set a response deadline of 2026-09-14 12:00 UTC, after which technical, on-chain, and legal measures were said to be possible.
- Independent analysis attributes the exploit to the `repayWithATokens` path in Zentra's modified Aave V3 core: a safeguard capped the receipt-token burn at the caller's balance while the full debt was still cleared, so roughly 140,000 ctUSD of debt was erased against a burn of about 50 zctUSD and the collateral was withdrawn whole.
- Tracker reporting as of 2026-09-15 said no return of funds had been reported after the 2026-09-14 deadline, and that Zentra planned a temporary proportional reduction of about 10.2% to zctUSD holder balances. Completion of that adjustment, any compensation, and any formal market reopening were not confirmed in the 2026-12-07 review.

## CYA candidate interpretation

Zentra is in CYA scope as a DeFi lending / money-market platform.

Candidate record work:

- new Zentra Finance platform entity, subject to duplicate/canonical identity review (no Zentra record exists on current main as of 2026-12-07)
- security incident / protocol-pause event chain
- Citrea bridge pause/reopen as external ecosystem context, not as a Zentra loss amount
- depositor / lender outcome remains unresolved
- ctUSD Earn Vault impact remains unresolved

## Claims not currently supported

Do not yet assert:

- a final, primary-sourced loss amount (the approximately US$143,000 figure is secondary reporting of Zentra's estimate)
- bad debt amount beyond the reported reserve impact
- depositor principal loss as a settled outcome
- reimbursement amount or status
- protocol insolvency
- permanent shutdown
- stablecoin depeg or backing impairment
- completion of the reported zctUSD balance adjustment or of any compensation plan

## Sources

Primary/product source:

- https://zentra.finance/

Citrea statement mirrors / secondary corroboration:

- https://www.gate.com/en-us/news/detail/citrea-suspends-cross-chain-bridging-for-ctusd-usdc-usdt-wbtc-ctr-over-17866949
- https://panews.io/newsflash
- https://www.kucoin.com/news/flash/citrea-resumes-cross-chain-services-for-ctusd-usdc-usdt-wbtc-and-ctr

Post-mortem reporting and independent analysis (added 2026-12-07):

- https://www.kryptonews.com/2026/09/11/zentra-finance-reports-143k-exploit-affecting-ctusd-reserve/
- https://nexusmutual.io/blog/onchain-security-roundup-sep-7-14
- https://itokenly.com/hacks/zentra-finance-ctusd

Operator-provided evidence:

- screenshot of Citrea's 2026-09-09 X statement supplied in project conversation (not a public URL; not sufficient as canonical evidence on its own)

## Next gate

Before canonical mutation, capture either Zentra's own incident statement/postmortem or Citrea's promised impact update as a primary source, confirm the depositor outcome (adjustment completion, compensation, market status), then map the supported facts into the current CYA platform/event/evidence/outcome schema and run the repository's normal validation and review process.

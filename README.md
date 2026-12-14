# ClaimCheck

Consensus fact-checking for public claims, built on GenLayer.

**Live contract (Studio Next, chain 61997):**
`0x10740C57469F90D7760aBa17dbb359dD4704c8f5`
([explorer](https://explorer-studio-dev.genlayer.com/address/0x10740C57469F90D7760aBa17dbb359dD4704c8f5))

## Problem

Public claims spread faster than corrections. A screenshot of a
"fact-check" can be faked, edited, or deleted, and a single moderator's
verdict is just another opinion. Readers need a neutral, reproducible
record: what was claimed, what live source was consulted, and what
verdict independent validators agreed on.

## How it works

1. Anyone submits a claim plus one or two source URLs in the web app.
2. GenLayer validators fetch the live sources; an LLM judges under
   consensus whether they **SUPPORT**, **REFUTE**, or are
   **INSUFFICIENT** for the claim, with confidence and reasoning.
3. The full record is stored on-chain under a sequential id.
4. Anyone can **challenge** a record with a counter-source; the
   re-judgment is appended, never overwriting the original verdict.

Source content is fenced as untrusted data against prompt injection;
validators must agree on the verdict label.

## Verified on-chain

- Deploy tx `0x0536e89986a6fbef0f1a09128fb464a5ba9e1af1d54083677bd680abd2430d0a` (ACCEPTED)
- First check tx `0x056e6f8ec594f36fe40855e94bdf8949420afc6f7828f3f565cba5f71625a50e`:
  claim about GenLayer's LLM-validator consensus vs genlayer.com →
  **SUPPORTED**, confidence 82.

## Run locally

No build step. Serve the folder with any static server, e.g.
`python3 -m http.server`, then open `index.html`. Reads call the
Studio Next RPC (`gen_call`) directly from the browser; writes connect
an EVM wallet, add/switch to chain 61997, and submit through the
ConsensusMain `addTransaction` entrypoint with a test-GEN fee deposit
(no asset transfer). The page tracks the full lifecycle:
wallet confirm → PENDING → PROPOSING/COMMITTING → ACCEPTED → FINALIZED.

## Files

- `contract.py` — the intelligent contract (one class, pinned runner)
- `index.html` — single-page app with a hand-written GenLayer RPC +
  wallet client (calldata codec, RLP, fee-aware `addTransaction` ABI)
- `logo.png` — project logo

Hosted Studio state is not guaranteed permanent; the contract can be
redeployed as-is to Studionet/Bradbury from `contract.py`.

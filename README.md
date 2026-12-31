![RalphX](./banner.svg)

# RalphX

**Read-only agents for X Layer, with locally verifiable permission records.**

[Explore RalphX](https://ralphxagents.com/) · [Open Agent Desk](https://ralphxagents.com/app/) · [Verify a record](https://ralphxagents.com/#verify) · [Follow on X](https://x.com/RalphXagents)

**$RALPHX · X Layer · Chain ID 196**

```text
0x9d611d1ef54482c51c541995ae5a3cf4987dee22
```

RalphX helps you follow network activity, monitor a public wallet and inspect the permissions you gave a block reader. You can try these tools without connecting a wallet or sharing a private key.

## Try a one-minute session

1. Open [Block Reader](https://ralphxagents.com/#work) and register an agent in your browser.
2. Choose one minute and grant access. The reader checks X Layer for a new block every three seconds.
3. Revoke access before the minute ends. Export the signed JSON before refreshing the tab.
4. Open [Record Verifier](https://ralphxagents.com/#verify) and select the file. Compare the last recorded event with the action you took.

The same file can be checked with the [command-line verifier](https://github.com/ralphxagents/ralphx#verify-an-exported-journal). You can do that after the original browser session has ended.

## Explore the alpha

| Tool | What you can do |
| --- | --- |
| [Transaction Map](https://ralphxagents.com/) | Select a dot to pause the feed and inspect a transaction hash from a sampled block. |
| [Network Pulse](https://ralphxagents.com/#work) | Compare transaction counts with gas utilization across recent samples. |
| [Block Reader](https://ralphxagents.com/#work) | Set a time limit, read public block data and revoke access early. |
| [AI Block Analysis](https://ralphxagents.com/#work) | Request a short explanation of a recent block and check the height it refers to. |
| [Wallet Watch](https://ralphxagents.com/app/) | Set an OKB threshold, review observed outgoing transfers and request a summary. |
| [Record Verifier](https://ralphxagents.com/#verify) | Check the signatures in a Block Reader export on your device. |

## Two different lifetimes

**Block Reader runs in a browser tab.** The tab holds a temporary signing key. Refreshing clears that key and the in-memory history. An exported file preserves the signed events for later inspection.

**Wallet Watch runs on a server.** Close the tab and the worker can continue checking the address until the monitor stops or expires. Return in the same browser profile to review results. Clearing site data can remove your access to the workspace.

Wallet Watch covers successful top-level outgoing native transfers with a destination. Token transfers and internal movements are outside its current scope. Check the last processed block when interpreting gaps.

## What the signatures cover

Block Reader signs permission events with **SLH-DSA-SHA2-128s**. Each entry links to the prior history. A verifier checks the sequence against the public key included in the export.

A valid file can be an older copy. For example, an export made before revocation can still pass verification after you revoke access. Keep a trusted copy of the latest record if you need to compare versions.

These signatures cover the permission journal. Wallet transactions, monitoring results and AI responses have separate trust assumptions.

## For developers

| Repository | Start here |
| --- | --- |
| [ralphx](https://github.com/ralphxagents/ralphx) | Understand the journal format, run a local verification and inspect how events are linked. |
| [app](https://github.com/ralphxagents/app) | Build the public site, Agent Desk or standalone evaluation dashboard. |
| [gateway](https://github.com/ralphxagents/gateway) | Run the API tests and inspect the monitor, access checks and usage limits. |
| [contracts](https://github.com/ralphxagents/contracts) | Explore the separate Solidity permit simulation. |

## Research and roadmap

The current alpha enforces permissions in the application. The [onchain permit experiment](https://github.com/ralphxagents/contracts) explores how contracts could enforce usage limits and revocation. It uses a different message format from the browser journal.

Other directions under consideration include combining time and request limits, and handing observations from one specialized agent to another for review. These are design proposals. The [roadmap](https://ralphxagents.com/#process) covers the next permissioning work.

## Feedback

Open an issue in the repository closest to the problem. Include the steps you took, the expected result and any relevant public block height. Remove credentials, workspace tokens and private configuration from screenshots and logs.

# Tutorial: Use Fiber Hosted LSP Without a Local Node

This tutorial walks through a Hosted LSP payment on **devnet**: register as a tenant, open a private channel, and send or receive about 1 CKB. The path uses the community TypeScript SDK, so the app does not run a Fiber node on the user's device.

For native wallets, use the official Rust crate and the draft wallet guide linked at the end. This page does not repeat that guide.

---

## Version and status

These steps pin [Fiber v0.11.0-rc1](https://github.com/nervosnetwork/fiber/releases/tag/v0.11.0-rc1) to match the draft official guides in [fiber-docs#140](https://github.com/nervosnetwork/fiber-docs/pull/140) and the community TypeScript SDK `fiber-lsp-sdk@0.1.1`. Use this path on **devnet or testnet only**. The stable [v0.10.1](https://github.com/nervosnetwork/fiber/releases/tag/v0.10.1) release does not include Hosted LSP. [v0.11.0-rc2](https://github.com/nervosnetwork/fiber/releases/tag/v0.11.0-rc2) is a later release candidate; RPC types and LSP APIs may change between RCs. Do not use this path on mainnet or with funds you are not prepared to lose.

Until [fiber-docs#140](https://github.com/nervosnetwork/fiber-docs/pull/140) is merged, the live docs site does not have Hosted LSP pages. This tutorial links to the tagged Fiber guide and to draft pages on that PR. After the PR merges, the official `www.fiber.world/docs` URLs can replace those GitHub links.

---

## What You Will Do

- Register a wallet as an LSP **tenant**.
- Open a **private channel** to the LSP's public trampoline node, funded from a CKB wallet the app controls.
- Send or receive about **1 CKB** on devnet, and confirm the payment from local, verified state — not from a pending status alone.

---

## Concepts You Will Learn

- **Key roles.** The LSP runs a public trampoline node and the tenant's channel and payment logic. The wallet keeps the root key and channel signing keys on the client and signs updates locally. The LSP holds a separate tenant node key for protocol identity; that key cannot authorize the wallet's channel updates.
- **Tenant token vs operator token.** The wallet signs a registration proof. An operator-controlled endpoint submits it and returns a tenant access token. Ship only the registration endpoint to the app. Never put the operator token in a wallet or client you distribute. Later tenant RPCs use the tenant token as `Authorization: Bearer <tenant-token>`.
- **Pending is not paid.** If the wallet is offline, the LSP may buffer an incoming payment for a limited time. A buffered or `Received` payment is not a receipt. If the wallet cannot settle in time, the payment can fail.
- **Independent CKB checks.** The app must verify funding and settlement against a CKB source it trusts independently of the LSP.
- **Open the channel first.** The wallet must open the private channel before it can receive payments. This is not a Lightning just-in-time (JIT) channel. To send, the wallet needs balance on its side of the channel. To receive, the trampoline side needs enough inbound liquidity.

Read the official [Hosted LSP guide](https://github.com/nervosnetwork/fiber/blob/v0.11.0-rc1/docs/lsp.md) or the shorter [draft concept page](https://github.com/joii2020/fiber-docs/blob/dev.lsp-1/content/docs/concept/liquidity/hosted-lsp.mdx) if you want more protocol detail.

---

## Prerequisites

- Node.js 24 or later
- Access to a Hosted LSP that is running Fiber v0.11.0-rc1: a shared devnet or testnet LSP from the organizers, or a node you run yourself (see the [appendix](#appendix-if-you-are-running-the-lsp-yourself))
- The LSP's tenant RPC URL, optional WebSocket URL, and **verified** public node key, plus the matching network and script configuration
- A CKB wallet that can fund the channel on devnet
- A CKB RPC or indexer you trust independently of the LSP

You do **not** need to run a Fiber node in the app for this main path.

---

## Step 1: Install the TypeScript SDK

`fiber-lsp-sdk` is a community package maintained by `joii2020`. It is not an official Fiber or Nervos SDK. Install the version that targets Fiber v0.11.0-rc1:

```bash
npm install fiber-lsp-sdk@0.1.1
```

Follow the project's [integration guide](https://github.com/joii2020/fiber-lsp-sdk-ts/blob/ea859f95095a812160da0c9ca8972baea90b8370/docs/integration.md), [中文接入指南](https://github.com/joii2020/fiber-lsp-sdk-ts/blob/ea859f95095a812160da0c9ca8972baea90b8370/docs/integration-zh.md), or [local devnet example](https://github.com/joii2020/fiber-lsp-sdk-ts/blob/ea859f95095a812160da0c9ca8972baea90b8370/examples/README.md) for storage, chain adapters, and the confirmation callback. The snippets below are shortened from that integration guide.

Your app supplies:

- LSP configuration (`rpcUrl`, `nodePublicKey`, and `network`) from a trusted source
- A backend or organizer endpoint that sends the signed registration proof to the LSP
- An independently trusted CKB data source
- A CKB wallet for channel funding
- Persistent signer storage
- A callback that asks the user to approve operations

---

## Step 2: Register as a Tenant

Create one SDK instance and one persistent store per app user. Call `setup()` so the SDK can build a registration proof, then send that proof to the operator-controlled registration endpoint. The endpoint uses the operator token on the server and returns the tenant record, tenant access token, and expiry.

```ts
import { BrowserStorage, FiberLspEvent, fiberlsp } from 'fiber-lsp-sdk';

const storage = new BrowserStorage({
  name: `fiber-lsp-${userId}`,
  onUnlock: ({ reason }) => requestStoragePassword(reason),
});
const lsp = new fiberlsp({ storage, chain, onConfirm: confirmOperation });

const tenant = await lsp.setup({
  fiberLsp: { rpcUrl, nodePublicKey, network },
  registration: { register: registerTenantThroughBackend },
});
const client = lsp.createClient(tenant.tenantId);
```

Save `tenant.tenantId` so you can restore the session later. Subscribe to channel and payment events before you open a channel or create an invoice. See the [integration guide](https://github.com/joii2020/fiber-lsp-sdk-ts/blob/ea859f95095a812160da0c9ca8972baea90b8370/docs/integration.md#register-a-tenant-and-create-a-client) for the `chain`, `confirmOperation`, and `registerTenantThroughBackend` contracts.

---

## Step 3: Open a Private Channel

Open a private channel to the LSP's public trampoline node. The funding wallet approves the terms and signs only the inputs it controls. The SDK is responsible for checking the opening commitment before the wallet signs the funding transaction.

```ts
const opening = await client.openChannel({ wallet });
```

Use the returned record, and later `ChannelChanged` events, to track progress. Enable payments only when the record has a `channelId` and `ready === true`. At that point the node has reported the channel as ready, and the SDK has verified the on-chain funding transaction and the local recovery signature.

If opening is interrupted and the result has `needsWallet: true`, call `openChannel({ wallet })` again with the same wallet to resume. Do not change the terms or start a new signer just because a response was lost.

To receive later, confirm that the trampoline side has enough inbound liquidity. A channel funded only from the wallet side does not give you inbound capacity.

---

## Step 4: Send or Receive About 1 CKB

Use two registered tenants, each with a ready channel, if you want to complete a payment end to end. The integration guide uses **1 CKB**, or `100_000_000n` shannons.

The receiver creates an invoice on its ready channel. The payer pays that invoice on its own ready channel:

```ts
const { invoice } = await receiver.createInvoice({
  channelId: receivingChannelId,
  amount: 100_000_000n,
});

const payment = await payer.payInvoice({
  channelId: sendingChannelId,
  invoice,
  maxFee: 1_000_000n,
});
```

Keep the receiver's client running until signing and settlement finish. `complete === true` only means the SDK has finished processing the record locally. Successful, failed, and expired records can all reach that state. Confirm success by checking both `complete === true` and `status`: the payer should see `status === 'Success'`, and the receiver should see `status === 'Paid'`.

Do not treat `Received`, a buffered incoming payment, or a successful RPC accept as a paid invoice. If the request times out or the app restarts, look up the original payment hash before sending another payment.

---

## Next Steps

- Follow the full [TypeScript integration guide](https://github.com/joii2020/fiber-lsp-sdk-ts/blob/ea859f95095a812160da0c9ca8972baea90b8370/docs/integration.md) for session restore, confirmation, and error handling.
- If you are building a native wallet, use the official Rust [`fiber-lsp-sdk` crate](https://github.com/nervosnetwork/fiber/tree/v0.11.0-rc1/crates/fiber-lsp-sdk) and the [draft wallet guide](https://github.com/joii2020/fiber-docs/blob/dev.lsp-1/content/docs/build/sdk/hosted-lsp.mdx).
- Review [resources.md](../resources.md) for related tools. [fiber-lab](https://github.com/joii2020/fiber-lab) is a community devnet CLI reference. Check it against the SDK revision you use. Do not copy a flow that signs funding before the wallet verifies the opening commitment, or a chain adapter that cannot return CKB median time. Its pause-and-resume scenario does not establish cross-process payment recovery.
- Return to [onboarding.md](../onboarding.md) if you still need the default “run your own node” path.

---

## Appendix: If You Are Running the LSP Yourself

If the organizers give you a shared Hosted LSP, skip this appendix and start from their RPC URL, WebSocket URL, and verified public node key.

If you have to run the service yourself, follow the official [Hosted LSP guide](https://github.com/nervosnetwork/fiber/blob/v0.11.0-rc1/docs/lsp.md) and the [draft operator page](https://github.com/joii2020/fiber-docs/blob/dev.lsp-1/content/docs/operate/hosted-lsp.mdx) for Fiber v0.11.0-rc1. In short, you will:

- download or build `fnn` from [v0.11.0-rc1](https://github.com/nervosnetwork/fiber/releases/tag/v0.11.0-rc1) with the `lsp` feature enabled
- add `lsp` to the node services and RPC modules, keep the built-in watchtower enabled, and configure Biscuit keys so the node can authenticate operator and tenant tokens
- expose a registration endpoint that holds the **operator** token and calls `lsp_register_tenant`; wallets send only a signed proof to that endpoint

Do not start a hackathon app by embedding operator keys in the client. Generate and store those keys only on the operator side.

---

*Last updated: 2026-12-04*

# Partnerchain reference implementation

Welcome to the partnerchain-reference-implementation wiki!

The [repository](https://github.com/txpipe-shop/partnerchain-reference-implementation/tree/main) contains a reference implementation of a Substrate partnerchain that can be used by developers in the ecosystem as blueprint / example to build their own specific chains. The project involves building a fully functional partnerchain within the context of a particular use-case.

In this Tutorial, we will walk you through all the steps necessary to customize a generic Substrate
node into a Partnerchain node with use-case specific features.
 
The material presented here is a streamlined version of the info detailed at the [Dev Activity
Logs](https://github.com/txpipe-shop/partnerchain-reference-implementation/tree/main/docs/dev_logs) ([node customization](https://github.com/txpipe-shop/partnerchain-reference-implementation/blob/main/docs/dev_logs/initial_customizations.md), [Partner Chains SDK
integration](https://github.com/txpipe-shop/partnerchain-reference-implementation/blob/main/docs/dev_logs/partner_chain_integration.md), and [Use case application](https://github.com/txpipe-shop/partnerchain-reference-implementation/blob/main/docs/dev_logs/use_case_implementation.md)).

## Summary

This reference implementation takes Substrate's very basic [minimal
template](https://github.com/paritytech/polkadot-sdk-minimal-template) and shows how to: 

- add a custom ledger (eUTxO using Griffin);
- set up consensus (Aura) and finality (GRANDPA) algorithms;
- integrate the Partner Chains (PC) SDK; and
- set up an application (Asteria).

We hope that the guide presented here helps you to set your particular use-case.

## Index

- [Node customization](https://github.com/txpipe-shop/partnerchain-reference-implementation/wiki/Node-customization) contains the following sections:

  - [Installing the ledger](https://github.com/txpipe-shop/partnerchain-reference-implementation/wiki/Node-customization#installing-the-ledger) explains the process of adding the Griffin
    ledger. This requires extensive editing of the runtime, which is detailed in [Runtime
    sources](https://github.com/txpipe-shop/partnerchain-reference-implementation/wiki/Node-customization#modifications-at-the-runtime-sources). The node client requires fewer modifications, which are detailed in
    [Node Sources](https://github.com/txpipe-shop/partnerchain-reference-implementation/wiki/Node-customization#modifications-at-the-node-client-sources).

  - [Partnerchain integration](https://github.com/txpipe-shop/partnerchain-reference-implementation/wiki/Partnerchain-integration) explains how to integrate the PC SDK
    into our node; in particular, that it can be used without relying on FRAME pallets.

  - [Use-case application](https://github.com/txpipe-shop/partnerchain-reference-implementation/wiki/Use%E2%80%90case-application) gives broad hints on how to integrate your
    application to a modified node.

- [Operating instructions](https://github.com/txpipe-shop/partnerchain-reference-implementation/wiki/Operating-instructions) indicates how to setup the node to work
  as a partner chain, and details how to

  - [run an example on devnet](https://github.com/txpipe-shop/partnerchain-reference-implementation/wiki/Operating-instructions#example-with-devnet), and

  - use our adaptation of the [Asteria game](https://github.com/txpipe-shop/partnerchain-reference-implementation/wiki/Game-usage).

- [Troubleshooting](https://github.com/txpipe-shop/partnerchain-reference-implementation/wiki/Troubleshooting) addresses some common pitfalls while editing and building
  Substrate nodes.

| Next                                        | Up                             |
|---------------------------------------------|--------------------------------|
| [Node customization](https://github.com/txpipe-shop/partnerchain-reference-implementation/wiki/Node-customization) | [Home](https://github.com/txpipe-shop/partnerchain-reference-implementation/wiki) |

<!-- Local Variables: -->
<!-- mode: Markdown -->
<!-- ispell-local-dictionary: "american" -->
<!-- fill-column: 100 -->
<!-- End: -->

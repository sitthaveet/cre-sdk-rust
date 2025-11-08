# Chainlink CRE Rust SDK Development

This project is a **Rust SDK for Chainlink CRE (Runtime Environment)** that compiles workflows to WebAssembly.

## Project Context

### What is Chainlink CRE?
The Chainlink Runtime Environment enables decentralized workflows that combine:
- Off-chain computation (API calls, data processing)
- On-chain execution (smart contract interactions)
- Multi-node consensus (reliable data aggregation)

### Project Goal
Build a Rust SDK that:
1. Compiles directly to WASM (`wasm32-wasip1`)
2. Interfaces with the CRE Go host runtime via FFI
3. Provides equivalent functionality to the GO SDK and Typescript SDK
4. Enables developers to write workflows in Rust

## Existed Documentations on Chainlink Runtime Environment

Chainlink has already have documentation for Typescript SDK
https://docs.chain.link/cre/llms-full-ts.txt

And documentation for GO SDK
https://docs.chain.link/cre/llms-full-go.txt


## Architecture Overview

### Compilation Pipeline
```
Rust Workflow Code
    ↓
cargo build --target wasm32-wasip1
    ↓
WebAssembly Binary
    ↓
Deploy via CRE CLI
    ↓
Runs on Chainlink DON (Decentralized Oracle Network)
```
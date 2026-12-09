# Project Overview

## What is ChainOps?

An open-source DevSecOps platform for Solidity smart contracts. It covers the lifecycle from a GitHub commit through build, test, security scan, release approval, deployment, registration and monitoring.

**Goal:** make every deployed contract traceable to its source commit, validated artifact, security findings, approval and deployment transaction.

## End-to-end journey

1. A user signs up, creates or joins an organization and creates a project (a wizard in the web app).
2. The project connects a GitHub repository through the install's GitHub App and configures a pipeline. The release branch is `main`.
3. A verified webhook or a manual trigger creates a run for an exact commit SHA.
4. An isolated, rootless-Docker runner checks out the code and runs Build, Test and Slither, then the Policy stage.
5. **One approval** on the run (by a person or by the system under a project rule) releases it toward deployment.
6. The deployment goes to **local Hardhat** or **Sepolia**. Only the worker's submit handler signs transactions.
7. The result is confirmed and recorded in the **Contract Registry** with the transaction and address.
8. A watcher indexes contract activity and raises alerts when rules match; notifications go to the right members.
9. Every step writes an audit event.

## Audiences

- **Developers:** repositories, runs, reports, deployment requests.
- **Approvers / project managers:** review evidence, approve or reject, set governance rules.
- **Organization admins:** projects, members, roles, invitations.
- **Operations users:** contracts, alerts, history, subject to permissions.

## Boundaries

ChainOps does not replace GitHub, run its own blockchain or act as a wallet or exchange. It coordinates established tools (Hardhat, Slither, EVM RPC) around smart contracts.

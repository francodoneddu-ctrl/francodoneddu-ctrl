# Francesco Doneddu

### Solidity Security & Verification

I build reproducible security-testing evidence for Solidity smart contracts: written specifications, Foundry tests, fuzzing, invariant checks, mutation testing, and CI workflows.

My focus is making the verification process clear and repeatable. Test coverage and passing tests are useful evidence, but they do not prove that a contract is secure or replace an independent audit.

## Portfolio

- **[MilestoneEscrow Verification](https://github.com/francodoneddu-ctrl/milestone-escrow-verification)** — ETH milestone escrow with a written specification, Foundry test suites, invariant tests, mutation checks, and GitHub Actions.
- **[WalletGuard](https://github.com/francodoneddu-ctrl/walletguard)** — offline pre-signing analyzer for EIP-7702 authorizations: fail-closed verdicts, allowlist bound to chain, address and runtime codehash, 204 tests and a local Anvil Prague demo (27/27). Research demonstrator, not audited.
- **[EIP-7702 EOA Lab](https://github.com/francodoneddu-ctrl/eip7702-eoa-lab)** — local research scripts and notes exploring assumptions about externally owned accounts after EIP-7702.
- **[Services and evidence](https://francodoneddu-ctrl.github.io/)** — service overview, methodology, case study, and links to reproducible evidence.

## Services

- Specification and test-coverage review of existing Solidity contracts (test-focused, not a full audit)
- Foundry unit, integration, fuzz, and invariant testing
- CI setup and reproducible verification artifacts

## Contact

For a scoped project enquiry: [solidity.verify@icloud.com](mailto:solidity.verify@icloud.com)

## Scope and limitations

MilestoneEscrow is a portfolio project developed with AI assistance and reviewed by me. It has not been independently audited, is not suitable for production, and has never been deployed. The EIP-7702 lab is exploratory research, not a vulnerability disclosure or audit finding. WalletGuard is a research demonstrator, not audited and not connected to a real wallet. No testing engagement can guarantee that a contract is free of vulnerabilities.

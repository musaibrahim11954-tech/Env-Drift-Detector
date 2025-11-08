# Env-Drift-Detector

A blockchain-based system for detecting and managing configuration drift across multiple environments, ensuring infrastructure and application settings remain consistent and aligned.

## Overview

Env-Drift-Detector leverages smart contracts on the Stacks blockchain to provide transparent, immutable tracking of configuration states across different environments (development, staging, production). The system automatically identifies discrepancies and proposes remediation strategies to maintain configuration consistency.

## Problem Statement

Configuration drift is a common challenge in modern infrastructure management where settings and configurations diverge across environments over time. This can lead to:

- Unexpected behavior in production environments
- Difficult-to-reproduce bugs
- Security vulnerabilities
- Compliance issues
- Increased operational overhead

## Solution

Env-Drift-Detector provides a decentralized solution for monitoring and managing configuration drift through two core smart contracts:

### 1. Config Comparator
Performs systematic comparison of infrastructure and application settings across multiple environments. It maintains a registry of configuration snapshots and provides diff capabilities to identify discrepancies.

### 2. Auto Remediator
Automatically generates proposals for realigning configurations when drift is detected. Creates actionable remediation plans that can be reviewed and applied through pull requests or automated patches.

## Features

- **Immutable Audit Trail**: All configuration snapshots and drift detections are recorded on-chain
- **Cross-Environment Comparison**: Compare settings across dev, staging, and production environments
- **Automated Drift Detection**: Continuous monitoring to identify configuration mismatches
- **Remediation Proposals**: Automated generation of fixes and alignment strategies
- **Transparent History**: Complete visibility into configuration changes over time
- **Decentralized Validation**: Community-driven verification of configuration standards

## Architecture

The system consists of two interconnected smart contracts:

```
┌─────────────────────────┐
│   Config Comparator     │
│  - Store snapshots      │
│  - Compare configs      │
│  - Detect drift         │
└───────────┬─────────────┘
            │
            │ drift events
            ▼
┌─────────────────────────┐
│   Auto Remediator       │
│  - Generate proposals   │
│  - Create patches       │
│  - Track remediation    │
└─────────────────────────┘
```

## Smart Contracts

### config-comparator.clar
Handles configuration snapshot storage, comparison logic, and drift detection. Key capabilities:
- Register environment configurations
- Store configuration snapshots with timestamps
- Compare configurations between environments
- Report drift severity and affected settings
- Maintain configuration history

### auto-remediator.clar
Manages remediation workflow and proposal generation. Key capabilities:
- Create remediation proposals based on detected drift
- Generate patches and PR content
- Track proposal status (pending, approved, applied, rejected)
- Record remediation success/failure
- Maintain remediation history

## Use Cases

1. **DevOps Teams**: Ensure consistency across deployment pipelines
2. **Security Audits**: Verify security configurations match standards
3. **Compliance Monitoring**: Track configuration adherence to regulatory requirements
4. **Infrastructure as Code**: Validate IaC deployments against expected states
5. **Multi-Cloud Management**: Monitor configuration parity across cloud providers

## Getting Started

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Basic understanding of Clarity smart contracts
- Stacks wallet for testnet/mainnet deployment

### Installation

```bash
# Clone the repository
git clone https://github.com/musaibrahim11954-tech/Env-Drift-Detector.git

# Navigate to project directory
cd Env-Drift-Detector

# Check contracts
clarinet check

# Run tests
clarinet test
```

### Local Development

```bash
# Start Clarinet console
clarinet console

# Deploy contracts to devnet
clarinet integrate
```

## Configuration

Edit `Clarinet.toml` to configure contract deployment settings for different networks (devnet, testnet, mainnet).

## Testing

The project includes comprehensive test suites for both contracts:

```bash
# Run all tests
clarinet test

# Run specific test file
clarinet test tests/config-comparator.test.ts
```

## Deployment

### Testnet Deployment
```bash
clarinet deployment generate --testnet
clarinet deployment apply -p deployments/testnet-plan.yaml
```

### Mainnet Deployment
```bash
clarinet deployment generate --mainnet
clarinet deployment apply -p deployments/mainnet-plan.yaml
```

## API Reference

### Config Comparator Functions
- `register-environment`: Register a new environment for monitoring
- `store-snapshot`: Save a configuration snapshot
- `compare-configs`: Compare two environment configurations
- `get-drift-report`: Retrieve drift analysis for an environment
- `get-snapshot-history`: View historical snapshots

### Auto Remediator Functions
- `create-proposal`: Generate a new remediation proposal
- `approve-proposal`: Approve a remediation proposal
- `apply-patch`: Apply an approved remediation
- `reject-proposal`: Reject a remediation proposal
- `get-proposal-status`: Check status of a proposal

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## License

MIT License - see LICENSE file for details

## Security

This project is in active development. Do not use in production without thorough security audits. Report security vulnerabilities to the maintainers directly.

## Roadmap

- [ ] Integration with popular CI/CD platforms
- [ ] Webhook support for real-time notifications
- [ ] Dashboard UI for visualization
- [ ] Advanced drift prediction using ML
- [ ] Multi-chain support
- [ ] Plugin system for custom comparators

## Support

For questions and support:
- Open an issue on GitHub
- Check documentation at [docs link]
- Join our community discussions

## Acknowledgments

Built with Clarity on Stacks blockchain, enabling trustless configuration management for modern infrastructure.

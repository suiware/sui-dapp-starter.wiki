Welcome to the Sui dApp Starter Wiki!

### Improvements (over the [official Sui e2e starter template](https://github.com/MystenLabs/sui/tree/main/sdk/create-dapp))

- [x] Separate project with contributor-friendly license (MIT) to easier use and contribute.
- [x] Monorepo architecture with pnpm workspaces.
- [x] VSCode plugin recommendations enabled.
- [x] frontend: Import alias (@) to make the imports cleaner.
- [x] frontend: Cleaner main.tsx with reactRender() function.
- [x] frontend: SuiProvider to encapsulate all Sui-related providers.
- [x] frontend: Tailwind CSS for easier styling with auto-ordering Tailwind classes through Prettier.
- [x] frontend: Opinionated Prettier configuration to make code cleaner.
- [x] frontend: Support for localnet and testnet.
- [x] frontend: Layout component to separate concerns.
- [x] frontend: Support for dark/light theme switching.
- [x] backend: Local network management commands via Suibase.
- [x] frontend/backend: A script to automatically copy the deployed package ID to the frontend app configuration after deployment.
- [x] infra: Created [Local Sui Explorer](https://github.com/kkomelin/sui-explorer) based on the discontinued project by MystenLabs and adapted it to our local needs.
- [x] infra: Created [Local Sui Explorer](https://github.com/kkomelin/sui-explorer-local) console management tool.
- [x] frontend: Implemented UI notifications, integrated with Local Sui Explorer.
- [x] backend: Added an On-Chain Randomness usage example.
- [x] fronend: Added Firebase deployment configuration and commands.
- [x] frontend: Developed useNetworkType hook and NetworkType component.
- [x] frontend: Developed useBalance hook and Balance component.

### Ideas on how to make the starter even better

- [x] Release ready-to-use fully-functional beta version to start collecting community feedback
- [x] frontend: Better UI notifications
- [x] frontend: Add app icons and Web manifest
- [ ] frontend: Develop better Sui Kit, Tailwind and Radix theme integration
- [x] frontend: Develop Sui-specific UI components (NetworkType, Balance)
- [x] frontend: Add Firebase deployment scripts
- [ ] frontend: Add Arweave deployment scripts
- [x] backend: Add a Randomness usage example
- [ ] docs: Develop a landing page
- [ ] docs: Write/record how-to guides
- [x] infra: Integrate with Local Sui Explorer
- [ ] infra: Develop a cli tool for easier project creation
- [ ] infra: Enable Husky and lint-staged for pre-commit
- [x] infra: frontend: Enable Github Actions for linting
- [ ] backend: Find a way to lint and format the backend contracts
- [ ] backend: Github Actions for linting and testing the contracts
- [ ] [YOUR FEATURE](https://github.com/kkomelin/sui-dapp-starter/issues/new)

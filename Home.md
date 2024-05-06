Welcome to the sui-dapp-starter wiki!

### Improvements (over the [official Sui e2e starter template](https://github.com/MystenLabs/sui/tree/main/sdk/create-dapp))

- [x] Separate project with contributor-friendly license.
- [x] Implemented a monorepo architecture with pnpm workspaces.
- [x] Added recommenced VSCode plugins through VSCode configuration.
- [x] frontend: Added "@" import alias for the /src folder to make the imports cleaner.
- [x] frontend: Refactored the main code entry file by introducing reactRender() function.
- [x] frontend: Created SuiProvider which encapsulates all Sui-related providers.
- [x] frontend: Added Tailwind CSS with auto-ordering Tailwind classes through Prettier.
- [x] frontend: Added opinionated Prettier configuration.
- [x] frontend: Added configuration for localnet and testnet.
- [x] frontend: Implemented a Layout component to separate concerns.
- [x] frontend: Added support for dark/light mode switching.
- [x] backend: Added local network management commands via Suibase.
- [x] frontend/backend: Implemented copying the deployed package ID to the frontend app configuration after deployment.
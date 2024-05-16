## MacOS

### Error: Failed to download or extract precompiled binary for devnet

Option 1) Open `~/suibase/workdirs/localnet/suibase.yaml` and set Sui binaries version to a previous one:
```
force_tag: "devnet-v1.24.0"
```

Option 2) If it doesn’t work, try setting:
```
precompiled_bin=false
```
It will force Suibase to compile Sui binaries from sources.

## Could not start Local Sui Explorer

```
$ pnpm localnet:explorer:start
$ local-sui-explorer start
Command failed with exist code 1.
```

Try installing Docker not as the Root user.
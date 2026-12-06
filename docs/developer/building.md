# Building and releasing

## Build

```sh
rustup target add wasm32-wasip2
cd ops && cargo build --release --target wasm32-wasip2
```

The component is `ops/target/wasm32-wasip2/release/i3cm_example_module.wasm`. The release profile
optimises for size (`opt-level = "s"`, LTO, stripped).

## Check and pack

`typecat` and `pack.mjs` come from the kernel repository (`tools/typecat`); run `npm ci` there once:

```sh
node <kernel>/tools/typecat/typecat.mjs <kernel>/types --module . --out catalog.json   # compile and check the declarative part
node <kernel>/tools/typecat/pack.mjs <kernel>/types . \
  --wasm ops/target/wasm32-wasip2/release/i3cm_example_module.wasm \
  --version 0.6.0 --out dist                                                          # example-0.6.0.tar.gz
```

With `I3CM_SIGNING_KEY` set to an Ed25519 private key (PEM), `pack.mjs` signs the package.

## Release

A tag `v<version>` runs `.github/workflows/release.yml`: it builds the component, packs and signs
`example-<version>.tar.gz` with the repository secret `I3CM_SIGNING_KEY`, and attaches it to a
GitHub release. While the kernel repository is private, the workflow reads it with
`I3CM_BASE_TOKEN`.

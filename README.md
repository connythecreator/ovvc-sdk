# ovvc-sdk

A documented client SDK over the local ovvc daemon. It attaches through the
existing `ovvc-remote` facade, keeps the postcard wire types out of its public
signatures, and returns one error taxonomy for every layer.

The wire protocol is the stable contract. The Rust API may change between
crate versions; there is no Rust ABI promise.

## Layout

The foundation crates live in the sibling `ovvc-utils` checkout, so clone the
four repositories as siblings:

```
OVVC/
  ovvc/
  ovvc-utils/
  ovvc-server/
  ovvc-sdk/
```

## Testing

The end-to-end suite needs a real `ovvc-daemon`. It looks for it in this order:

1. `OVVC_DAEMON_BIN`, an explicit path to the binary.
2. `OVVC_DAEMON`, the older name the facade uses.
3. `ovvc-daemon` on `PATH`.
4. `OVVC_DAEMON_SRC`, a checkout of the `ovvc` repository, which it builds.
   Use an absolute path, because `cargo test` runs the test with the package
   directory as its working directory.
5. A binary beside the test binary, then a local `cargo build -p ovvc-daemon`.

Run it against a sibling checkout:

```sh
OVVC_DAEMON_SRC="$(pwd)/../ovvc" cargo test --test daemon_e2e -- --test-threads=1
```

## History

The crate history starts from the split of `open-voice-video-chat` at commit
`14c69a8` (2026-12-19). The earlier history remains in that repository.

## Licence

GPL-3.0-or-later. See `LICENSE`.

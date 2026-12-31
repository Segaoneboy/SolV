# The voucher program in Rattle

The same program as `programs/rwa`, written with [rat-sdk](https://github.com/fwmu/rat-sdk). It has the same five instructions,
accounts, addresses and error codes, so the IDL and the frontend don't change.

| | `programs/rwa` | `rat` |
|---|---|---|
| Size | 226,504 bytes | 17,832 bytes |
| Rent on mainnet | about 0.58 SOL | about 0.05 SOL |

Both sizes are from `cargo build-sbf --arch v3 --tools-version v1.59`.

## Build it

```sh
cd rat
cargo build-sbf --arch v3 --tools-version v1.59
```

It's a workspace of its own, so `anchor build` doesn't see it.

## How it was checked

[A test](https://github.com/fwmu/rat-sdk/blob/solv/ports/compare/src/main.rs) sends the same transactions to both programs, good ones
and bad ones, and compares the result, the error and every byte of the accounts. There were no differences, with one exception that the
test allows: on some malformed input Anchor runs out of memory (error 3003), and this one refuses it with another error.

rat-sdk is new and hasn't been audited. Have this reviewed before it holds real money.

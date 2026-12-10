# trace-hs-examples

Rebuild Etherscan's internal-transactions response (`txlistinternal`) from [Envio HyperSync](https://docs.envio.dev/docs/HyperSync/overview) traces.

`index.ts` asks the Base traces endpoint for every `call` into one contract over a fixed block range. It writes two files:

- `raw.json`: the raw HyperSync response.
- `internal_transactions.json`: one row per call into the contract, in Etherscan's `txlistinternal` shape (`blockNumber`, `timeStamp`, `hash`, `from`, `to`, `value`, `input`, `type`, `gas`, `gasUsed`, `errCode`). Unlike Etherscan, it also keeps top-level calls (traces with an empty `traceAddress`).

## Run

You need [Bun](https://bun.sh) and an Envio API token ([get one here](https://docs.envio.dev/docs/HyperSync/api-tokens)). The script exits with an error if `ENVIO_API_TOKEN` is not set.

```bash
bun install
export ENVIO_API_TOKEN=your_token_here
bun run index.ts
```

It prints one summary line, for example `Blocks 43014113-43033306: 16 calls into the contract`.

## Adapt it

Edit the query in `index.ts`:

- `url`: the traces endpoint of your chain (`https://<chain>-traces.hypersync.xyz`).
- `traces[0].to`: the contract you want internal calls into.
- `fromBlock` / `toBlock`: the range. One `client.get()` returns one page, so the script warns if the range did not fit; query again from the block it names.

`traceId` and `isError` are computed but left out of the output; uncomment them in `index.ts` to include them.

# clone-lin-morpho-setauth

Experimental **LIN** clone of Morpho Blue `setAuthorization` leftover
(uint64-scale already leftover of `newIsAuthorized != isAuthorized[msg.sender][authorized]`
`ALREADY_SET`;
owner leftover of no `onlyOwner` unlike `setOwner`/`setFeeRecipient`/`enableIrm`;
zero leftover of authorized may be 0 unlike constructor `ZERO_ADDRESS`;
self leftover of authorized may equal sender;
sig leftover of no deadline/nonce/ecrecover unlike `setAuthorizationWithSig`;
disable leftover of can write 1→0 unlike `enableIrm` one-way latch;
sender leftover of authorizer is always the caller).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_setauth.lin`](src/lin_morpho_setauth.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_setauth_c11.c`](test/oracles/morpho_setauth_c11.c)
- **Transpitable kernel:** [`test/oracles/morpho_setauth_kernel.c`](test/oracles/morpho_setauth_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_setauth/` and `make morpho-setauth-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/address/onlyOwner/msg.sender/emit. Not a production Morpho Blue authorization path.

Named goldens (uint64-scale leftover of `setAuthorization`):

| id | leftover of | result |
|---|---|---|
| already(0,1) | unset mapping | **0** |
| already(1,1) | ALREADY_SET grant | **1** |
| already(0,0) | ALREADY_SET revoke of unset | **1** |
| already(1,0) | revoke path | **0** |
| owner_ok() | no onlyOwner unlike setOwner | **0** |
| zero_ok(0) | authorized may be 0 unlike constructor ZERO | **1** |
| self_ok() | authorized may equal sender | **1** |
| sig_ok() | no deadline/nonce/ecrecover unlike withSig | **0** |
| disable_ok() | can write 1→0 unlike enableIrm | **1** |
| sender_ok() | authorizer is always caller | **1** |
| ok(0,1,1) | first grant | **1** |
| ok(1,1,1) | ALREADY_SET | **0** |
| ok(1,0,1) | revoke | **1** |
| ok(0,0,1) | ALREADY_SET on unset | **0** |
| next(0,1,1) | grant 0→1 | **1** |
| next(1,0,1) | revoke 1→0 | **0** |
| is_auth(1) | mapping write | **1** |
| host I64MIN | uint256/address | **ok=0** |

cur, neu and authorized are function arguments
(Solidity uses `isAuthorized[msg.sender][authorized]`, `address`, `bool`, `onlyOwner` absent, and `emit`).
Distinct from `setOwner` leftover of constructor ZERO vs ALREADY_SET
(`clone-lin-morpho-setowner`),
`setFeeRecipient` leftover of ALREADY_SET on feeRecipient
(`clone-lin-morpho-feerecipient`),
`enableIrm` leftover of ALREADY_SET one-way latch
(`clone-lin-morpho-enableirm`),
`flashLoan` leftover, `withdrawCollateral` leftover of isAuthorized as a gate,
and `setAuthorizationWithSig` leftover of deadline/nonce/ecrecover.

## Reproduce proofs (in lin-open)

```
make morpho-setauth-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`address` / `onlyOwner` / `msg.sender` / `emit` / `setAuthorizationWithSig`.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.

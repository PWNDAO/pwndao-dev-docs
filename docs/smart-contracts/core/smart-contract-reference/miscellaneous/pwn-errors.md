# PWN Errors

## 1. Summary

`PWNErrors.sol` defines global custom errors shared across the PWN Protocol. These are free-standing error definitions (not scoped to a contract) so that any contract can import and revert with them.

Most protocol errors are defined in the contract that triggers them. For example, `InvalidLoanContractCaller` and `CallerMissingHubTag` are defined in [`PWNLOAN`](../pwn-loan.md), and `InvalidInputData` is defined in [`PWNHub`](../pwn-hub/). Only the two errors below are shared globally.

## 2. Important links

* [**View on GitHub**](https://github.com/PWNDAO/pwn_contracts/blob/master/src/PWNErrors.sol)

## 3. Implementation

```solidity
// SPDX-License-Identifier: GPL-3.0-only
pragma solidity 0.8.16;


/**
 * @notice Thrown when an address is missing a PWN Hub tag.
 */
error AddressMissingHubTag(address addr, bytes32 tag);

/**
 * @notice Thrown when a proposal is expired.
 */
error Expired(uint256 current, uint256 expiration);
```

## 4. Errors

### `AddressMissingHubTag`

Thrown when an address is missing a required PWN Hub tag. Used by contracts that gate access behind a Hub tag check (e.g. `PWNUtilizedCredit`, `PWNRevokedNonce`).

This error has two parameters:

* `address`**`addr`** - The address missing the tag
* `bytes32`**`tag`** - The required tag

### `Expired`

Thrown when a proposal is past its expiration timestamp.

This error has two parameters:

* `uint256`**`current`** - The current block timestamp
* `uint256`**`expiration`** - The proposal expiration timestamp

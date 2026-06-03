# Ethernaut Level 2 - Fallout

## Challenge Goal

Become the owner of the contract.

## Vulnerability

The contract used an incorrectly named constructor.

In older Solidity versions, constructors had to use the same name as the contract.

Because the function name was wrong, it became a normal public function that anyone could call.

## Exploitation

1. Opened the contract.
2. Found the incorrectly named constructor function.
3. Called the function.
4. Ownership was transferred to my address.
5. Completed the challenge.

## Impact

Any user could become the contract owner.

## Fix

Use the modern constructor syntax.

```solidity
constructor() {
    owner = msg.sender;
}
```

## What I Learned

* Constructor naming bugs
* Ownership vulnerabilities
* Importance of access control

## Status

Completed Successfully ✅

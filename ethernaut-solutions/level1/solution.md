# Ethernaut Level 1 - Fallback

## Challenge

The goal was to become the owner of the contract.

At first, the contract looked secure because the owner was already set. After reading the code carefully, I noticed that ownership could change through a different path than the main ownership function.

---

## What Was The Vulnerability?

The contract allowed ownership to be changed when a user made a small contribution and then sent ETH directly to the contract.

The fallback function contained ownership logic that could be triggered unexpectedly.

The issue was that ownership checks were not strict enough.

---

## How Did I Exploit It?

### Step 1

Made a small contribution to the contract.

### Step 2

Sent a small amount of ETH directly to the contract address.

### Step 3

The fallback function executed.

### Step 4

Ownership was transferred to my address.

### Step 5

Called the withdraw function as the new owner and completed the challenge.

---

## Key Lesson

Never place sensitive ownership logic inside fallback or receive functions.

A user should not be able to become the owner through an unexpected code path.

---

## How Would I Fix It?

Use proper access control.

Example:

```solidity
modifier onlyOwner() {
    require(msg.sender == owner, "Not owner");
    _;
}
```

Only allow ownership changes through a dedicated function.

```solidity
function transferOwnership(address newOwner)
    public
    onlyOwner
{
    owner = newOwner;
}
```

Do not change ownership inside fallback functions.

---

## What I Learned

* How fallback functions work
* How Ether can trigger contract logic
* Importance of access control
* Why ownership logic must be carefully designed

## Status

Completed Successfully ✅

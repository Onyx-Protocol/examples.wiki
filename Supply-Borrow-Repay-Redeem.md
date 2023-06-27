# Supply-Borrow-Repay-Redeem DeFi scenario

In this example we will Supply USDC, Borrow USDT, then Repay USDT, and finally Redeem USDC step by step, impersonating `0x7713974908Be4BEd47172370115e8b1219F4A5f0` account.

See detailed description on the [Onyx blog](https://blog.onyx.org/running-supply-borrow-repay-redeem-and-liquidate-defi-test-scenarios-d950e8b374df).

## Preparations

Enter oTokens markets:

```javascript
await Comptroller.enterMarkets([oUSDC.address, oUSDT.address])
```

Allow oTokens contracts to transfer tokens:

```javascript
await USDC.approve(oUSDC.address, bank)
await USDT.approve(oUSDT.address, bank)
```

## Supply

By supplying USDC tokens, we mint oTokens:  

```javascript
oUSDC.mint(100_000000) // 100_000000 is amount in underlying asset (USDC) equals $100 (USDC has 6 decimals)  
```

After emitted event `Mint`, which means successful mint, check balances:  

```javascript
await USDC.balanceOf(signerAddress) // The balance is $100 less because of minting oUSDC
await oUSDC.callStatic.balanceOfUnderlying(signerAddress) // 100_000000 tokens ($100)  
```

Now every mined block, we receive an interest in oTokens due to the supply rate:  

```javascript
await oUSDC.callStatic.supplyRatePerBlock()
```

Our account liquidity (how many tokens we can borrow in USD):  

```javascript
await Comptroller.callStatic.getAccountLiquidity(signerAddress) // $80 because of 80% collateral factor
await Comptroller.callStatic.markets(oUSDC.address) // Collateral factor for USDC
```

## Borrow

Borrow 50 USDT tokens:

```javascript
oUSDT.borrow(50_000000) // 50_000000 is amount in underlying asset (USDT) equals $50 (USDT has 6 decimals)  
```

After emitted event `Borrow`, which means successful borrow, check balances:  

```javascript
await USDT.balanceOf(signerAddress) //50_000000 tokens ($50)  
await oUSDT.callStatic.borrowBalanceCurrent(signerAddress) // 50_000000 ($50), shows the borrow balance in the underlying asset (USDT)
```

Now every mined block, our borrow balance increases due to the borrow rate:

```javascript
await oUSDC.callStatic.borrowRatePerBlock()
```

## Repay

Now repay the borrow:

```javascript
oUSDT.repayBorrow(ethers.constants.MaxUint256) // It could be amount in underlying asset or MaxUint256 to repay borrow fully   
```

After emitted event `RepayBorrow`, which means successful repay, check balances:  

```javascript
await USDT.balanceOf(signerAddress) // $0
await Comptroller.callStatic.getAccountLiquidity(signerAddress) // The liquidity recovered to $80  
await oUSDT.callStatic.borrowBalanceCurrent(signerAddress) // We borrow 0 tokens
```

## Redeem

Redeem supplied oUSDC:

```javascript
oUSDC.redeemUnderlying(100_000000)
```

After emitted event `Redeem`, which means successful redeem, check balances:  

```javascript
await USDC.balanceOf(signerAddress) // 100_000000 ($100) redeemed
await oUSDC.callStatic.balanceOfUnderlying(signerAddress) // Zero plus interest for the supply period
```

## Full example code

To run the Supply-Borrow-Repay-Redeem scenario: `npm run supplyBorrowRepayRedeem`

[Code](https://github.com/Onyx-Protocol/liquidation/blob/master/scripts/supplyBorrowRepayRedeem.js)  

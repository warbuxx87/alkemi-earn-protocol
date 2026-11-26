# Alkemi Earn Protocol

> Solidity money-market contracts for Alkemi Earn: lending pools, interest-rate models, Chainlink price feeds and ETH/WETH handling.

<p>
<img src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white" alt="Solidity" />
<img src="https://img.shields.io/badge/Truffle-5E464D?style=flat-square&logo=truffle&logoColor=white" alt="Truffle" />
<img src="https://img.shields.io/badge/Chainlink-375BD2?style=flat-square&logo=chainlink&logoColor=white" alt="Chainlink" />
<img src="https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white" alt="Ethereum" />
</p>

The money-market contracts behind Alkemi Earn: users supply assets to earn interest or borrow against collateral. The protocol is derived from the Lendf.me / Compound v1 MoneyMarket design.

## How it works

- `MoneyMarket.sol` handles supply, withdraw, borrow, repay and liquidation.
- Interest-rate models live in `AlkemiRateModel`, `JumpRateModel` / `V2` and `StableCoinInterestRateModel`, and were moved to a 3-step model for all assets.
- Prices come from Chainlink (`ChainLink.sol`) through `PriceOracleProxy`.
- Native ETH is converted to WETH automatically across supply, withdraw, borrow, repay and liquidate.
- It was deployed to the Kovan and Ropsten test networks.

## Stack

Solidity, Truffle, Chainlink, Ethereum

## Running locally

```bash
npm install
npx truffle compile
npx truffle test
```

## Credits

Built at Alkemi by Raghu Thiyagharajan, with me (2020).

---
<sub>Part of <a href="https://github.com/warbuxx87">Ryan Breen's</a> work · <a href="https://www.linkedin.com/in/breen-ryan/">LinkedIn</a></sub>

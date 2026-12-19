# Sample Hardhat Project: DeFi for Staking and Farming

A full-stack build for staking and farming tokens

# Link to vercel deployed frontend
https://defi-for-staking-and-farming.vercel.app

# Link to github repo
https://github.com/Barry-White17/defi-for-staking-and-lending

### Info

* Should be noted that;
* 
-  The project's UI is just wireframe now, to showcase a working architecture.
-  The project is self-initiated to showcase competence
- A production build for ui is to be made with ShadcnUI and TailwindCss

## How to use the project

## Useful Commands

The following commands are helpful for your to go through the examples in the book (Note, you should run these commands in current directory):

Install all dependencies for the project:

```shell
npm install
```

Compile smart contracts in this project (it is helpful to verify if there are syntax error or missing dependencies):

```shell
npx hardhat compile
```

Start local EVM:

```shell
npx hardhat node
```

Deploying Smart Contracts of the project:

```shell
npx hardhat run scripts/deploy.js --network localhost # Deploy on local EVM
npx hardhat run scripts/deploy.js --network sepolia    # Deploy on Sepolia Network (TestNet)

# OR

npm run deploy localhost # Deploy on local EVM
npm run deploy sepolia    # Deploy on Sepolia Network (TestNet)

npx hardhat mine $npm_config_blocks --network sepolia # Command for mining
```

Start Hardhat console with local EVM:

```shell
npx hardhat console --network localhost
```

Run test cases with Hardhat:

```shell
npx hardhat test
```

Start React Web UI:

```shell
npm start
```

**Enjoy the exploration!**

## Foundry

**Foundry is a blazing fast, portable and modular toolkit for Ethereum application development written in Rust.**

Foundry consists of:

- **Forge**: Ethereum testing framework (like Truffle, Hardhat and DappTools).
- **Cast**: Swiss army knife for interacting with EVM smart contracts, sending transactions and getting chain data.
- **Anvil**: Local Ethereum node, akin to Ganache, Hardhat Network.
- **Chisel**: Fast, utilitarian, and verbose solidity REPL.

## Documentation

https://book.getfoundry.sh/

## Usage

### Build

```shell
$ forge build
```

### Test

```shell
$ forge test
```

### Format

```shell
$ forge fmt
```

### Gas Snapshots

```shell
$ forge snapshot
```

### Anvil

```shell
$ anvil
```

### Deploy

```shell
$ forge script script/Counter.s.sol:CounterScript --rpc-url <your_rpc_url> --private-key <your_private_key>
```

### Cast

```shell
$ cast <subcommand>
```

### Help

```shell
$ forge --help
$ anvil --help
$ cast --help
```

# Javascript Smart Contract - How to
## Introduction

**tchain** supports smart contract written in Javascript. Each contract is executed in a NodeJS restricted environments, where it has access to limited blockchain data and a subset of Javascript & NodeJS features.

Any languages that compile into Javascript could also be used to write smart contracts. **tchain** has built-in support for TypeScript and Flow. For others like LiveScript or CoffeeScript, you have to compile into Javascript first, before deploying to tchain.

## Create the first smart contract

A smart contract is just a regular Javascript. Consider the following one:

```js
console.log('hello world');
console.log('Transaction data', this.getEnv().msg);
```
> **Note** `console.log` is available on _testnet_ only for debug purpose. Any calls to `console` will be stripped when deploying to _mainnet_.

Go ahead, deploy the above "contract" to tchain then look into your Node console. It should print "hello world" both when you deploy and send any transaction to the contract.

## Access blockchain from your smart contract

The contract is provided with a context (i.e. `this`) with the following properties:
1. `address`: address of the contract
2. `balance`: balance of the contract
3. `transfer(destAddress, value)`: transfer token from contract to other account
4. `getEnv()`: return an object which could be used to access blockchain and transaction data. More on this later.
5. `getState(key)`: get a state from contract storage
6. `setState(key, value`): set a state to contract storage.
> State persists between contract invocations. Variables do not.

`getEnv()` return an object with following properties:
1. `msg`: info about current transaction
 - `name`: the message name. Should be mapped to a function of your contract. `msg.name` is `__deployed` when contract is deployed, and `__received` when someone send our contract some coin.
 - `params`: Array of message params. Should be passed to the function to be invoked
 - `sender`
 - `value`
 - `fee`: the amount of coin you want to tip the block producer with the expectation that your transaction might be included into the chain earlier. Default `0`.
2. `block`: info about current block
 - `timestamp`

Bellow is an example:
```js
// Our contract class
class Ownable {
 #env = this.getEnv() // tchain supports private fields with #
 __deployed() {
   this.setState('owner', #env.msg.sender);
   console.log(`Contract deployed by ${#env.msg.sender} at ${#env.block.timestamp}.`);
 }
 transferAll(destAddr) {
   if (this.getState('owner') !== #env.msg.sender) {
     throw 'Only contract owner can transfer coin';
   }
   this.transfer(destAddr, this.balance);
 }
}

// Bind msg call to class method
if (typeof #env.msg.name !== 'undefined') {
  const inst = new MyContract();
  inst[#env.msg.name].apply(Object.assign(inst, this), msg.params);
}
```

## Auto-binding

To make it easy for people coming from Ethereum Solidity world, tchain ships with "auto-binding" mode, with a built-in wrapper to bind transactions to contract methods, using ES.next's Javascript decorators.

> A version of auto-binding using source comments (like /* @contract */) instead of decorators is also under development.

The above contract could be rewritten with decorator auto-binding as following:

```js
@contract class Ownable {
 on('deployed') setOwner() {
   this.setState('owner', msg.sender);
   console.log(`Contract deployed by ${msg.sender} at ${now}.`);
 }
 transferAll(destAddr) {
   require(this.getState('owner') === msg.sender, 'Only contract owner can transfer coin');
   this.transfer(destAddr, this.balance);
 }
}
```

> **Note 1** auto-binding mode does not automatically save instance variables to contract storage. You have to use `setState` explicitly. This is because we found that Solidity default to persist instance variables confusing for beginner.

> **Note 2** do not use constructor. To run code when contract get deployed, use `on('deployed')` decorator.

> **Note 3** "fallback" function is not supported. Use `on('received')` decorator instead.

## Writing smart contract in other languages

**tchain** also support contracts written with **WebAssembly**. That means you could write smart contracts in C, C++, Golang, Rust and any languages supported by _LLVM_ toolchain. Documentation on how to do this will be provided later.
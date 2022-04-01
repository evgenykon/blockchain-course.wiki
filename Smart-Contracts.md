- [Speedrun Etherium Development](https://speedrunethereum.com/)
- [scaffold-eth](https://github.com/scaffold-eth/scaffold-eth)
- [scaffold-eth docs](https://docs.scaffoldeth.io/scaffold-eth/)
- [Solidity Cheatsheet](https://docs.soliditylang.org/en/latest/cheatsheet.html)

## Primitive Data Types

- boolean
- uint
- int
- address
https://solidity-by-example.org/primitives/

## Mapping

Maps are created with the syntax mapping(keyType => valueType). The keyType can be any built-in value type, bytes, string, or any contract.

valueType can be any type including another mapping or an array.

Mappings are not iterable.

https://solidity-by-example.org/mapping/

## Structs

You can define your own type by creating a struct.

They are useful for grouping together related data.

Structs can be declared outside of a contract and imported in another contract.

https://solidity-by-example.org/structs/

## Function Modifier

Modifiers are code that can be run before and / or after a function call.

Modifiers can be used to:

- Restrict access
- Validate inputs
- Guard against reentrancy hack

https://solidity-by-example.org/function-modifier/

## Events

Events allow logging to the Ethereum blockchain. Some use cases for events are:

- Listening for events and updating user interface
- A cheap form of storage

https://solidity-by-example.org/events/

## Inheritance

Solidity supports multiple inheritance. Contracts can inherit other contract by using the is keyword. Function that is going to be overridden by a child contract must be declared as virtual. Function that is going to override a parent function must use the keyword override. Order of inheritance is important. You have to list the parent contracts in the order from “most base-like” to “most derived”.

https://solidity-by-example.org/inheritance/

## Payable

Functions and addresses declared payable can receive ether into the contract.

https://solidity-by-example.org/payable/

## Fallback

fallback is a function that does not take any arguments and does not return anything. It is executed either when a function that does not exist is called or Ether is sent directly to a contract but receive() does not exist or msg.data is not empty fallback has a 2300 gas limit when called by transfer or send.
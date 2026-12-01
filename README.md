# Ethereum To-Do List DApp

A to-do list that lives on the blockchain. Tasks are stored in a **Solidity** smart contract, and a small web page reads and writes them through **MetaMask**.

## How it works

- [contracts/TodoList.sol](contracts/TodoList.sol) stores tasks (`id`, `content`, `completed`), and has `createTask` and `toggleCompleted`, which emit events.
- [src/](src/) is the front end. It connects to MetaMask, lists tasks and sends transactions.
- [test/TodoList.test.js](test/TodoList.test.js) has contract tests with Mocha and Chai.

## Run it locally

```bash
npm install
npx truffle compile
npx truffle migrate --reset     # deploy to a local blockchain such as Ganache
npx truffle test
npm run dev                     # start the front end
```

Connect MetaMask to your local blockchain to add and complete tasks.

## Tech

Solidity 0.5 · Truffle · Ganache · web3 · MetaMask · Bootstrap · Mocha/Chai

## Author

Nahom Temesgen Nadew · [GitHub](https://github.com/chapi1420) · [LinkedIn](https://www.linkedin.com/in/nahom-temesgen-nadew-8b504534b)

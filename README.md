# Decentralized Voting System

An online voting app where the votes live on the Ethereum blockchain instead of in someone's database.

The reason that matters: in a normal voting app, whoever owns the server can change the numbers. Here they can't. Once a vote is mined it's in the chain, and anybody can check the count themselves.

## What it does

- **Connect with MetaMask** — your wallet is your identity, no signup form
- **One wallet, one vote** — enforced by the contract, not by the UI
- **Timed voting window** — the contract knows when voting opens and closes, and the app shows a live countdown
- **Add candidates** — an admin screen for setting up the ballot
- **Live results** — counts refresh straight from the chain after each transaction

## How it works

```
   your browser
        |
   MetaMask wallet  ---- signs the transaction
        |
   Ethers.js (v5)
        |
   voting smart contract on Ethereum
        |
   votes, candidate list, voting window
```

The React app talks to the contract through [Ethers.js](https://docs.ethers.org/v5/). When you cast a vote, MetaMask pops up, you sign, and the transaction goes to the chain. The app then re-reads the candidate list to show updated totals.

The contract ABI is embedded in [`src/Voting.js`](src/Voting.js), along with the deployed contract address. The contract exposes `addCandidate`, `vote`, `getCandidates`, a voting-status check and a remaining-time getter.

## The files

| File | What's in it |
|---|---|
| `src/Voting.js` | The main component — wallet connection, contract calls, countdown, the ABI |
| `src/Connected.js` | The screen you see once your wallet is connected |
| `src/AddCandidate.js` | Admin screen for adding candidates to the ballot |
| `src/App.js` | Entry component |

## Running it

You'll need Node.js and the [MetaMask](https://metamask.io/) browser extension.

```bash
npm install
npm start
```

It opens on `http://localhost:3000`.

Point MetaMask at whichever network the contract is deployed on, and make sure the account you're using has a little ETH for gas. If you're redeploying the contract yourself, update the contract address and ABI at the top of `src/Voting.js`.

## Heads up

- **The Solidity contract isn't in this repo.** This repository is the frontend. What's here is the compiled ABI and the deployed address — the contract source lives separately. If you want to deploy your own, you'll need to write/compile it and swap in the new address and ABI.
- The contract address is hardcoded, so this build points at one specific deployment.
- "Admin" is a UI screen, not a role check — real access control has to be enforced in the contract.
- `ethers` is pinned at v5. The v6 API is different, so don't upgrade without updating the calls.

## Why blockchain for this at all

Honestly, for most elections it's overkill — you need a trusted authority to decide who's eligible anyway, and that authority could just run a normal database. Where this does earn its keep is small-scale stuff where nobody fully trusts the organiser: club elections, DAO proposals, hackathon judging. The wallet is already the identity, and the audit trail comes free.

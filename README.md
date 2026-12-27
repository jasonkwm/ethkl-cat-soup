# Crypto Survey

A blockchain-based survey platform that aims to be tamper-proof, secure, scalable and transparent, with digital identity verification for participants.

Built at **ETHKL 2024** by team **cat-soup2**. Project page: https://devfolio.co/projects/crypto-survey-fa45

## The problem

Traditional survey platforms are:

- Manual and labour-intensive
- Prone to data privacy breaches
- Open to results manipulation
- Centralised
- Limited in reach and inclusivity

Crypto Survey moves survey data and incentives on-chain, encrypts survey content, and uses World ID so that respondents are verified as real people.

## Features

- **Survey creation**: create a survey with a title, description, per-survey incentive (CSURVEY tokens) and a maximum number of replies. Questions are stored on IPFS.
- **Encrypted access design**: the contract stores an `encryptedCID` field for each request and reply, and the surveyor is meant to return the CID encrypted to each respondent's key. The encryption helpers exist, but the survey creation flow currently stores the plain IPFS CID (see [Known issues](#known-issues)).
- **Token-gated participation**: respondents request access, the surveyor approves with a re-encrypted CID, and the respondent submits a reply. The contract supports this, but the UI does not yet.
- **Incentives**: each survey mints CSURVEY tokens. Each accepted reply pays out `incentive / maxReply` to the respondent.
- **Identity**: sign-in is set up through Auth0 with a World ID connection, via Web3Auth. The aim is proof of personhood against bots and duplicate responses.
- **Indexed reads**: survey and reply lists are queried from a The Graph subgraph rather than from the chain directly.

## Project status

This is a hackathon project. Parts of the flow are complete and parts are not.

| Area                                                         | Status                                           |
| ------------------------------------------------------------ | ------------------------------------------------ |
| Create survey (form, IPFS upload, on-chain `createSurvey`)   | Implemented                                      |
| Surveyor dashboard and survey list (via The Graph)           | Implemented                                      |
| Participant survey list (via The Graph)                      | Implemented                                      |
| Request access (`createRequest`)                             | Contract only. Not called from the UI            |
| Approve request and share encrypted CID (`createPermission`) | Contract only. Accept/decline buttons are stubs  |
| Submit reply and receive incentive (`submitSurveyReply`)     | Contract only. Submit is commented out in the UI |
| Survey content decryption for participants                   | Helpers exist in `encryption.js`, not wired in   |

## Architecture

```
┌────────────────────────┐        ┌───────────────────────┐
│ Next.js frontend       │        │ Pinata (IPFS)         │
│  - Web3Auth (wallet)   │◀──────▶│  survey questions JSON│
│  - Auth0 / World ID    │        └───────────────────────┘
│  - Surveyor/Participant│
└──────┬──────────┬──────┘        ┌───────────────────────┐
       │ tx/call  │ GraphQL       │ The Graph subgraph    │
       ▼          └──────────────▶│ (cryptosurveyv1)      │
┌────────────────────────┐        └──────────▲────────────┘
│ CryptoSurveyV1 contract│                   │ events
│ on Scroll Sepolia      │───────────────────┘
└────────────────────────┘
```

1. **Surveyor** writes questions in the frontend. The question list is pinned to IPFS through Pinata.
2. The frontend calls `createSurvey` with the title, description, incentive, max replies and the IPFS CID.
3. **Participant** browses surveys from The Graph and calls `createRequest` with a public key.
4. **Surveyor** approves with `createPermission`, passing the CID encrypted to the participant's key.
5. **Participant** submits a reply with `submitSurveyReply`, which pays the incentive.

## Repository layout

| Path                                     | Description                                                                            |
| ---------------------------------------- | -------------------------------------------------------------------------------------- |
| `frontend/`                              | Next.js 14 app (App Router) with Tailwind and Bootstrap. Surveyor and participant UIs. |
| `hardhat/`                               | Solidity contracts, Hardhat Ignition deployment modules and deployment records.        |
| `the-graph/cryptosurveyv1/`              | Subgraph for the deployed `CryptoSurveyV1` contract.                                   |
| `the-graph/CryptoSurvey-scroll-sepolia/` | A near-duplicate of the subgraph above. Appears to be an earlier copy.                 |

### Smart contracts

**`hardhat/contracts/CryptoSurveyV1.sol`** is the contract used by the frontend and the subgraph. It is an ERC-1155 with AccessControl.

- Token id `0` (`CSURVEY`) is the incentive currency.
- Survey ids are assigned sequentially.
- `createSurvey` mints the incentive to the surveyor.
- `createRequest` records a participant's request. It reverts if they have already participated or have an outstanding request.
- `createPermission` stores the encrypted CID for the requester. Only the survey owner can call it.
- `submitSurveyReply` mints a per-survey participation token to the respondent, mints the per-reply incentive, and burns the same amount from the `surveyAddress` argument supplied by the caller.

**`hardhat/contracts/CryptoSurvey.sol`** is a later iteration with a two-token gating scheme (request token `surveyId`, reply token `surveyId + 1`). It is deployed on the same network, but the frontend and subgraph do not use it.

**`hardhat/contracts/Lock.sol`** is the default Hardhat sample contract and is not part of the app.

### Deployments (Scroll Sepolia, chain id 534351)

| Contract                                         | Address                                      |
| ------------------------------------------------ | -------------------------------------------- |
| `CryptoSurveyV1` (used by frontend and subgraph) | `0x45035b1cc89D68873775316b1fE4ca5575D1F24F` |
| `CryptoSurvey`                                   | `0xC6cc0F64a7084B2d878e0Fbc15c173d6E4160106` |

### Subgraph

The subgraph indexes `CryptoSurveyV1` from block `6879035`. Its entities are:

- `Survey`: name, description, IPFS CIDs, owner, max replies, incentive, and derived `request`, `permission` and `SurveyReply` lists
- `Request`: requester address, description and public key
- `Permission`: requester address and encrypted CID
- `SurveyReply`: respondent address, incentive and encrypted CID
- Immutable event entities for role changes, transfers, approvals and URIs

## Getting started

### Prerequisites

- Node.js 18 or later and npm
- A wallet funded with Scroll Sepolia ETH (for deployment)
- A Pinata account with a JWT
- An Auth0 tenant with a World ID connection
- A The Graph Studio account (only if you deploy your own subgraph)

### 1. Smart contracts (`hardhat/`)

```bash
cd hardhat
npm install
npx hardhat compile
npx hardhat test
```

To deploy `CryptoSurveyV1` to Scroll Sepolia:

```bash
npx hardhat ignition deploy ignition/modules/CryptoSurveyV1.js --network scrollSepolia
```

The `scrollSepolia` network reads its account from `hardhat.config.js`. See [Known issues](#known-issues) before deploying.

If you deploy a new contract, update the address in `frontend/src/contract/CryptoSurvey.ts` and in `the-graph/cryptosurveyv1/subgraph.yaml`.

### 2. Subgraph (`the-graph/cryptosurveyv1/`)

```bash
cd the-graph/cryptosurveyv1
npm install
npm run codegen
npm run build
npm test
npm run deploy   # requires `graph auth` with your Graph Studio deploy key
```

The frontend queries `https://api.studio.thegraph.com/query/90761/cryptosurveyv1/version/latest`. Change this URL in the frontend if you deploy your own subgraph. The URL appears in `components/create/Dashboard.tsx`, `components/create/Replies.tsx` and `components/participate/Dashboard.tsx`.

### 3. Frontend (`frontend/`)

```bash
cd frontend
npm install
cp .env.example .env.local
# fill in the values below
npm run dev
```

Open http://localhost:3000.

Environment variables used in the code:

| Variable                                                                                            | Used by                            | Notes                                                            |
| --------------------------------------------------------------------------------------------------- | ---------------------------------- | ---------------------------------------------------------------- |
| `NEXT_PUBLIC_IPFS_API`                                                                              | `src/utilities/uploadIPFS.js`      | Pinata JWT for pinning survey JSON                               |
| `NEXT_PUBLIC_IPFS_Gateway`                                                                          | `src/utilities/downloadIPFS.js`    | Gateway prefix, for example `https://gateway.pinata.cloud/ipfs/` |
| `NEXT_PUBLIC_AUTH0_CLIENT_ID`                                                                       | `src/context/Web3AuthProvider.tsx` | Auth0 client id for the Web3Auth JWT login                       |
| `NEXT_PUBLIC_AUTH0_ISSUER_BASE_URL`                                                                 | `src/context/Web3AuthProvider.tsx` | Auth0 domain                                                     |
| `AUTH0_SECRET`, `AUTH0_BASE_URL`, `AUTH0_ISSUER_BASE_URL`, `AUTH0_CLIENT_ID`, `AUTH0_CLIENT_SECRET` | `.env.example`                     | Standard `@auth0/nextjs-auth0` configuration                     |

The Web3Auth client id, the Web3Auth verifier name (`web3auth-world-id-verifier`) and the RPC URL (`https://sepolia-rpc.scroll.io`) are hardcoded in `Web3AuthProvider.tsx`.

## Usage

1. Open the app and choose a role.
2. **Surveyor**: go to _Create_. Enter a title, description, incentive, max replies and questions, then submit. The app pins the questions to IPFS and sends a transaction to create the survey. Your surveys and their replies appear in the surveyor dashboard.
3. **Participant**: go to the participant dashboard to see surveys created by others. Opening a survey loads its questions from IPFS.

Steps 2 and 3 work as described. Requesting access, approving and submitting replies are not yet connected to the UI. See [Project status](#project-status).

## Team

cat-soup2

- Menghong Ho ([@mengo6988](https://devfolio.co/@mengo6988))
- Meng Lee ([@mseong](https://devfolio.co/@mseong))
- Suki Lim ([@sukilim](https://devfolio.co/@sukilim))
- Jason Koh ([@sukilim](https://devfolio.co/@jasonkwm))

## Recognition

Built at ETHKL 2024. The project won **The Graph: Grand Prize** and two other prizes, and applied to the following tracks:

- Deploy on Scroll (pool prize)
- Best Community Application on Scroll
- Best Use of The Graph
- Best Use of World ID
- Most Creative Use Case
- Best Public Goods Use Case
- World ID pool prize

## License

No license file is included. The Solidity files are marked `UNLICENSED`. Add a license before reusing this code.

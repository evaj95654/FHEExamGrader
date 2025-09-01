# FHE Exam Grader (Zama FHEVM)

Private, end‑to‑end encrypted **test grading** on Zama FHEVM. Students submit their answers **encrypted in the browser**; the smart contract compares them to the **encrypted answer key** and returns an **encrypted score**. Only the student (or a public policy you select) can decrypt the result off‑chain via the official Relayer SDK.

> **Network:** Sepolia

---

## ✨ What you get

* **Zero plaintext on‑chain.** Answers and key are never revealed. The contract returns only a ciphertext handle.
* **Owner‑managed key.** Only the owner can set/rotate the encrypted answer key.
* **Relayer SDK only (official).** Uses `@zama-fhe/relayer-sdk` (CDN build) with EIP‑712 **userDecrypt** flow.
* **Fully local encryption.** Input handles + KMS attestation proof come from the SDK in the browser.
* **Simple frontend.** Stand‑alone HTML (no build step) with a new dark layout + verbose console logs.

---

## 🧠 Contract surface (ABI)

The Solidity contract follows Zama’s official library and config.

* `function version() public pure returns (string)` – human version tag.
* `function owner() public view returns (address)` – owner address.
* `function isConfigured() public view returns (bool)` – answer key presence flag.
* `function questionsCount() public view returns (uint256)` – number of questions in current key.
* `function setAnswerKey(bytes32[] calldata correctExt, bytes calldata proof)` – **owner‑only**. Accepts encrypted `euint8[]` (0..255) with KMS proof.
* `function submitAnswers(bytes32[] calldata answersExt, bytes calldata proof) returns (bytes32 scoreCt)` – grades the encrypted answers and returns the **encrypted score** handle.
* **Events**

  * `AnswerKeySet(address by, uint256 questions)`
  * `SubmissionGraded(address student, uint256 questions, bytes32 scoreHandle)`

**Libraries used in Solidity**

```solidity
import { FHE, euint8, euint32, externalEuint8, externalEuint32 } from "@fhevm/solidity/lib/FHE.sol";
import { SepoliaConfig } from "@fhevm/solidity/config/ZamaConfig.sol";
```

> No deprecated or third‑party FHE libs are used.

---

## 📁 Project layout

```
/ contracts
  FHEExamGrader.sol
/ deploy
  001_deploy_fhe_exam_grader.ts
/ frontend
  /public
    index.html   ← open this file in a static server / browser
hardhat.config.ts
```

---

## 🔧 Prerequisites

* Node.js 18+ (or 20+)
* Yarn / npm / pnpm
* A funded Sepolia account (for deployments & tx fees)

---

## ⚙️ Installation

```bash
# clone your repo
git clone https://github.com/<your-org>/<your-repo>.git
cd <your-repo>

# install deps
npm i
# or: pnpm i / yarn
```

Create **.env** at the project root:

```ini
# .env
PRIVATE_KEY=0xabc...                  # deployer key (Sepolia)
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/<id>
# (optional) ETHERSCAN_API_KEY=...
```

Compile & typechain:

```bash
npx hardhat compile
```

Deploy to Sepolia (using hardhat‑deploy script):

```bash
npx hardhat deploy --network sepolia
```

You should see the **FHEExamGrader** address (already deployed for you above).

---

## 🖥️ Frontend (no build step)

The app is a single HTML file at `frontend/public/index.html`. It loads:

* **ethers v6** via ESM CDN
* **@zama-fhe/relayer-sdk** via CDN (`0.1.2`)

Update the following constants if you redeploy:

```js
const CONTRACT_ADDRESS = "0xc071B7E58Ad409f9dC014B1620aB810a7285d43A";
const RELAYER_URL      = "https://relayer.testnet.zama.cloud";
const GATEWAY_URL      = "https://gateway.sepolia.zama.ai/";
const KMS_ADDRESS      = "0x1364cBBf2cDF5032C47d8226a6f6FBD2AFCDacAC"; // Sepolia KMS
```

Run locally with any static server:

```bash
npx serve frontend/public -p 5173
# then open http://localhost:5173
```

---

## 🚀 How to use (UI)

**Owner flow**

1. Connect wallet (must be the contract owner).
2. In the **Owner** panel, paste the correct answers as letters (`A,B,C,…`) or numbers (`0..255`).
3. Click **“Set Answer Key”**. Inputs are encrypted client‑side; only ciphertexts + KMS proof are sent.

**Student flow**

1. Connect wallet (any address).
2. Paste your answers in the **Student** panel as letters or numbers. The UI detects the length.
3. Click **“Grade”**. The encrypted score handle is returned, and **userDecrypt (EIP‑712)** is used locally to obtain the score.

> Letters map to numbers as `A→0, B→1, …, Z→25`. Both letters and numeric tokens can be mixed.

---

## 🔒 Security notes

* The contract uses **only** the official `@fhevm/solidity` library and **SepoliaConfig** for KMS/Coprocessor addresses.
* Encrypted values are processed on‑chain; **no view/pure** functions perform FHE ops.
* The returned score can be decrypted only with a valid **EIP‑712** signature and the SDK session keys (or via a public policy if you change it).

---

## 🧰 Troubleshooting

* **`cannot find artifact "FHEExamGrader"`** – ensure the Solidity file and contract name match the deploy script (`deploy/001_deploy_fhe_exam_grader.ts`). Re‑run `npx hardhat compile` before deploy.
* **`contract is not authorized to user decrypt handle`** – you must use the **userDecrypt** flow with the EIP‑712 signature created by the connected wallet (handled by the frontend). Make sure you are decrypting the **returned handle** and not a stale one.
* **`Length mismatch`** in UI – your submission length must equal `questionsCount()` (shown in the sidebar).
* **SDK / network issues** – verify you are on **Sepolia**, and that **KMS** and the deployed contract addresses are correct.

---

## 📦 Download

* **ZIP (GitHub)**: `https://github.com/<your-org>/<your-repo>/archive/refs/heads/main.zip`
* **Clone**: `git clone https://github.com/<your-org>/<your-repo>.git`

> Replace `<your-org>/<your-repo>` with your real GitHub path.

---

## 📚 References

* Zama Protocol · Solidity guides – Operations: [https://docs.zama.ai/protocol/solidity-guides/smart-contract/operations/](https://docs.zama.ai/protocol/solidity-guides/smart-contract/operations/)
* Relayer SDK guides: [https://docs.zama.ai/protocol/relayer-sdk-guides/](https://docs.zama.ai/protocol/relayer-sdk-guides/)

---

## 📝 License

MIT — see `LICENSE`.

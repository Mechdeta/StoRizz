## Filecoin Storage Starter Kit

This project lets you upload a file to IPFS via Lighthouse (backed by Filecoin storage) and store the returned CID on-chain using a smart contract deployed on the Filecoin Calibration testnet. The UI provides upload with progress, a button to store the CID to the contract, and a viewer that reads and displays the stored file via the Lighthouse gateway.

### Prerequisites
- Node.js 22+
- A wallet (e.g., MetaMask) connected to Filecoin Calibration
- WalletConnect Cloud Project ID
- Lighthouse API Key

### Environment Variables
Create a `.env.local` file with the following keys:

```
NEXT_PUBLIC_WALLET_CONNECT_PROJECT_ID=your_walletconnect_project_id
NEXT_PUBLIC_LIGHTHOUSE_API_KEY=your_lighthouse_api_key
# Optional RPC for read-only fallback (if wallet not connected)
NEXT_PUBLIC_RPC_URL=https://api.calibration.node.glif.io/rpc/v1
OPENAI_API_KEY=your_openai_key
```

An example is provided in `.env.sample`.

### Scripts
- `pnpm dev` or `npm run dev` – Start the Next.js dev server
- `npm run build` – Build
- `npm run start` – Start production server

### Usage
1. Start the app.
2. Connect your wallet (Filecoin Calibration).
3. Upload an image; it is sent to Lighthouse IPFS.
4. Click "Store on Blockchain" to write the CID to the contract defined in `lib/contract.ts`.
5. The right panel will auto-read the stored CID and display the image from `https://gateway.lighthouse.storage/ipfs/<cid>`.
  
#### AI Summary
- In the Stored Image panel, click "Generate Summary" to invoke `/api/summarize`.
- The backend will fetch your file, summarize it using OpenAI (or a basic fallback without key), upload the summary JSON to Filecoin via Lighthouse, and return the summary + its CID.
- The UI shows the summary card and a link to view the JSON on Filecoin.

### Smart Contract
The UI uses `CONTRACT_ADDRESS` and `CONTRACT_ABI` from `lib/contract.ts` which expose:
- `store(string cid)` – stores the latest CID
- `retrieve() view returns (string)` – returns the stored CID

Update `CONTRACT_ADDRESS` if you deploy your own contract.



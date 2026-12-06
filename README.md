# namevault-demo-site

Demo site for [NameVault](https://github.com/SiddharthaMadhav/namevault): an AI guard for a protocol's ENS name (Sepolia).

- `site/` is the website (HTML + JS + CSS), served from IPFS via the ENS name's contenthash.
- `.github/workflows/namevault-release.yml` runs on every published release: it builds the IPFS CID,
  pins it to Pinata (repo secret `PINATA_JWT`, optional) and attaches `namevault-manifest.json` and
  `namevault-bundle.car` to the release.
- The NameVault guard (`GITHUB_REPO=SiddharthaMadhav/namevault-demo-site`) picks the release up, verifies the CAR
  against the CID, scans every file for unknown contract addresses, and proposes the new contenthash
  through the vault's 24h time lock. Only the human Owner can approve it.

`site/assets/app.js` may only reference the contracts listed in `allowed-contracts` in the workflow.
Drafts and pre-releases are ignored by the guard.

# Personal AI Digest
1. Get a free API key at https://aistudio.google.com (leave billing off).
2. Create a public GitHub repository (branch `main`) and upload these files, including the `.github` folder.
3. Settings > Secrets and variables > Actions: add the secret `GEMINI_API_KEY`.
4. Settings > Pages > Source: GitHub Actions.
5. Actions tab > digest > Run workflow. The page address appears in the run.
6. On Android, open it in Chrome, then menu > Add to Home screen.

## Refresh button
On GitHub: Settings (your account) > Developer settings > Fine-grained tokens. Limit it to this repository only, give it
**Actions: Read and write**, and set an expiry date. Press Refresh on the page and paste it once per device.

Automatic runs are off (see `.github/workflows/digest.yml`). Change interests in `interests.md`.
To change model, add the repository variable `GEMINI_MODEL`.

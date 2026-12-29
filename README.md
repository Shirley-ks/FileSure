# FileSure — CIN & LLPIN Checker

A responsive, client-side bulk validator and decoder for Indian Corporate Identity Numbers (CINs) and Limited Liability Partnership Identification Numbers (LLPINs).

## Run locally

No build step or dependencies are required. Open `index.html` in a browser, or serve this folder with any static web server.

## Features

- Paste up to 1,000 identifiers, one per line.
- Validate 21-character CIN structure and decode listing flag, NIC code, state/UT code, incorporation year, company-type code and ROC registration number.
- Validate LLPIN in `AAA-1234` format and explain which fields are not encoded in an LLPIN.
- Field-specific error messages, mixed-input support, empty state, long-input safeguards and responsive layout.
- No backend, external API, account or user data transmission; validation runs in the browser.

## Important limitation

This is structural validation, not MCA registry verification. A correctly formatted CIN/LLPIN is not proof that the identifier has been allotted, that the entity exists, or that it is currently active. For authoritative status and company master data, verify through the Ministry of Corporate Affairs (MCA): https://www.mca.gov.in/.

The CIN format is: `[L|U][5-digit NIC][2-letter state/UT][4-digit year][3-letter company type][6-digit ROC number]`.

The LLPIN format used here is `AAA-1234`. LLPIN itself does not encode state, incorporation year, listing status or company type.

## Deployment: GitHub Pages

1. Create a **public** GitHub repository, e.g. `filesure-cin-checker`.
2. Upload `index.html` and `README.md` to the repository root. Keep `ai-chats/` for your genuine exported AI conversation files.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the Pages deployment and open the public URL shown on the Pages settings screen.

## Research references

- MCA data metadata: https://www.mcacdm.nic.in/docs/metadata.pdf
- Ministry of Statistics and Programme Implementation, ASI instruction manual (CIN structure and ownership codes): https://mospi.gov.in/sites/default/files/asi_results/Instruction-Manual-2023-24.pdf
- MCA portal: https://www.mca.gov.in/

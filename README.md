# TryHackme Writeups

Personal log of TryHackMe room

| Room | Topics | Status |
| :--- | :--- | :--- |
| [Wereville Git Recon](./wereville-git-recon/README.md) | Web Recon, PDF Metadata, `.git` Exposure | Done |
cat << 'EOF' > wereville-git-recon/README.md
# Wereville Git Recon

- **Platform:** TryHackMe
- **Category:** Web Recon, Metadata / OSINT, `.git` Exposure

## Summary
Correlated two web hosts: the first exposed an `/archive/` directory containing a report and staff references, while the second (`:8080`) exposed a `.git` repository. Manual object retrieval reconstructed the commit, file tree, and flag.

## 1. Reconnaissance and Enumeration
- Located `WerevilleGazetteAnnualReport2025.pdf`; extracted author handles (`jfrostwood`, `mholloway`, `pdanniston`, `amarchetti`) via `pdfinfo` and report contents.
- Found an accessible `.git/HEAD` (`ref: refs/heads/main`) on port `8080` and retrieved the commit hash `0f13550b4cb13e9f30c61d5b342c532d21e45bda` from `/.git/refs/heads/main`.

## 2. Manual Git Reconstruction and Extraction
- Initialized a separate local repository and downloaded the commit object into `.git/objects/0f/...`.
- Inspected metadata (`night-shift <dev@byte-lotus.internal>`, message `initial Byte Lotus guest platform`) and tree `fa45dbd69394ea9e13683d9efb6a0220daac59d4` using `git cat-file -p`.
- Listed `README.md`, `app.js`, and `index.html` with `git ls-tree -r`, read their blobs, and recovered the flag (`THM{REDACTED}`).

## 3. Remediation
- **Root Cause:** Exposed `.git` directory in the web root and internal identifiers left in PDF metadata.

- **Fix:** Block access to `/.git` at the web server level, exclude `.git` from deployment artifacts, and strip document metadata prior to publication.

# Official CI kernel certificate: run 47122836852 on commit 37adc2d4

`kernel-certificate-run47122836852.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15729073386) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/global-from-local-restart/actions/runs/47122836852 (conclusion: success)
- Commit: 37adc2d4d3b4cda00d15a7443c430ef357a49c13 (main, "Merge pull request #5 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 08:06 CT (14:06 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: 1042bf5d0026f85a358d9f76813bdc9fcf072779d431ba5060002db2f8e091c0

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at 37adc2d4 are identical to those on `main` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.30.0-rc1`
- build.log: `Build completed successfully (3 jobs).`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 6 theorems in 1 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 1 of 1 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 43953925665) are unchanged and kept as history.

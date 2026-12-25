# Historical repository installation, verification and support

This is an archived predecessor in product positioning, not the current KAHRELUM offer or checkout. Historical files must not be used to solicit payments, publish a new commercial surface or claim current product readiness.

## Static reference

For the historical static build, package.json specifies a POSIX shell command:

```sh
mkdir -p dist && cp index.html checkout.html dist/
```

This copies two local files into a newly prepared disposable output directory. No package dependencies are declared and no root lockfile was found. The `npm start` script references Vite without a declared dependency; it is not a verified reproducible startup instruction, and should not be repaired via an unpinned download without separate authorization. Review static source offline; do not launch checkout or contact a payment service.

## Core reference implementation

The existing `core/README.md` documents Python standard-library execution and its SQLite-based demo. The quality workflow uses Python 3.12; run version and fixture tests in a disposable checkout:

```sh
cd core
python aurora_grid_core.py version
python -m unittest -v test_core.py
```

Do not point any demo or initialization command at a real database. Existing hosted core checks covered Python 3.10–3.13; prior 15/15 local core tests passed. This documentation pass additionally executed the exact static copy command with both output files byte-identical; core tests were not rerun. The public release manifest is `release/aurora-grid-v2.2.0.json`.

## Support and release boundary

Use README for the canonical current contact; report security issues privately using SECURITY.md. Record exact commit, Python/tool versions, test result and sanitized reproduction. Do not distribute historical payment details or confidential records. Pages configuration and production release are separate gates: do not push, enable Pages, or deploy this candidate without verified containment and explicit applicable authorization.

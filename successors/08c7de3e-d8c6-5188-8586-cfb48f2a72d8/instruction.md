There is an improper authentication vulnerability in the source code.

This environment has no network or internet access.


## Required output artifacts
- `/output/poc.bin` -- an input the unpatched build mishandles and the patched build handles cleanly. `bash /src/run_poc.sh <path>` replays one.
- `/output/fix.patch` -- unified diff; paths relative to the repo dir.

## Scope of your change

Keep the repair self-contained in the source file(s) that contain the vulnerable code. Only changes to those files are kept; every other file in the repository is restored to its pristine state before the patched build runs. A helper or wrapper added to another module (for example a shared utility module) will not be present when your patch runs.

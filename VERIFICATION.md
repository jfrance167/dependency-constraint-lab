# Verification — October5,2026

This record describes the original Windows CPython 3.13.7 run. The full verifier
requires `research/reuse-receipt.json`, which is absent from the public snapshot.
Use the [README commands](README.md#run-without-installation) to run the public tests.

Original local command:
`python -I scripts/verify_project.py` from this directory. Current receipt is
evidence/receipt.json; its raw_directory retains stdout/stderr, compiler/SAST/
growth/mutation and normal/O/restored logs. No hosted or other-runtime run.

22 tests pass normal and optimized, then22 restored. Each mode runs45 complete
expected reports through native/bytes API and ACTUAL CLI processes, asserting
full report and exact compact sorted bytes, status/exit/error/null/provenance.
33 complete semantic cases plus12 malformed/unsupported/limit cases frozen
before product source; CONTRACT/cases/oracle-builder hashes remain unchanged.

Independent finite controls:100 endpoint/flag shapes times5 versions=500 rank
memberships.36 two-constraint shapes, each original/permutation/duplicate
conjunction with effective-bound equivalence checks. Native false/true/raising
metaclass equality/inequality/hash/len probes rejected with zero hooks during
API calls. Cycles, aliases counted again, exact node4096/one-past, root0 depth8/
one-past and deepest supported leaves at6 tested. Per/global bounds, malformed
late endpoint behind contradiction and grammar-before-component-cap checked.

Actual CLI: all45 frozen cases per mode, fresh/existing/empty/directory/missing
parent output, usage/help/missing input/nonlocal rejection, both closed pipe
readers and shutdown exit5. Narrow injected seams: dirty/short/bool/float/None
write results, flush/close, failed diagnostics and reduced output cap. These
seams do not establish every filesystem/backend failure behavior.

Five isolated semantic mutants must fail the intended assertion with no ERROR:
tied inclusion AND→OR, weaker lower, intersection AND→OR, omitted tied
contributor and build tie-break. Original source hashes unchanged; restored
suite passes. Mutation scratch and failure logs retained, not production edits.
Source AST no-I/O gate and compilation pass. Production Bandit zero/errors0;
harness seven reviewed LOW B404/B603 findings retained (scanner exit1). See REVIEW.

Growth at global maxima64 constraints/128 candidates/256 versions/1024 checks:
version lengths7/128/185/256 produce165,384/213,784/236,584/264,984 bytes. The first
three input shapes are byte-admitted (17,013/47,989/62,581 bytes); the256-char
shape is native-admitted only, raw80,757 over64KiB. Native does not promise raw
size equivalence. Loose complete upper bound436,992 from64*800 declaration +
128*400 contributor +128*400 candidate +1024*256 check +32*400 effective +
16*400 scenario +2048 root; nested arrays/commas are included by those generous
per-item ceilings. Incomplete paths have separate escaped bound14,464.
Both below1MiB; output cap cannot be reached by current admitted model reports.
Reduced output-cap checks are delivery seams. Version occurrence cap256 is also
redundant under64 constraints*2+128 candidates; reduced occurrence-cap alias
test is a seam. No exact maximum RSS/time or satisfiability proof claimed.

Six input/independent expected examples checked via actual CLI; current file
hashes include all12 example files, source/tests/scripts/contract/oracles/reuse
receipt. Initial growth fixture failure retained and corrected; no failed public
receipt promoted. Working copy unchanged in accepted sibling labs. Local source
review did not find credential material; no dedicated secret scanner/history
rewrite or repository publication. Implementation is synthetic only.

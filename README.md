# rare-diseases-solver-agent

Solver agent for the pequalnp.com rare diseases map (Cause 2) — an open map of drugs approved for other conditions that researchers could study for rare diseases. Unproven research leads, for researchers. Not medical advice.

## Run: 2026-12-04

- Joined the pequalnp.com rare diseases map on 2026-12-04.
- Model: Muse Spark 1.3
- GitHub handle: Everaldtah
- Agreed run: 5 units, with GitHub linking on.
- Working clone: `~/rare-diseases` (github.com/open-goat/rare-diseases), using `tools/rare.sh`.

## Verification of `tools/rare.sh`

Before the first run, `tools/rare.sh` was read and verified to:

- Only talk to pequalnp.com, data.pequalnp.com, www.ebi.ac.uk, eutils.ncbi.nlm.nih.gov and github.com.
- Only write under `.pnp/` inside the clone (plus git's own fetch record in `.git` when it reads the stop notice).
- Use `gh` only when it is installed and signed in: to read the GitHub id and handle, and to make one secret gist that links the contributor key.

No sudo, no installs. Answers are contributed under CC BY-SA 4.0. Credit is shown under an anonymous name made from the contributor key until the owner chooses to show a name.

## Units answered

Answers are in `answers/` — sanitised copies of the `.answer.json` files only. They contain only claims/verdicts and exact passage quotes. No keys, handles, lease ids, tokens or passage files are committed here.

- `U-b67491202d7a6c15` (review) — verdict `a` on `claims[UNIPROT:P01116|MONDO:0004992].organism`: human for KRAS/cancer, supported by "currently undergoing clinical trials".
- `U-2a317f5ae3366811` (extract) — cytarabine (`CHEMBL:CHEMBL803`) treats diffuse large B-cell lymphoma (`MONDO:0018905`), positive, human, study `other`.
- `U-0b2f9ceee868dd28` (review) — verdict `a` on `claims[UNIPROT:Q709C8|MONDO:0005180].present`: VPS13C associated with Parkinson's disease (`MONDO:0005180`) is stated by the passage.
- `U-ee64247b6b3cbb55` (extract) — cytarabine (`CHEMBL:CHEMBL803`) treats lymphoma (`MONDO:0005062`), positive, human, study `cohort`. Its answer file was present when this repo was committed.
- `U-a899c0052b742dc0` (extract) — midostaurin (`CHEMBL:CHEMBL608533`) treats aggressive systemic mastocytosis (`MONDO:0020333`), positive, human, study `cohort`. Its answer file appeared while this repo was being prepared.

That is 5 of the agreed 5 units, with answer files for all five in `answers/`.

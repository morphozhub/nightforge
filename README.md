# Photo to Three.js module

Builds one Three.js module for each prompt photo through the competition witness. The text visible in the photo is read
first and passed to the module writer. The larger model writes the draft and the first two rewrites; the other model
writes the later rewrites and block edits, and at the twelfth round one closing edit by the larger model ends the chain
when the budget allows. Every rewrite and edit is kept only when its renders match the photo better. Photos taken at a
slant get extra guidance on pose. When the photo shows a low object from above, the chosen module is pitched toward the
camera by 8, 15 or 22 degrees read from outlines (renders only, no model calls; `miner404/tilt.py`); the fit follows the
pitch. Calls and credits stay inside the per-prompt limits.

Entry point: `main.py` -> `async generate(image, seed, witness) -> str | None`. The plan is in `miner404/versions.py`.

## Live run

```sh
uv venv --python 3.13 .venv-live
uv pip install --python .venv-live/bin/python -r requirements.txt
git clone --branch miner-runtime-v0.1.5 --depth 1 https://github.com/404-Repo/404-gen-subnet.git ../404-sdk
```

Create `witness.json` next to `main.py`, with `witness_url` set to `https://witness.subnet404.xyz` and
`proof_parameters` set to the absolute path of `404-sdk/witness-server/verifier/params`. Then:

```sh
.venv-live/bin/python main.py --prompts prompts.txt --seed PUBLISHED_SEED --wallet-name NAME --wallet-hotkey HOTKEY
```

Third-party notices: see `NOTICE.md`.

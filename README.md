# hai-guardian model model-f9df463a7c09

Neural model container for the hai-guardian plugin, split into shards
with a manifest beside them at the repo root, so a clone of this tag is
the model directory. One tag per model; the plugin fetches the tag its
`plugin/model.json` pins, on the first session, into
`~/.hai-guardian/model/model-f9df463a7c09/`.

- source: HF `holistic-ai/guardian` @ `main` (commit `702c6ee3060fd657653050a781ee2257b37a9006`)
- sha256: `f9df463a7c09c4455e6b896d94feb0b5df50ae4e1e83e369dd96ca22ee025299`
- bytes: 342160970

Pin for the plugin:

```json
{"repo":"https://github.com/holistic-ai/hai-guardian-model.git","ref":"model-f9df463a7c09","totalBytes":342160970}
```

Fetch by hand (a local marketplace or an installer can pre-populate the
same directory; the engine accepts it as long as the manifest verifies):

```sh
git clone --depth 1 --single-branch --branch model-f9df463a7c09 https://github.com/holistic-ai/hai-guardian-model.git ~/.hai-guardian/model/model-f9df463a7c09
```

---
name: native-cosmos-branching
description: Pull the preview Cosmos DB emulator appliance and coordinate isolated writable data branches for parallel local or CI tasks, or use an assigned branch endpoint.
---

# Native Cosmos DB branching

One trusted coordinator runs the appliance. A worker only uses its assigned
endpoint and the **local emulator** credential. Never pass a registry token,
production credential or engine socket to workers.

## Coordinator: get the client and try the fixture

Run on a trusted, disposable Linux host with Python 3.10+, `venv`, and an
already-running Docker engine. Microsoft Container Registry (MCR) supports
anonymous pulls. Set `COSMOS_BRANCH_RUNTIME=podman` and export it before running
the commands for rootful Podman. Set `SKILL_DIR` to the directory
containing this installed skill (normally `.agents/skills/native-cosmos-branching`
in the project; use its absolute path before changing directories). From a new,
empty scratch working directory run the following in a **bash** shell:

```sh
set -euo pipefail
export COSMOS_BRANCH_RUNTIME="${COSMOS_BRANCH_RUNTIME:-docker}"
COSMOS_BRANCH_APPLIANCE_IMAGE="$(cat "$SKILL_DIR/image.txt")"
export COSMOS_BRANCH_APPLIANCE_IMAGE
"$COSMOS_BRANCH_RUNTIME" pull "$COSMOS_BRANCH_APPLIANCE_IMAGE"
exporter=$("$COSMOS_BRANCH_RUNTIME" create --pull=never "$COSMOS_BRANCH_APPLIANCE_IMAGE")
trap '"$COSMOS_BRANCH_RUNTIME" rm -v "$exporter" >/dev/null' EXIT
for file in client.py probe.py smoke.py; do
  "$COSMOS_BRANCH_RUNTIME" cp "$exporter:/app/$file" "./$file"
done
python3 -m venv .venv
.venv/bin/python -m pip install azure-cosmos==4.17.1
M2_SDK_KEY="$(.venv/bin/python -c 'import base64; from probe import KEY; print(base64.b64encode(KEY).decode())')"
export M2_SDK_KEY
unset PYTHONOPTIMIZE PYTHONPATH
export COSMOS_BRANCH_LIVE_TEST=1
.venv/bin/python -B -W error::ResourceWarning probe.py
.venv/bin/python -B -W error::ResourceWarning smoke.py
```

Pull the `preview` tag from the trusted installation's `image.txt` before each
session because the tag can move to a newer build. Never use a worker-supplied
image or fall back to `latest`, building locally, or another repository.
If the pull fails, stop and check the tag and network access to MCR. The exporter is a
stopped container; the client starts and cleans up the actual appliance. A
successful run requires at least one live REST test with no skips and the SDK's
`Nested appliance passed (` message confirming that the child inherited A,
B continued verified writes, and cleanup succeeded. This is a scripted test, not a
coding-agent benchmark.

## Coordinator: use your own fixture

In the same environment use `from client import Session` in your own Python
coordinator. Keep `with Session() as s:` open until the workers finish.

1. `base = s.base`; `s.call("start", base)` returns a host-loopback URL. Seed
   synthetic or approved test data and verify it through the ordinary SDK.
2. Quiesce writers, then `s.call("stop", base)` and `s.call("seal", base)`.
3. For each task, `child = s.call("fork", base)` then
   `endpoint = s.call("start", child)`. Assign that URL to that worker on the
   same host. Active branches have separate URLs.
4. To inherit a worker's edits, stop and seal **that worker's branch** and fork
   it. Keep the matching Git commit separately if the task needs the code too.
   Verify inherited and sibling values. Allow up to four active emulators and
   five total generations per session, including the base.
5. Stop active branches and exit the session normally. Never replay a mutation
   after a timeout with unknown outcome.

## Worker

Use the exact endpoint supplied by the coordinator. With the Python SDK use
`CosmosClient(endpoint, credential=key, enable_endpoint_discovery=False, retry_write=0)`.
Read an inherited value, perform the task, verify with a point read, and tell
the coordinator when writes have stopped. If the endpoint is absent or not
reachable, stop rather than substituting another endpoint.

# Cosmos DB branching for coding agents

**Public preview:** Database branching for the Linux vNext Azure Cosmos DB emulator.

Give each task a writable copy of the same test data, without loading it again.
Your application uses its usual Cosmos DB SDK. This works with the Linux vNext
**emulator** on a trusted development machine or CI runner, not a live Azure
account.

```mermaid
flowchart LR
    Seed["Seed once: $100 order<br/>Stop and seal"] --> A["Discount task<br/>Own endpoint: $90"]
    Seed --> B["Delivery task<br/>Own endpoint: $105"]
    A -->|"Stop and seal discount"| C["Coupon follow-up<br/>Inherits $90, writes $83"]
```

The delivery task can keep running while the follow-up starts. Branches share
unchanged storage but not writes. Pairing a branch with a Git commit is optional;
a data fork does not create a worktree.

## Try it with GitHub Copilot

1. Use a disposable Linux runner with Python 3.10+, `venv`, and Docker
   (Linux containers) or rootful Podman. The appliance runs privileged. Do not
   run untrusted code inside it or give workers access to the engine.
2. The skill pulls the branching appliance from Microsoft Container Registry
   (MCR). No registry login or Azure subscription is required. To download
   the pinned image ahead of time, run:

   ```sh
   docker pull mcr.microsoft.com/cosmosdb/cosmos-agent-branching@sha256:2f0a174cb6d54fbc3d7372844e571cd9fa6241b4a8a2b89ae6fc8155e069a3df
   ```

   For rootful Podman, replace `docker` with `podman`.
3. From your project, install the skill (requires Node.js and access to GitHub):

   ```sh
   npx skills add AzureCosmosDB/cosmos-branching --skill native-cosmos-branching --agent github-copilot -y
   ```

4. Ask your agent: **“Use native-cosmos-branching to pull the pinned appliance
   and run the REST and Python SDK checks. Do not build an image or count
   skipped tests as passes.”**
   On success, the child branch inherits its parent's changes, the sibling
   keeps writing, and the session cleans up its data.

The [skill](.github/skills/native-cosmos-branching/SKILL.md) includes the
verified image digest and the commands for testing your own application. No
implementation repository, Dockerfile, or Compose project is needed. The first
run needs network access to MCR for the appliance and emulator, and to PyPI.
Session data is disposable: it is removed when the session closes. There is
no native diff, merge or transfer to another runner.

## Try it on a task from your own app

These are example prompts to adapt to your tests, not bundled demos. Use
synthetic or approved fixtures and run the branches on the same host.

**Test two checkout changes without competing for the last item.**
“Use the branching skill to seed one unit of inventory. On one branch, run
my reservation test; on another, run my sold-out test. Verify the reservation
leaves zero units on the first branch. On the second, verify there is still
one unit before selling it, then check that a second purchase is rejected.”

**Rehearse a document backfill before changing the reader.**
“Seed three synthetic customer profiles: one with the old address format, one
already converted, and one with no address. Fork two branches. Run my backfill
on one and leave the other untouched. Read back the same three IDs on both:
only the old address on the backfill branch should have changed.”

**Hand a reproduced bug to a second agent without replaying the setup.**
“Use my synthetic subscription fixture to reproduce a renewal bug that leaves
two pending invoices. Once reproduced, stop writes and seal that branch. Give
the fix agent a child branch and the matching code revision. Have it verify
that both pending invoices are there *before* testing the repair. Fork a
second child from the same sealed parent as a control: it should still show
the bug after the repair on the first child.”

## Troubleshooting image pulls

If the pull fails, check network access to MCR and compare the image reference
with the [digest pinned by the skill](.github/skills/native-cosmos-branching/image.txt).
Use the [MCR tag list](https://mcr.microsoft.com/v2/cosmosdb/cosmos-agent-branching/tags/list)
to check availability. A Docker image name isn't a browser download URL.

## Report a branching issue

Report problems with the skill or the branching appliance in the
[Azure Cosmos DB Emulator issue tracker](https://github.com/Azure/azure-cosmos-db-emulator-docker/issues?q=is%3Aissue%20state%3Aopen%20label%3AcosmosEmulatorVnextPreview).
If you don't see a matching issue, [file a vNext emulator bug report](https://github.com/Azure/azure-cosmos-db-emulator-docker/issues/new?template=bug-report-for-vnext-emulator.md).
Include "branching" in the title, your operating system, your container runtime
and version, and steps to reproduce the problem using synthetic data.
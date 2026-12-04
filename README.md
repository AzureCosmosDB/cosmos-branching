# Cosmos DB branching for coding agents

Give each task a writable copy of the same test data, without loading it again.
Your application uses its usual Cosmos DB SDK. This works with the Linux vNext
**emulator** on a trusted development machine or CI runner, not a live Azure
account.

**Bug bash candidate, not a public preview.** Invited testers need access to
both this repository and the image. The skill pins the [current candidate](.github/skills/native-cosmos-branching/image.txt)
by digest so everyone tests the same build. You do not need to build it yourself.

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

1. For the tested path, use a disposable Linux runner with Python 3.10+, `venv`, and Docker
   (Linux containers) or rootful Podman. The appliance runs privileged. Do not
   run untrusted code inside it or give workers access to the engine.
2. Obtain read access to this repo and the [appliance package](https://github.com/AzureCosmosDB/cosmos-agent-branching/pkgs/container/cosmos-agent-branching%2Fappliance).
   Authenticate the same engine and user that will run the skill, e.g.
   `docker login ghcr.io` with a GitHub credential authorized to read the package.
   Anonymous pulls are not supported. Never paste credentials into an agent prompt.
3. From your project, install the skill (requires Node.js and access to GitHub):

   ```sh
   npx skills add AzureCosmosDB/cosmos-branching --skill native-cosmos-branching --agent github-copilot -y
   ```

4. Ask your agent: **“Use native-cosmos-branching to pull the pinned emulator
   image and run the sibling and follow-up smoke test. Do not build an image.”**

The [skill](.github/skills/native-cosmos-branching/SKILL.md) includes the
verified image digest and the commands for testing your own application. No
implementation repository, Dockerfile, or Compose project is needed. The first
run needs network access to GHCR, the emulator's image registry and PyPI.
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

## What to check in the bug bash

- **First run:** The smoke test should report that a child inherited branch A's
  changes, branch B kept writing, and cleanup succeeded. It uses synthetic data;
  the order prices in the diagram illustrate the workflow, not literal test output.
- **Your own test:** Try one of the prompts above with an existing test. Note
  how long it takes to get a trustworthy result compared with your usual setup.
- **Blocked at pull?** A successful `docker login` alone does not grant package
  access. If the pinned digest returns `denied` or `manifest unknown`, ask the
  organizer to confirm your package access and digest. For GitHub Actions, the
  **calling repository** needs package read access too. Do not switch to `latest`.

When reporting a problem to the organizer, include the image digest, OS and CPU
architecture, Docker or Podman version, the first failing step, and what you
expected. Do not include credentials, customer data, or unredacted logs.
# Cosmos DB branching for coding agents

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

## Try the testing candidate

1. Use a disposable Linux runner or trusted host with Python 3.10+ and Docker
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
👉 https://github.com/GitDigital-Solana/gds-compliance-guard



🧩 Repository  — gds-compliance-guard

1. Repository Overview

Name: gds-compliance-guard  
Purpose:  
A GitHub App that enforces compliance rules across the GitDigital Solana ecosystem:

- KYC/AML checks  
- Sanctions list validation  
- Identity registry verification  
- RWA compliance enforcement  
- PR compliance scanning  
- Workflow blocking for violations  
- Automated compliance reports  

This is your Solana compliance enforcement engine.

---

2. Folder Structure

`text
gds-compliance-guard/
  .github/
    workflows/
      ci.yml
      compliance-test.yml
  src/
    index.ts
    config.ts
    github/
      client.ts
      pr-commenter.ts
      file-service.ts
    compliance/
      engine.ts
      rules-engine.ts
      sanctions-checker.ts
      identity-checker.ts
      rwa-checker.ts
      report-generator.ts
    webhooks/
      router.ts
      handlers/
        pull_request.ts
        push.ts
  rules/
    sanctions-list.json
    compliance-rules.yml
    identity-rules.yml
  docs/
    architecture.md
    compliance-flow.md
    rule-format.md
  test/
    engine.test.ts
    rules-engine.test.ts
  app.yml
  package.json
  tsconfig.json
  README.md
  .eslintrc.cjs
  .gitignore
`

---

3. README.md

`markdown

GDS Compliance Guard

GDS Compliance Guard is a GitHub App that enforces KYC/AML, sanctions, identity, and RWA compliance rules across the GitDigital Solana ecosystem.

It prevents non-compliant code, metadata, or registry updates from being merged.

Features

- KYC/AML validation
- Sanctions list checks
- Identity registry verification
- RWA compliance enforcement
- PR compliance scanning
- Automated compliance reports
- Custom rule definitions

Example PR comment

`
🛑 Compliance Check Failed

Issues:
1. Author wallet not found in identity registry
2. RWA metadata missing required compliance fields
3. Sanctions list match detected (HIGH severity)

Merge blocked until resolved.
`

Configuration

Add .gds-compliance.yml:

`yaml
rules:
  identity: true
  sanctions: true
  rwa: true

blockonviolation: true

reporting:
  enabled: true
  severity_threshold: "medium"
`

Events

- pull_request
- push

Development

`bash
pnpm install
pnpm dev
`

License

MIT
`

---

4. app.yml

`yaml
name: GDS Compliance Guard
url: https://github.com/apps/gds-compliance-guard
hook_attributes:
  url: https://your-domain.com/webhooks/github
redirect_url: https://your-domain.com/app/callback
callback_urls:
  - https://your-domain.com/app/callback
public: false
default_permissions:
  contents: read
  metadata: read
  pull_requests: write
default_events:
  - pull_request
  - push
`

---

5. GitHub Actions: ci.yml

`yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: pnpm install
      - run: pnpm lint
      - run: pnpm test
`

---

6. GitHub Actions: compliance-test.yml

`yaml
name: Compliance Test

on:
  workflow_dispatch:

jobs:
  simulate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Simulating compliance checks..."
`

---

7. src/index.ts

`ts
import { createNodeMiddleware, Webhooks } from "@octokit/webhooks";
import { App } from "@octokit/app";
import { createServer } from "http";
import { router } from "./webhooks/router";

const appId = process.env.APP_ID!;
const privateKey = process.env.PRIVATE_KEY!;
const webhookSecret = process.env.WEBHOOK_SECRET!;

const app = new App({ appId, privateKey });
const webhooks = new Webhooks({ secret: webhookSecret });

router(webhooks, app);

const middleware = createNodeMiddleware(webhooks);

const port = process.env.PORT || 3008;
createServer(middleware).listen(port, () => {
  console.log(GDS Compliance Guard running on :${port});
});
`

---

8. Webhook Router

`ts
import type { Webhooks } from "@octokit/webhooks";
import type { App } from "@octokit/app";
import { handlePullRequest } from "./handlers/pull_request";
import { handlePush } from "./handlers/push";

export function router(webhooks: Webhooks, app: App) {
  webhooks.on("pull_request", (event) => handlePullRequest(event, app));
  webhooks.on("push", (event) => handlePush(event, app));
}
`

---

9. Compliance Engine

src/compliance/engine.ts

`ts
import { RulesEngine } from "./rules-engine";
import { SanctionsChecker } from "./sanctions-checker";
import { IdentityChecker } from "./identity-checker";
import { RwaChecker } from "./rwa-checker";

export class ComplianceEngine {
  constructor(private config: any) {}

  async run(context: any) {
    const findings = [];

    if (this.config.rules.sanctions) {
      findings.push(...SanctionsChecker.check(context));
    }

    if (this.config.rules.identity) {
      findings.push(...IdentityChecker.check(context));
    }

    if (this.config.rules.rwa) {
      findings.push(...RwaChecker.check(context));
    }

    return RulesEngine.evaluate(findings, this.config);
  }
}
`

---

10. Sanctions Checker

src/compliance/sanctions-checker.ts

`ts
import sanctions from "../../rules/sanctions-list.json";

export const SanctionsChecker = {
  check(context: any) {
    const findings = [];
    const author = context.author;

    if (sanctions.includes(author.wallet)) {
      findings.push({
        severity: "high",
        message: Wallet ${author.wallet} appears on sanctions list
      });
    }

    return findings;
  }
};
`

---

11. Identity Checker

src/compliance/identity-checker.ts

`ts
export const IdentityChecker = {
  check(context: any) {
    const findings = [];

    if (!context.identityRegistry[context.author.wallet]) {
      findings.push({
        severity: "medium",
        message: "Author wallet not found in identity registry"
      });
    }

    return findings;
  }
};
`

---

12. RWA Checker

src/compliance/rwa-checker.ts

`ts
export const RwaChecker = {
  check(context: any) {
    const findings = [];

    if (context.rwaMetadata && !context.rwaMetadata.compliance) {
      findings.push({
        severity: "medium",
        message: "RWA metadata missing compliance section"
      });
    }

    return findings;
  }
};
`

---

13. Rules Engine

src/compliance/rules-engine.ts

`ts
export const RulesEngine = {
  evaluate(findings: any[], config: any) {
    const violations = findings.filter(
      (f) => f.severity !== "low"
    );

    return {
      findings,
      violations,
      block: config.blockonviolation && violations.length > 0
    };
  }
};
`

---

14. Sanctions List Example

rules/sanctions-list.json

`json
[
  "Wallet111111111111111111111111111111111",
  "Wallet222222222222222222222222222222222"
]
`

---


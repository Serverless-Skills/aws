# s8sskills / aws

Serverless skills for **Amazon Web Services** — reusable, agent-ready instructions that teach your AI coding agent how to build and deploy serverless apps on AWS.

Part of [s8sskills](https://s8sskills.com): one skill pack per cloud vendor.

## Install

Install every skill in this pack into your agent (Claude Code, etc.):

```sh
npx skills add s8sskills/aws
```

Or install a single skill:

```sh
npx skills add https://github.com/s8sskills/aws/tree/main/skills/lambda-deploy
```

`npx skills` is the open agent-skills installer ([vercel-labs/skills](https://github.com/vercel-labs/skills)).
It drops each skill into your agent's skills directory (e.g. `.claude/skills/`), where the agent picks it up automatically when a task matches the skill's `description`.

## Skills

| Skill | What it does |
| --- | --- |
| [`aws-project-setup`](skills/aws-project-setup/SKILL.md) | Configure AWS CLI credential profiles, default region, check active identities, and verify basic permissions. |
| [`lambda-deploy`](skills/lambda-deploy/SKILL.md) | Package and deploy standalone serverless functions to AWS Lambda using Zip, container images, SAM, or the Serverless Framework. |
| [`app-runner-deploy`](skills/app-runner-deploy/SKILL.md) | Deploy fully-managed serverless containers directly from source code or container registries using AWS App Runner. |

## Layout

Skills follow the standard discovery layout — one directory per skill, each with a `SKILL.md` whose YAML frontmatter declares `name` and `description`:

```
skills/
  aws-project-setup/SKILL.md
  lambda-deploy/SKILL.md
  app-runner-deploy/SKILL.md
```

## Contributing

New AWS serverless skill ideas welcome (ECS Fargate, API Gateway, DynamoDB, SAM templates, CDK scaffolding, Step Functions, IaC with Terraform). Add a `skills/<name>/SKILL.md` with `name` + `description` frontmatter and open a PR. Keep each skill focused on one task, with concrete commands and a verification step.

## License

See [LICENSE](LICENSE).

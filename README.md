# Agentforce DX Pro Code Test Drive

A repository space for Salesforce Agentforce DX Pro Code Test Drive exercises, experiments, and related development notes.

## Current repository status

This repository is currently empty apart from this README. No Salesforce source, metadata, tests, or runnable application has been committed yet.

## Suggested repository organization

As implementation work is added, keep Salesforce DX artifacts organized using the standard project structure:

```text
afdx-pro-code-testdrive/
├── force-app/
│   └── main/
│       └── default/
│           ├── classes/
│           ├── triggers/
│           ├── objects/
│           ├── flows/
│           └── lwc/
├── manifest/
├── scripts/
├── sfdx-project.json
└── README.md
```

Only add folders and metadata that are actually used by the project.

## Suggested workflow

1. Install and authenticate the Salesforce CLI.
2. Initialize or configure the Salesforce DX project.
3. Add the required metadata and source files.
4. Validate deployments against the target org before deploying.
5. Add Apex tests and document test coverage and setup requirements.
6. Never commit access tokens, private keys, passwords, or org-specific secrets.

## Author

**Karthikeyan K**

[GitHub repository](https://github.com/karthikeyank98547-bit/afdx-pro-code-testdrive)

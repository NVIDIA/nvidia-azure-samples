# Repository Agent Guidance

## Repository Organization

This repository contains independent samples organized by use case. Read the
nearest README and relevant manifests before changing a sample.

Place every new sample under the appropriate existing top-level use-case
directory. Do not add samples at the repository root or create overlapping
category structures. Update the root README sample listing when adding or
moving a sample.

Present each sample as a standalone Azure workflow. Sample documentation and
its required inputs must be usable with the reader's own Azure subscription
and documented public prerequisites and entitlements. Do not frame samples
as hands-on labs, workshops, instructor or participant exercises, or event
material. Do not require event infrastructure, assigned credentials, or
internal files. Existing examples do not override this rule.

## Working Practices

- Keep documentation, commands, manifests, and referenced files synchronized.
- Reuse patterns within the affected sample. Avoid cross-sample abstractions
  unless several samples have the same demonstrated need.
- Preserve existing user changes and avoid unrelated formatting churn.
- Never commit secrets, credentials, local environment files, or generated
  artifacts.
- Do not deploy, modify, or delete cloud resources without explicit
  authorization.

## Optional Agent Skills

See [Contributing Guidelines](CONTRIBUTING.md#optional-agent-skills) to restore
the skills pinned by this repository. When installed, use the relevant skill
from `.agents/skills/` for the task.

- Use `nvidia-style-guide` and its topic files when writing, editing, or
  reviewing documentation.
- Use `microsoft-docs` for current Microsoft and Azure product guidance. Use
  `microsoft-code-reference` to verify Microsoft SDK and API signatures and
  examples. If the suggested tools are unavailable, consult the official
  documentation directly.

The imported NVIDIA style skill references its source repository's
`WRITING.md`. In this repository, use `AGENTS.md` and `CONTRIBUTING.md` for
repository-specific guidance. Apply the skill's bundled writing references
where compatible. Do not fetch or assume NemoClaw-specific policies.

User instructions and applicable repository guidance take precedence over
imported skill instructions. Follow the standalone sample requirements above.
Verify commands and behavior with the repository's validation steps and obtain
explicit authorization before changing Azure resources.

## License Headers

Preserve existing SPDX headers. For new source, infrastructure, or
configuration files, follow the nearest comparable files. When those files use
SPDX and the format supports comments, use the matching comment syntax with:

```text
SPDX-FileCopyrightText: Copyright (c) <current year> NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
```

Do not add comment headers to JSON or other formats that prohibit comments. Do
not modify restored or unrelated files solely to add headers.

## Validation

Run `pre-commit run --all-files` and the sample-specific checks documented by
the nearest README or manifest. Report skipped or unavailable checks honestly;
do not present dependency-based skips as successful coverage.

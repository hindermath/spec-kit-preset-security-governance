# Security Governance – User guide

<!-- current-package: 0.7.6 -->

[Deutsch](user-guide.md) · [English overview](../README.EN.md) · [Technical reference](../README.md)

**v0.7.6** · [Release](https://github.com/hindermath/spec-kit-preset-security-governance/releases/tag/v0.7.6) · [Version notes v0.7.6](release-0.7.6-validation.md) · [Earlier record v0.7.3](release-0.7.3-validation.md)

[Start](#start) · [Example](#example) · [Terms](#terms) · [Roles](#routing) · [Troubleshooting](#help) · [Sources](#references)

<a id="start"></a>

## First steps

Find out which security rules apply to your project.

For first-year apprentices and above in all four IHK IT occupations. No Spec Kit experience is needed. A preset adds templates or rules to your project.

For IT specialists (application development, systems integration, data and process analysis, digital networking), IT systems electronics technicians, IT systems management trainees and digitalisation management trainees.

Open the root of your initialized Spec Kit project, the folder containing `.specify`. Check the path with `Get-Location` in PowerShell 7 or `pwd` in Bash.

Check the installation with these two terminal commands first. If the preset is missing, see [installation](../README.EN.md).

~~~text
specify preset info security-governance
specify preset resolve standard-applicability-template
~~~

Expect `info` to show `security-governance` at v0.7.6. `resolve` shows which source provides the template. Check that source before use. If it differs, check the project profile first.

<a id="example"></a>

## Worked example

An order service receives data over the network. Who may read orders? Describe how to check this. Mark any missing check as open and name the person responsible.

Describe a new HTTP API, its data and planned release.

Example for your AI assistant chat. Replace sample paths and use only approved data.

~~~text
Use standard-applicability-template and asvs-verification-template for my HTTP API. Plan docs/security/asvs-verification.md and specific verification tasks. Do not run scanners yet.
~~~

**Check the result**

Applicability and verification scope are explained; tasks name open tests, owners and evidence paths. Empty templates are not assessments.

Discuss open questions. Get the required approval before making changes or delivering work.

Use `security-checklist-template` to record external tools and their
helpers. Compare profiles, connections and side effects with the approved
scope. Give each attempt its own `toolRunId`. An unresolved helper stays
`Open` even after a successful retry. Never carry exceptions forward.

<a id="terms"></a>

## Terms and evidence

- **ASVS:** OWASP application-security verification catalogue; explicitly choose scope.
- **SBOM / VEX:** Component inventory / reasoned statement about whether a known vulnerability affects the product.
- **MSL:** Memory-safe language; it does not automatically prevent all security faults.

A checksum (hash) helps you detect changes to a file. Keep the original evidence. Where used, `Applicable` means relevant, `N/A` needs a reason and `Open` means unresolved. Record who will follow up and what they should do.

<a id="routing"></a>

## Commands and roles

A role describes the type of task. The table shows the assignments in [model-routing.json](../model-routing.json).

| Command | Role |
|---|---|
| `speckit.specify` | `frontier-reasoning` |
| `speckit.plan` | `frontier-reasoning` |
| `speckit.tasks` | `frontier-reasoning` |

Installation leaves the model unchanged. Where roles overlap, the autonomous workflow uses the strongest required role. Priority orders templates. Even an access check can use quota and needs separate approval.

<a id="help"></a>

## Troubleshooting

A missing scanner is not a passing test. An open legal question needs a responsible human; educational use is not a blanket exemption.

If a command is missing, compare the installed version with the package details. Ask your mentor if unsure. Keep the checks enabled.

The goals are clear language at CEFR B2 and the applicable WCAG 2.2 AA criteria. Check keyboard navigation and screen reader output. List any tests you could not perform.

<a id="references"></a>

## Sources and templates

- [`msl-applicability-template`](../templates/msl-applicability-template.md)
- [`standard-applicability-template`](../templates/standard-applicability-template.md)
- [`security-checklist-template`](../templates/security-checklist-template.md)
- [`secure-coding-language-rules-template`](../templates/secure-coding-language-rules-template.md)
- [`dependency-audit-template`](../templates/dependency-audit-template.md)
- [`asvs-verification-template`](../templates/asvs-verification-template.md)
- [`supply-chain-evidence-template`](../templates/supply-chain-evidence-template.md)
- [`cra-applicability-template`](../templates/cra-applicability-template.md)
- [`regulatory-applicability-template`](../templates/regulatory-applicability-template.md)
- [`gdpr-applicability-template`](../templates/gdpr-applicability-template.md)
- [`ai-act-applicability-template`](../templates/ai-act-applicability-template.md)
- [`nis2-applicability-template`](../templates/nis2-applicability-template.md)
- [`dora-applicability-template`](../templates/dora-applicability-template.md)

These names identify available starters; they are not an instruction to create every file. Reuse existing suitable evidence. JSON field names remain technical identifiers, not translated keys.

- [Manifest and prerequisites](../preset.yml)
- [Stable command-role contract](../model-routing.json)
- [Documentation scope, review and test limits](documentation-closeout.md)

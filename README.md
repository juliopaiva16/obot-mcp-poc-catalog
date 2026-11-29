# Obot MCP catalog POC

Public, secret-free Git catalog for testing **discovery and configuration templates** in Obot. It does not deploy any MCP server or create a vMCP.

## Use in Obot

- Git source URL: `https://github.com/juliopaiva16/obot-mcp-poc-catalog`
- Obot access policy during this POC: `admin` only.
- Do not deploy a server or create a vMCP from this source yet. Hosted server deployments execute third-party packages on the Obot backend.
- Required credential fields are intentionally empty. Never put API keys, PATs, passwords, kubeconfigs, or customer data in this repository.
- Entries are templates: confirm the upstream version, endpoint, permissions, egress, and data handling before deployment.

`.obotcatalogs` limits Obot discovery to `servers/*.yaml`. The remaining candidates below are documented for completeness, but are not represented as deployable entries because they need local resources, have unresolved compatibility, or lack a verified Obot configuration.

## Catalog entries

| Entry | Status in this POC | Notes |
| --- | --- | --- |
| `mcp-atlassian-dc` | Template, not deployed | Jira/Confluence Data Center; pins `mcp-atlassian` 0.24.8 and fixes `READ_ONLY_MODE=true`. Requires real DC URLs and PATs before use. |
| `jenkins-mcp-remote` | Endpoint template, not deployed | Requires the Jenkins MCP plugin, its Streamable HTTP URL, and a least-privilege Jenkins identity. No Jenkins host was supplied. |
| `openshift-mcp-remote` | Endpoint template, not deployed | Requires an independently deployed MCP endpoint, verified authentication, and a least-privilege cluster identity. Kubernetes RBAC is the real boundary. |
| `testingbot` | Template, not deployed | Pins the vendor package. `tb_login` can work without a pasted key, but device/browser tests can incur cost, use a hosted grid, and have write/tunnel tools. Requires service approval before any deployment or use. |
| `testsy` | Remote template, not deployed | Uses the vendor's documented endpoint and a blank bearer-token input. Runs use the vendor workspace and can mutate test projects or consume quota. Requires SaaS/data-retention approval. |
| Context7 | Already in Obot's default catalog | Reuse that entry; do not create a duplicate in this source. |

## Reviewed candidates not made deployable here

| Candidate | Why it is not a runnable catalog entry in this POC |
| --- | --- |
| AgileTest MCP | The vendor documents read-only test data, but the MCP endpoint/auth and compatibility with the company's Jira Data Center are not confirmed. |
| FastQA | Local browser/test-target context; not a shared Obot browser service. A hosted deployment needs a deliberate browser image, target allowlist, and test account. |
| Wrangl | An API-to-MCP generator, not a Bitbucket DC connector by itself. Needs a curated, version-matched OpenAPI spec and a reviewed GET-only tool set. |
| CodeRabbit MCP | Full product tools require GitHub Cloud; not the company's Bitbucket Server/Data Center. |
| repomap | Local checkout/index. A central Obot process would see its own filesystem, not each developer's working tree. |
| OpenAdapt | Local desktop/GUI automation; not a shared Obot workload and can perform real UI actions. |
| Serena | Keep local beside each checkout for LSP/workspace access. Do not centralize in this Obot instance. |
| `MatanYemini/bitbucket-mcp` | Current implementation targets Bitbucket Cloud API routes, not Bitbucket Data Center. It also exposes write tools. |
| Playwright | Already configured as an optional local client MCP and disabled by default; not a shared browser for Obot. |

## Validation and source hygiene

- Catalog definitions use version-pinned packages and contain no secret values.
- Validate with `obot mcp validate-catalog .` before syncing.
- Review any later change before syncing. Syncing definitions does not deploy a server; adding an entry to a vMCP is a separate, explicit step.
- This is a throwaway POC catalog, not the company's approved production catalog.

## Primary sources

- [Obot Git catalogs and schema](https://docs.obot.ai/configuration/mcp-server-gitops/)
- [Obot hosted server runtimes and isolation](https://docs.obot.ai/concepts/mcp-hosting/)
- [Obot MCP access layers](https://docs.obot.ai/mcp-gateway/access/)
- [MCP Atlassian](https://github.com/sooperset/mcp-atlassian)
- [Jenkins MCP plugin](https://plugins.jenkins.io/mcp-server/)
- [OpenShift MCP server](https://github.com/openshift/openshift-mcp-server)
- [TestingBot MCP](https://github.com/testingbot/mcp-server)
- [Testsy MCP documentation](https://testsy.dev/docs/mcp/)
- [Bitbucket DC REST API](https://developer.atlassian.com/server/bitbucket/rest/v1000/intro/)

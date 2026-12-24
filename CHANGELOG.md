# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.9.0, 2026-12-24

- **Breaking:** `User.Username` changed from `*string` to `string` with `json:"username"`. In `CreateUserResponse`, the `JSON201` field and `GetJSON201` method return a struct whose `Username` is now `string` instead of `*string`. Callers must stop dereferencing these fields and drop the `nil` checks.
- Added the optional `ExpiresAt` field (`*time.Time`) on `ApiKey` and `CreateApiKeyRequest`. It sets when the key stops working. It is absent only for a key created before keys expired.
- Added the `Code` field (`string`) on `EndUserErrorEvent`. It is `context_limit_exceeded`, `step_transition_limit_exceeded` or `failed`, and new values may be added.
- Updated doc comments: `EndUserErrorEvent`, `ApiKey.MaskedSecretKey` (example prefix `vk1q_***`), `TrustedTokenIssuer.Enabled` (disabling also refuses later requests from users already signed in), and the `session.caller` reference in the tool types (a trusted token issuer user id is `<iss>|<sub>`).
- Some generated types and functions moved between generated files. Their definitions are unchanged.

## v0.8.1, 2026-12-18

- Documentation only: no exported API changes.
- Updated the `Agent.Enabled` doc comment. A disabled agent returns `403` when a session or conversation is created on it, directly or through an alias, and for `input_message`, `compact` and `tool_output` inputs. Its scheduled executions fail. `interrupt`, `notice` and `handover` inputs are still accepted, and reads still work.
- Updated the `AllowedUrlsAgentSecretDestinations.Urls` doc comment: `http` is also accepted for a URL under the deployment's own API base URL.
- Updated the `MaxExecutionTimeSeconds` doc comment on the tool types and tool configuration types. It now says that `sandbox_exec_20261217` programs run for at most 300 seconds.
- Updated the `Project` doc comment to say it takes a GCP project ID or project number.
- Updated the doc comments of `GetSessionArtifact` and `GetSessionArtifactWithResponse` on `Client` and `ClientWithResponses`. The artifact response sets `X-Content-Type-Options: nosniff` and, except for PDFs, a sandboxing `Content-Security-Policy`. HTML, SVG, XML and JavaScript artifacts are sent as attachments.

## v0.8.0, 2026-12-15

- **Breaking:** `ClientInterface` gained 25 methods for evaluations, evaluation runs, scenarios and simulations, such as `CreateEvaluation`, `ListEvaluationRuns`, `CancelEvaluationRun`, `CreateScenario` and `CancelSimulation`. `ClientWithResponsesInterface` gained the matching `...WithResponse` methods. Code that implements either interface, such as a mock, must add the new methods. Callers of the concrete clients are not affected.
- Added evaluation endpoints on `Client` and `ClientWithResponses`: `CreateEvaluation`, `GetEvaluation`, `ListEvaluations`, `UpdateEvaluation` and `DeleteEvaluation`, each with request and response types such as `CreateEvaluationRequest` and `ListEvaluationsResponse`.
- Added evaluation run endpoints: `CreateEvaluationRun`, `GetEvaluationRun`, `ListEvaluationRuns`, `ListEvaluationRunResults` and `CancelEvaluationRun`. New types include `EvaluationRun`, `EvaluationRunResult`, `EvaluationRunStatus`, `EvaluationRunPlan`, `EvaluationRunFailureCode` and `EvaluationRunEndReasonCode`.
- Added scenario endpoints: `CreateScenario`, `GetScenario`, `ListScenarios`, `UpdateScenario` and `DeleteScenario`.
- Added simulation endpoints: `CreateSimulation`, `GetSimulation`, `ListSimulations`, `CancelSimulation` and `DeleteSimulation`.
- Added evaluator and criterion types: `Evaluator`, `AgentEvaluator`, `AgentCriterion`, `CriterionResult`, `CriterionResultStatus` and `Evidence`.
- Added `AgentToolConfiguration.AsSimulatorActionToolConfiguration`, `FromSimulatorActionToolConfiguration` and `MergeSimulatorActionToolConfiguration`.
- Added the `Audience` field to `CreateTrustedTokenIssuerRequest`.
- Moved generated code between the `client_00N.gen.go` files, and added `client_006.gen.go`. This changes no exported names.

## v0.7.1, 2026-12-11

- Added typed agent secrets. `AgentSecrets` has a new `TypedSecrets` field (`map[string]TypedAgentSecret`), and `UpdateAgentSecretsRequest` and `ReplaceAgentSecretsRequest` have an optional `TypedSecrets` field.
- Added the `TypedAgentSecret` union with `StaticAgentSecret` and `OAuthClientCredentialsAgentSecret`, plus `TypedAgentSecretBase`. A typed secret resolves only in a built-in tool's credential field and goes only to its `destinations`.
- Added `OAuthClientCredentialsAgentSecretClientAuthMethod` with `OAuthClientCredentialsAgentSecretClientAuthMethodClientSecretBasic` and `OAuthClientCredentialsAgentSecretClientAuthMethodClientSecretPost`. `Valid` accepts both.
- Added the `AgentSecretDestinations` union with `AllowedUrlsAgentSecretDestinations` and `UnrestrictedAgentSecretDestinations`.
- Added the `JSON422` field and `GetJSON422` method on `ListOutstandingClientToolCallsResponse`, `ListAliasRoutedOutstandingClientToolCallsResponse` and `ListEndUserAliasRoutedOutstandingClientToolCallsResponse`.
- Updated the `AgentSecrets` doc comment to describe plain and typed secrets.
- Raised the minimum Go version in `go.mod` from 1.26.11 to 1.26.12, which fixes the `net/http` vulnerabilities GO-2026-7052, GO-2026-7051 and GO-2026-7049 found by govulncheck. The development image uses `golang:1.26.12-trixie`.

## v0.7.0, 2026-12-09

- **Breaking:** `ApiKey.SecretKey` changed from `string` to `*string` with `json:"secret_key,omitempty"`. `AppClient.ClientSecret` changed from `string` to `*string` with `json:"client_secret,omitempty"`. The API now returns each secret only in the response that creates the key or client, so callers must dereference these fields and handle `nil`.
- Added the `ApiKey.MaskedSecretKey` field (`string`). It holds the key type prefix followed by `***`, such as `zqt_***`, and cannot authenticate requests.
- Updated the `EndUserEvent` doc comment: client tool `tool_output` events keep `resolved_argument_overrides` with secret values masked, and `tool_input` events omit `argument_override_paths` unless `tool_calls` is revealed.

## v0.6.1, 2026-12-05

- Documentation only: the `BaseDoceboSourceConfiguration` comment now says the Docebo incremental run skips a dataflow report the tenant rejects with HTTP 400, 404 or 410, and fails when the tenant rejects more than half of two or more reports in the window. No API changes.

## v0.6.0, 2026-12-03

- **Breaking:** `ClientInterface` gained `UpdateEndUserAliasRoutedSession` and `UpdateEndUserAliasRoutedSessionWithBody`. `ClientWithResponsesInterface` gained `UpdateEndUserAliasRoutedSessionWithResponse` and `UpdateEndUserAliasRoutedSessionWithBodyWithResponse`. Code that implements either interface, such as a mock, must add the new methods. Callers of the concrete clients are not affected.
- Added the session update call `UpdateEndUserAliasRoutedSession` and its helpers `NewUpdateEndUserAliasRoutedSessionRequest`, `NewUpdateEndUserAliasRoutedSessionRequestWithBody`, `ParseUpdateEndUserAliasRoutedSessionResponse`, `UpdateEndUserAliasRoutedSessionParams`, `UpdateEndUserAliasRoutedSessionJSONRequestBody` and `UpdateEndUserAliasRoutedSessionResponse`. It sends a PATCH that changes the description of a session the caller owns, addressed by alias. The body type is `UpdateEndUserSessionRequest` with an optional `Description`.
- Added the Google Sites pipeline source: `GoogleSitesSourceConfiguration`, `UpdateGoogleSitesSourceConfiguration` and `BaseGoogleSitesSourceConfiguration`, with `MatterId`, `SiteIds`, `OrgWideSitesOnly` and `Auth` fields. `GoogleSitesAuth` and `GoogleSitesOAuthRefreshTokenAuth` hold the OAuth refresh token credential.
- Added `AsGoogleSitesSourceConfiguration`, `FromGoogleSitesSourceConfiguration` and `MergeGoogleSitesSourceConfiguration` on `PipelineSource`, and the matching `AsUpdateGoogleSitesSourceConfiguration`, `FromUpdateGoogleSitesSourceConfiguration` and `MergeUpdateGoogleSitesSourceConfiguration` on `UpdatePipelineSource`.
- Added `ListPipelinesParamsSourceTypeGoogleSites` for the `google_sites` source type. `Valid` accepts it.
- Updated the `Presentation` doc comment on the widget connector types to describe the data URI checks on `logo_url` and `launcher.icon_url`. Only `image/png` and `image/webp` base64 images up to 16384 bytes pass, otherwise the write fails with `400`.
- Some generated types and functions moved between generated files. Their definitions are unchanged.

## v0.5.1, 2026-11-27

- The pipeline runs the checks on branch pushes only. A release tag waits for the default-branch run of the same commit, creates the GitHub release, and then publishes the agent skill to ClawHub. Branch pushes still dry-run the skill against ClawHub, so a skill ClawHub would reject fails the push instead of the release. The security scan must now upload its SARIF report for the run to pass, and the workflow grants no permissions beyond those each job declares.
- The agent skill now says that, with OAuth client credentials, your own code sends the client ID and secret to `auth.vectara.io` and the library never calls that host. It also says that deleting has no undo and that create, update, delete and reset calls should only touch resources the task owns, and only when the user asked for that change.

## v0.5.0, 2026-11-27

- **Breaking:** `TrustedTokenIssuer` gained a required `Claims` field of type `[]string`, so the struct is no longer comparable. Code that compares two `TrustedTokenIssuer` values with `==` or uses one as a map key must compare fields instead.
- Added the optional `Claims` field (`*[]string`) on `CreateTrustedTokenIssuerRequest` and `ReplaceTrustedTokenIssuerRequest`. It lists token claims that the platform copies onto each input an end user sends. Standard JWT claims and `email` are rejected with `400`, and a token whose listed claims exceed 8 KB gets `401` on end-user session requests. An omitted `Claims` on a replace request carries none.
- Added the optional `Code` field on `Error`. It names the reason for an error, for example `storage_allowance_used` on a `403` when the account has used its storage allowance.
- Documented the `inputs.user.latest.caller.claims.<name>` reference in the argument override docs of the tool types, such as `ArtifactCreateTool`, `ArtifactGrepTool` and `ArtifactReadTool`.
- The `VertexServiceAccountAuth`, `WatermarkAdvancedEvent` and `WebGet*` auth types moved between generated files. Their definitions are unchanged.

## v0.4.2, 2026-11-25

- Updated the doc comment on the `session.caller` reference in the tool types `ToolBase`, `ArtifactCreateTool`, `ArtifactGrepTool`, `ArtifactReadTool`, `ClientTool`, `CorporaSearchTool`, `DocumentConversionTool`, `DynamicVectaraTool`, `GetDocumentTextTool`, `ImageReadTool`, `LambdaTool`, `McpTool`, `SubAgentTool`, `WebGetTool` and `WebSearchTool`, and in `DynamicVectaraToolConfiguration`, `LambdaToolConfiguration` and `McpToolConfiguration`. It now says a new session opened by a conversation hand-over reports the caller the conversation was opened under, and reports none when a chat connector thread opened it.
- No exported API changes.

## v0.4.1, 2026-11-19

- Added `AsSessionInterruptedEvent`, `FromSessionInterruptedEvent` and `MergeSessionInterruptedEvent` on `EndUserEvent` and `EndUserAgentStreamedResponse`. `ValueByDiscriminator` on both unions now returns a `SessionInterruptedEvent` for the `session_interrupted` type.
- Added the optional `ToolName` field on `LambdaToolConfiguration` and the `LambdaToolName` type. It holds the lambda tool's `name`, unique within the customer account.
- Added `JobProgressPhaseStaging` for the `staging` job phase, which a rebuild reports while it readies and unloads indices that an operator switches onto later. `JobProgressPhase.Valid` accepts it.
- Updated doc comments on `EndUserEvent`, `JobProgress` and `JobProgressPhase` to describe the `session_interrupted` event and the `staging` phase.

## v0.4.0, 2026-11-14

- Added `ListUsages` and `ListUsagesWithResponse` for `GET /v2/usages`, with `NewListUsagesRequest`, `ParseListUsagesResponse2`, `ListUsagesParams`, `ListUsagesResponse` and `ListUsagesResponse2`. The response lists the account's `Usage` entries.
- Added the `Usage` and `UsageAllowance` types, the `UsageUnit` type with `UsageUnitBytes` and `UsageUnitCount`, the `UsageWindow` type with `UsageWindowSecond`, `UsageWindowMinute`, `UsageWindowHour`, `UsageWindowDay` and `UsageWindowMonth`, and the `UsageAllowanceState` type with `UsageAllowanceStateOk`, `UsageAllowanceStateWarning` and `UsageAllowanceStateExceeded`. Each enum has a `Valid` method.
- Added the `MeasuredStorage` type and the optional `Storage` field on `Agent`, `Corpus` and `ReplaceAgentRequest`. It reports `ContentBytes`, `StoredBytes` and `MeasuredAt` from the latest hourly measurement. `ReplaceAgentRequest` ignores `Storage`.
- **Breaking:** `ClientInterface` gained `ListUsages` and `ClientWithResponsesInterface` gained `ListUsagesWithResponse`. Code that implements either interface, such as a mock, must add the new method. Callers of the concrete clients are not affected.
- The `WebGet*` auth and header types moved between generated files. Their definitions are unchanged.

## v0.3.1, 2026-11-12

- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11, which fixes the `net/http` vulnerability GO-2026-6859 found by govulncheck. The development image uses `golang:1.26.11-trixie`.
- Updated the `UploadFileRequest` doc comment example. It now shows valid JSON metadata keys and drops the table extraction and chunking entries.
- Fixed the `Metadata` doc comment on `UploadFileRequest`, whose example had a stray escaped quote in the `doc_type` key.
- Removed a blank comment line before the "Tabular data extraction and summarization" heading in the file upload docs of `UploadFile` and its related client methods.
- No exported API changes.

## v0.3.0, 2026-11-11

- Removed the per-LLM limit fields: `RequestsPerSecond`, `InputTokensPerDay`, `InputTokensPerMinute`, `InputTokensPerMonth` and the matching output token fields from `LLM`, the Create and Update Anthropic, OpenAI, OpenAI Responses and Vertex AI LLM request types, `OpenAILLMRequestBase` and `OpenAILLMUpdateBase`.
- Removed the `LLMQuota` type and the `LlmQuota` field from `Agent`, `CreateAgentRequest`, `UpdateAgentRequest` and `ReplaceAgentRequest`.
- Removed `GetLegacyPublicConnector`, `GetLegacyPublicConnectorWithResponse`, `NewGetLegacyPublicConnectorRequest`, `ParseGetLegacyPublicConnectorResponse`, `GetLegacyPublicConnectorParams` and `GetLegacyPublicConnectorResponse`.
- Changed `Type` on `AgentStep`, `FirstAgentStep`, `UpdateAgentStep` and `UpdateFirstAgentStep` from `*string` to `*AgentStepType`. The new type has the constants `AgentStepTypeConversational` and `AgentStepTypeToolCalls`.
- Added `ToolCalls` on the four agent step types, with the new `AgentStepToolCall` type. A `tool_calls` step runs tools without calling the LLM. `StepToolCallOnFailure` sets what a failed call does, and `ToolInputEvent` has a new `StepToolCall` field.
- Added `GetAgentConnector` and `GetAgentConnectorWithResponse`, with their request, parse, params and response helpers.
- Added `ListEndUserAliasRoutedOutstandingClientToolCalls` and `ListEndUserAliasRoutedOutstandingClientToolCallsWithResponse`, with their helpers.
- Added `SessionDescriptionConfiguration` and the `SessionDescription` field on `Agent` and the create, update and replace agent requests, plus `SessionDescriptionEvent` in the agent stream types.
- Added `ClientToolPendingEvent` accessors on `EndUserEvent` and `EndUserAgentStreamedResponse`, and `CreateEndUserToolOutputRequest` as an option of `CreateEndUserInputRequest`.
- Added `MetadataFilter` to `ListAgentsParams`, `JobProgressPhaseIndexing`, and `JSON409` and `JSON422` on `ReplaceFilterAttributesResponse2`.
- Doc comments now describe `$default` on `$ref` argument overrides.

## v0.2.5, 2026-10-29

- Vectara's spec now marks the per-LLM request and token limits as deprecated. The generated doc comments say the platform still enforces them and that Vectara support sets limits. The fields carry a Go `Deprecated:` marker: `RequestsPerSecond` on `LLM`, `InputTokensPerDay`, `InputTokensPerMinute` and `InputTokensPerMonth` on `LLMQuota` and the Create and Update LLM request types, and the matching output token and request rate fields. Existing code still compiles, but linters such as staticcheck now flag uses of these fields.
- Updated the `LlmQuota` doc comments on `Agent`, `CreateAgentRequest`, `UpdateAgentRequest` and `ReplaceAgentRequest` to say an omitted field sets no limit of its own and that the platform may apply its own limits.
- Moved the `UpdateWidgetConnectorConfiguration` type to another generated file. Its fields are unchanged.

## v0.2.4, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.2.3, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.

## v0.2.2, 2026-10-20

- Added the `GenerateSessionDescriptions` type (a `bool` alias) and the optional `GenerateSessionDescriptions` field on `Agent`, `CreateAgentRequest`, `UpdateAgentRequest` and `ReplaceAgentRequest`. When true, the platform makes one extra model request after each completed turn to write a description for sessions created without one. That request uses tokens and counts against `llm_quota`.
- Added the `JSON507` field and `GetJSON507()` method, returning `*Error`, on `CreateCorpusDocumentResponse`, `UpdateCorpusDocumentResponse`, `ReplaceCorpusDocumentMetadataResponse`, `ReplaceFilterAttributesResponse2` and `UploadFileResponse`, for HTTP 507 `application/json` responses.
- Updated generated doc comments for session `Description` fields to match the spec's new wording about when the platform generates descriptions.

## v0.2.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.2.0, 2026-10-17

- **Breaking:** Vectara's spec renamed the operation for `GET /v2/agent_aliases/{aliasKey}/connectors/{connectorId}` to `GetLegacyPublicConnector`, with `GetLegacyPublicConnectorWithResponse`, `NewGetLegacyPublicConnectorRequest`, `ParseGetLegacyPublicConnectorResponse`, `GetLegacyPublicConnectorParams` and `GetLegacyPublicConnectorResponse`. `GetPublicConnector` and its helpers keep their signatures but now call the new `GET /v2/agent_aliases/{aliasKey}/connectors/{connectorId}/public`. Code that calls `GetPublicConnector` still compiles; switch it to `GetLegacyPublicConnector` to keep calling the old path.
- Generated doc comments keep the API's own description text. The spec patch no longer rewrites dashes, filesystem terms or wording in descriptions.
- `make sec` uses Semgrep 1.181.0. Its pinned requirements now hash every published file, so the development image also builds on arm64.

## v0.1.0, 2026-10-17

- Added `vectara`, a REST client generated with oapi-codegen from Vectara API v2 (spec version 2.0, OpenAPI 3.0.0). It covers all 206 operations across 125 paths, including corpora, documents, search, generation, chats, agents, sessions, tools, pipelines and account administration.
- Number fields without a format are `float64` instead of oapi-codegen's default `float32`.
- `make generate` downloads the current spec from https://docs.vectara.com/vectara-oas-v2.yaml, removes an invalid property-level `required: false` flag from `HallucinationCorrectionRequest.query`, and generates the client in split files. The spec is not committed.
- Added HTTP contract tests, a compiling usage example, vendored dependencies, development tooling and agent integrations.
- Normalized generated documentation punctuation and wording while preserving wire schemas and examples.
- Replaced the spec's dummy Slack bot token example with a placeholder in generated comments.
- Assigned `JsonSchemaObject.additionalProperties` the Go field name `AllowsAdditionalProperties` to avoid a collision with the generated map of unknown JSON properties. The JSON key is unchanged.

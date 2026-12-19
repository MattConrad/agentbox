# Independent harness updates with sandbox-managed OAuth

Status: design proposal. No changes to sandbox creation or tool installation
have been implemented.

## Purpose

Keep long-lived, per-project Docker sandboxes while making agent harnesses and
shared tools easier to install and update. Separate harness versions from kit
versions without losing Docker's credential integration.

The current launcher pins shell and Codex kits and uses a floating Pi kit tag.
It pulls kits only during sandbox creation. Changing those tags does not update
existing sandboxes.

## Agreed requirements

- Create real `agentbox-tools/` and `agentbox-scripts/` directories inside each
  sandbox's project checkout. Do not use symlinks or an external canonical
  installation directory for these directories.
- Exclude both directories through the sandbox clone's Git-local exclusions,
  rather than modifying the project's committed `.gitignore`.
- Support subscription OAuth as a first-class requirement at all times.
  Multiple installed agents may use subscriptions concurrently. API-key-only
  credential integration is insufficient.
- Preserve existing sandbox files, worktrees, and working authentication.
- Keep harness upgrades explicit; entering a sandbox should not silently
  install a new harness version.
- Accept the ordinary deletion risks of checkout-local, ignored directories.

## Directory responsibilities

`agentbox-tools/` contains reusable tools available to agents, including managed
harness installations where practical. Expose commands through a predictable
bin directory or wrappers. Record actual installed versions and installation
methods so kit metadata is not mistaken for current executable state.

`agentbox-scripts/` contains bootstrap, update, status, and diagnostic helpers.
Keep their maintained source in the agentbox repository and populate sandbox
copies deliberately. Host-side management must not automatically execute
agent-modifiable sandbox copies.

These directories belong to the selected project checkout. Provisioning them
in additional linked worktrees, and sharing installations between worktrees,
remain implementation decisions; Git exclusions alone do not populate files.

## Git-local exclusions

Resolve the exclusion file through Git, for example with
`git rev-parse --git-path info/exclude`, rather than assuming `.git` is a
directory. Add the following patterns idempotently inside the sandbox clone:

```gitignore
/agentbox-tools/
/agentbox-scripts/
```

Before provisioning, detect tracked paths and incompatible existing files or
directories. Report collisions instead of overwriting existing content.
Perform this setup inside the sandbox, never against the host source mount.
Ignored files remain subject to commands such as `git clean -fdx`; that risk
is accepted for this design.

## Initial approach: retain integration, own harness updates

Retain the working shell, Codex, and Pi composition initially. Add an explicit,
idempotent bootstrap path for both new and existing sandboxes, plus separate
update and status operations.

For each harness, identify its executable, installation prefix, dependencies,
and configuration before choosing an update mechanism. Install complete
upstream distributions, not an isolated executable when companion resources
are required. Prefer a clearly owned installation prefix with an explicit
activation step and rollback where practical.

Preserve kit-managed native authentication files, proxy configuration, hooks,
and provider selection. Do not copy real host credentials into the checkout,
logs, or helper scripts. A normal upgrade should not require a new in-sandbox
login. Check the executable version and a normal authenticated operation after
upgrading; a version check alone does not establish OAuth compatibility.

Status should report resolved executable paths, installed versions, installation
methods, and the management-script revision. Updates persist across sandbox
restarts, but kit tags continue to describe the creation-time composition.

## OAuth and credential ownership

Manual harness installation does not inherently remove sandbox credential
mediation. However, subscription OAuth requires more than a placeholder API
key: integrations may configure native sentinel credential stores, backend
routing, hooks, and host-managed refresh behavior.

Docker's credentials-only `shell-credentials` mixin is an example of separating
credentials from software, but its documented API-key declarations do not
satisfy this design's OAuth requirement by themselves.

The v3 kit specification allows one owner per credential service and lifecycle
phase. Claude and Pi integrations can conflict when both own Anthropic runtime
credentials. Installing both harnesses is a separate concern from composing
both credential-owning kits.

If an owned integration becomes necessary, give each provider one credential
owner and configure every participating harness's native authentication and
required endpoints from that integration. Validate concurrent subscription use
and host-side token refresh for every supported client. Do not assume that
one client's working OAuth configuration establishes another client's support.

## Later composition changes

Consider a small custom integration mixin once additional harnesses or
credential conflicts justify it. Keep binary installation independent from
credential ownership. Avoid replacing working OAuth integration merely to
obtain a newer executable.

V3 kit composition changes require sandbox recreation. Treat that as a separate
migration with explicit preservation of clone contents and sibling worktrees;
do not automatically recreate an existing sandbox during normal entry.

## Next steps

1. Establish a safe short-term Codex update procedure in the current sandbox.
2. Implement checkout-local directories and Git-local exclusions.
3. Add observable, explicit bootstrap/update/status operations.
4. Validate OAuth after harness updates.
5. Design unified provider integrations only when the current composition
   prevents the desired set of agents from working together.

## References

- [Docker: updating agents](https://docs.docker.com/ai/sandboxes/usage/#updating-agents)
- [Docker: credentials and manual installations](https://docs.docker.com/ai/sandboxes/configuration/credentials/#custom-templates-and-placeholder-values)
- [Docker: changing sandbox mixins](https://docs.docker.com/ai/sandboxes/customize/use-kits/#change-a-sandbox-s-mixins)
- [Credential composition specification](https://github.com/docker/sandbox-kit-spec/blob/main/docs/spec/capabilities/com.docker.sandbox/credential@1.md#composition)
- [Codex kit integration](https://github.com/docker/sandbox-kit-spec/blob/main/examples/codex-mixin/codex-mixin.yaml)
- [Codex kit packaging](https://github.com/docker/sandbox-kit-spec/blob/main/examples/codex-mixin/codex-mixin.dockerfile)
- [Credentials-only mixin](https://github.com/docker/sbx-kits-contrib/tree/v3/shell-credentials)
- [Git ignore documentation](https://git-scm.com/docs/gitignore)

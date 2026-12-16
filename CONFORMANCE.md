# Conformance

This page restates the conformance rule of `draft-krishnamoorthy-killhook-00`. Where
the two differ, the draft governs.

## Hookable (defined in version 00)

An implementation may claim **KillHook Hookable** when it does all of the
following. Section names refer to the draft.

- [ ] **Accepts orders** addressed to a name, and applies an order on a name
      to every name beneath it.
- [ ] **Validates each order** as the section "Validation" requires, including
      its signature, and never accepts an order signed with a key that is
      available to an agent under its authority.
- [ ] **Applies the four levels** (throttle, hold, halt, kill) to grants and
      locations as the section "Levels" defines them. The highest level in
      force applies, and a halt that passes its deadline is escalated to a
      kill without a further order.
- [ ] **Latches name states** as the section "Name States" defines them, so that a
      stopped name stays stopped until a valid reset.
- [ ] **Produces a report** for each order as the section "Outcome Reports"
      defines it: the stage reached for each item, and a residual list for
      anything that could not be confirmed. A result of "killed" is reported
      only when every item is confirmed; otherwise the result is "severed".

The commit check (the section "Commit Check for Released Calls") is **not** required
for Hookable. It is specified in version 00 and its implementation is in progress.

Records must validate against [`schema/killhook.schema.json`](schema/killhook.schema.json).
The files in [`examples/`](examples/) are a starting set of test inputs.

## Granted and Contained (named, not yet defined)

Two further levels are planned and are **not defined in version 00**:

- **Granted**: every capability an agent uses is routed through a grant that
  can be revoked.
- **Contained**: the locations where an agent runs are confined, so that it
  cannot act outside them.

The draft states that these will be defined once the issuance of grants is
specified. Until then, no implementation can claim them, and a product that
confines agents today is doing so beyond what this specification covers.

## Claiming conformance

State the level and the draft version together, for example
"KillHook Hookable, draft-krishnamoorthy-killhook-00". There is no certification body.
A claim is the implementer's own, and the AgentOutlaw benchmark is one way for
others to check it.

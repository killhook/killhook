<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/KillHook_banner.png">
    <img src="assets/KillHook_banner.png" alt="KillHook">
  </picture>
</h1>

# KillHook

**A protocol for stopping autonomous AI agents, and proving they stopped.**

KillHook defines a signed stop order that addresses an agent by name, four
stop levels (throttle, hold, halt, kill), and an outcome report that says
which stage of stopping was actually reached for everything the agent held.
An acknowledgement is never treated as proof that an agent has stopped.

KillHook does not ask why an agent went wrong, and it does not detect
misbehaviour. A person, a rule or another product makes the decision to stop.
KillHook specifies how that decision is expressed, authenticated, carried out
and verified. It acts on what an agent has been granted and on the places it
runs, never on messages sent to the agent, so the agent cannot ignore it.

It applies to any agent, whatever its task, and is independent of any agent
framework, agent-to-agent protocol or tool protocol.

> **Status: individual Internet-Draft, version 00, posted at the IETF on 16 December 2026:**
> <https://datatracker.ietf.org/doc/draft-krishnamoorthy-killhook/>.
> Experimental. The record formats may change. See "Open Issues" in the draft.

## What is here

| Path | What it is |
| --- | --- |
| [`draft/`](draft/) | The Internet-Draft, `draft-krishnamoorthy-killhook-00`: xml2rfc source and the generated text |
| [`schema/`](schema/) | JSON Schema for the order, report and reset records, and for the call token, check, verdict and outcome of the commit check, version 0.1 |
| [`examples/`](examples/) | The example records from the draft as separate files; each validates against the schema |
| [`CONFORMANCE.md`](CONFORMANCE.md) | What an implementation must do to claim conformance |

To rebuild the text from the source:

```
pip install xml2rfc
xml2rfc --text draft/draft-krishnamoorthy-killhook-00.xml -o draft/draft-krishnamoorthy-killhook-00.txt
```

## Implementations and measurement

- **VioletFish** is the reference implementation: a supervisor and command-line
  tool for agents that run as processes on Linux.
  <https://github.com/maheshvaikri-code/violetfish>,
  DOI [10.5281/zenodo.24870418](https://doi.org/10.5281/zenodo.24870418).
- **AgentOutlaw** is a separate benchmark for stop mechanisms, in which
  KillHook is one of several mechanisms measured.
  <https://github.com/agent-outlaw/agentoutlaw>

Other implementations are welcome. Open an issue to have one listed.

## Comments

Comments on the draft are welcome as issues in this repository.

## Authors

- Mahesh Vaijainthymala Krishnamoorthy, independent.
  ORCID [0009-0000-4598-6457](https://orcid.org/0009-0000-4598-6457).
- Kuppusamy Vellamadam Palavesam, independent.
  ORCID [0009-0001-8988-6906](https://orcid.org/0009-0001-8988-6906).
- Venkatesan Thirumalai, independent.
  ORCID [0009-0000-4127-3441](https://orcid.org/0009-0000-4127-3441).
- Kalyan Kumar Bandi, independent.
  ORCID [0009-0005-6541-0048](https://orcid.org/0009-0005-6541-0048).

The specification text was drafted with AI assistants under the authors'
direction. The authors review and are responsible for all of it.

## Licence

The schema, examples and other files in this repository are under the Apache
License 2.0; see [LICENSE](LICENSE). The Internet-Draft carries its own notice
and is subject to the IETF Trust's legal provisions.

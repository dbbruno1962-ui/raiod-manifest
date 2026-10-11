**English** · [Italiano](README.it.md) · [Français](README.fr.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Română](README.ro.md) · [Polski](README.pl.md)

> **Translation status:** complete translation of v0.2; native technical review requested. The [Italian text](README.it.md) is authoritative while review is pending.

# R.AI.O.D.

**Research AI Open Source Developers**  
*Distributed Intelligence · Shared Knowledge · Open Source*

## Preliminary manifesto and roadmap — v0.2

### The vision

R.AI.O.D. proposes an open, nonprofit community initiative studying whether a distributed AI infrastructure can be built with computing resources that already exist. Idle computers, workstations, small servers, and heterogeneous devices could voluntarily contribute while retaining local control of resources and data.

The aim is neither to imitate a commercial data center nor to promise a “global AI.” It is to test through reproducible experiments an alternative based on distributed computing, shared knowledge, and—only where shown sustainable—cooperative learning. Hypotheses, prototypes, and verified results remain distinct. Security, privacy, energy use, governance, and usefulness must be measured, not assumed.

### Strategy C — minimal parallel development

Version 0.2 develops two inseparable components together:

1. A **minimal worker** that runs only bounded, declared, reproducible jobs with revocable consent, local control, and explicit CPU, memory, storage, network, and time limits.
2. A **verifiable job registry** recording job identity, specification, inputs, software version, assignment, status, outputs, verification evidence, and timing without unnecessary personal data.

A worker without a registry produces hard-to-audit results; a registry without a worker remains theoretical. Building both together makes reliability, provenance, and reproducibility testable early. A lightweight coordinator may assign jobs but must not own local data or become an undocumented trust point.

### First verifiable experiment

The first milestone is not running or training large models. It is showing that a few heterogeneous nodes can complete a harmless independent job, stop and resume, produce identifiable outputs, and support independent verification. Job specifications, artifact hashes, versions, and verification outcomes must be recorded. Logs must be minimized and contain no secrets or personal data.

## Roadmap

### Phase 0 — Voluntary interest and resource survey

- Publish the manifesto and collect nonbinding expressions of interest.
- Survey hardware, skills, connectivity, availability, and energy anonymously or pseudonymously.
- Define metrics, a threat model, initial governance rules, and stop criteria.

**Expected result:** a realistic resource picture and a reviewable experimental protocol.

### Phase 1 — Minimal worker and verifiable registry

- Specify protocol, job format, and registry states.
- Build experimental worker and coordinator components with isolation and resource limits.
- Handle interruption, controlled duplication, offline nodes, and invalid results.
- Independently verify outputs and measure performance, network use, and energy.

**Expected result:** reproducible evidence that a small group of computers can collaborate under control.

### Phase 2 — Voluntary distributed network

- Admit remote nodes in a controlled way using authenticated, encrypted communications.
- Schedule jobs according to capacity, availability, and local preferences.
- Apply sandboxing, verifiable updates, revocation, and incident response.
- Study resistance to unreliable nodes, false results, and outages.

**Expected result:** an experimental network working with intermittent participants without sacrificing local control or verifiability.

### Phase 3 — Cooperative memory and knowledge

- Keep memory local and share knowledge only explicitly and voluntarily.
- Record provenance, consent, versions, evidence, and reuse conditions.
- Validate and deduplicate contributions, supporting correction or revocation where applicable.
- Evaluate integration with open AI models and tools.

**Expected result:** a cooperative knowledge base without automatically centralizing private data.

### Phase 4 — Distributed-learning research

- Evaluate federated learning and other techniques compatible with available hardware.
- Study aggregation, synchronization, attacks, privacy, and contribution protection.
- Compare measured benefits with energy, compute, and network costs.

**Expected result:** experimental evidence of useful and sustainable forms of cooperative learning.

Completing one phase does not guarantee the feasibility of the next. Every phase may end with a documented negative result.

## Indicative initial worker requirements

| Resource | Experimental minimum | Recommended |
|---|---|---|
| CPU | x86-64 or ARM64, 2 cores | 4+ cores |
| RAM | 2 GB | 8 GB or more |
| Free storage | 5 GB | 20 GB or more |
| System | 64-bit Linux | Current Linux |
| Network | Outbound connection | Stable connection |
| GPU | Not required | Optional |
| Availability | Occasional | A few hours daily |

These thresholds cover lightweight independent initial jobs, not large language models. Testing may change them; lower-spec hardware may still be reported for future support roles.

## Core principles

1. Free, informed, revocable participation.
2. Openly documented code, protocols, and decisions, with explicit licenses still to be selected.
3. Local ownership and control of resources.
4. Data minimization and no automatic collection of personal data.
5. Security by design, isolation, provenance, and independent verification.
6. Hardware reuse only when technically and energetically sensible.
7. Public documentation, readable metrics, and reproducible procedures.
8. No mandatory dependency on a single commercial AI provider.
9. Transparent, contestable governance resistant to concentration of power.
10. No claimed result or benefit without proportionate evidence.

## Invitation

We welcome people interested in research, development, security, translation, governance, experimentation, and critical evaluation. No investment, hardware donation, or installation is requested at this stage.

The first question remains simple: **how many resources and skills could we voluntarily bring together to test this idea?**

*R.AI.O.D. — From unused computing power to shared intelligence.*

---
title: "I Asked an AI Agent to Argue With My Network Design. It Built a Lab Instead."
date: 2026-10-11T10:40:00+11:00
author: "Gary Wong"
slug: "ai-agent-network-design-containerlab"
tags: ["networking", "AI", "architecture", "Containerlab", "EVPN", "VXLAN", "BGP", "load-balancing"]
categories: ["Tech"]
summary: "I used an AI agent to build and challenge six multi-tenant load-balancer designs, then let automated failure tests—not confidence—decide what survived."
description: "A personal Containerlab experiment in AI-assisted network engineering: six EVPN load-balancer designs, automated failure testing, and the guardrails that kept the evidence honest."
draft: false
---

Some network design questions are easy to settle on a whiteboard. Others survive every meeting because each option sounds plausible until traffic actually moves.

I recently worked through one of the second kind in my personal lab:

> **How should many isolated cloud tenants receive their own L4/L7 load-balancing service on an EVPN fabric, while sharing the surrounding network platform?**

Instead of asking an AI agent for a recommendation, I asked it to build the competing designs, break them, and show me the evidence.

Across roughly three days of conversation, the agent produced a parameterised Containerlab topology, six design variants, automated verification and failure tests, packet captures, five architecture diagrams, and a live demonstration UI. I set the intent, constraints, acceptance criteria, and stopping points. The agent did most of the typing.

The interesting result was not that the agent could generate configuration. It was that the lab could prove the agent wrong.

Everything described here was built independently on a home-lab Ubuntu server using public documentation. It does not describe an employer, customer, or production network. The measurements are functional results from containers on one server—not throughput, hardware, or production benchmarks.

## The design question

The fictional platform gives each tenant a private VRF on an EVPN/VXLAN fabric. The backend hosts use routed point-to-point links to their leaves, with their prefixes advertised as EVPN type-5 routes. There is no stretched tenant VLAN.

Each tenant needs:

- A public virtual IP that load-balances to private backends
- The original client address at the backend, using X-Forwarded-For for HTTP or PROXY protocol v2 for TCP
- Outbound Internet access through NAT, independently sized from inbound load balancing
- Isolation from every other tenant
- A failure model that can be tested rather than assumed

The service edge in the model combines three roles: VXLAN border, NAT, and SR-MPLS PE. The Internet-facing path is carried through an SR-MPLS core to a peering router.

The design questions were less about individual commands than about placement and responsibility:

1. Should a load balancer join every tenant VRF, or should tenants share a service VRF?
2. Should load balancers be VTEPs, peer with service leaves, or run as VMs behind a hypervisor network?
3. Which routes must be conditional on health?
4. What really happens when a load balancer—or an entire service leaf—disappears?

## One generator, six arguments

The agent built the alternatives as flags on one topology generator. That mattered. If every option had been a separate hand-built lab, differences in configuration quality could easily be mistaken for architectural differences.

The generator varied four things:

- Overlapping or unique tenant addressing
- Per-tenant or shared load-balancer routing domains
- A classic multi-node edge or a converged service edge
- Direct, VTEP, leaf-BGP, or VM attachment

The control script could rebuild a variant, run functional checks, freeze a load balancer, remove a service leaf, collect packet captures, and start a read-only UI. Each run wrote structured evidence, including failed and superseded runs.

That last point became important. A failed result was not overwritten when a later test passed. It remained available with an explanation of what changed.

## Separate the front door from the exit

One design principle survived every variant: inbound load balancing and outbound NAT should be separate services.

Inbound traffic follows the virtual IP to a load balancer and then to a backend. Backend-originated Internet traffic goes directly to NAT. It never needs to pass through the load-balancer fleet.

[![Inbound traffic from an Internet client through the service edge and a tenant load-balancer VM to a backend](ingress-flow.svg)](ingress-flow.svg)

This allows the two services to scale independently. It also keeps the load balancer away from a role it does not need: being the default gateway for every backend.

Each load balancer instead source-NATs backend connections to its own **owner /32** and advertises that route. The backend reply follows the longest prefix back to the same load balancer. A less-specific blackhole route makes the path fail closed if the owner route disappears.

Outbound traffic follows a different path and a different sizing model.

[![Outbound backend traffic bypassing the load balancer and using the shared NAT edge](egress-flow.svg)](egress-flow.svg)

This was a useful architectural boundary: one public front door per tenant, one shared exit platform, and no accidental dependency between them.

## The agent's confident answer was wrong

The first major correction concerned ECMP.

The agent initially reasoned that multihop eBGP between a load balancer and the service edge would create one ECMP stage. While preparing the rebuild, it caught a problem in its own model: the service leaf still decapsulates VXLAN and makes another forwarding decision.

That creates two independent hash points:

1. The edge chooses a service leaf.
2. The service leaf chooses a load balancer.

For a true single ECMP stage, the load balancer had to participate as a VTEP so the edge could select it directly.

The lab confirmed the distinction. The two-stage option detected load-balancer loss quickly with BFD, but flows could be re-hashed when a leaf left or rejoined the ECMP set. The one-stage VTEP option survived a leaf failure cleanly, although loss detection was slower because that variant relied on the EVPN hold timer rather than multihop BFD.

This was exactly the behaviour I wanted from the workflow. The agent's explanation was not treated as truth. It became a hypothesis that the lab had to support.

## Fast convergence is not session high availability

The numbers also forced a distinction that design discussions often blur.

| Observation | Functional result in this lab |
|---|---:|
| Fastest recovery for new connections after an LB freeze | about 0.27–0.31 seconds |
| One-stage VTEP recovery after LB loss | about 2.5 seconds |
| In-flight sessions on the failed LB | all lost |
| Surviving sessions when an LB returned | some reset, depending on the variant |

A small gap for new connections did not mean existing sessions survived. There was no load-balancer state synchronisation in this experiment, so every in-flight session owned by the failed node was lost.

Some sessions on the surviving node also reset when the failed load balancer returned and changed the ECMP set. Resilient hashing or state synchronisation may improve that behaviour, but neither was tested here.

[![The lab's story view showing measured load-balancer failure behaviour](failover-story-public.png)](failover-story-public.png)

The result is less exciting than a claim of “sub-second HA,” but much more useful: routing convergence, new-flow recovery, and application-session survival are three different tests.

## The first leaf-failure result was a test artefact

One automated run reported a 21-second blackhole after a service leaf was removed.

That looked serious, but the evidence did not fit the intended failure model. The virtual router and its veth peers had not detected far-end carrier loss. The container was gone, yet the neighbour-facing interfaces still appeared usable.

The test was corrected to model loss of signal on both sides of the failed links. It then produced a different result.

The original run was not deleted. It was labelled as a simulator artefact and kept beside the corrected run.

This is one of the most valuable lessons from the experiment:

> **Automated testing can repeat an invalid test perfectly. The failure model itself needs review.**

An agent can make experiments inexpensive, but inexpensive experiments still need engineering judgement.

## Shared VRF, never shared VMs

The final option used a shared network platform with a dedicated pair of load-balancer VMs for each tenant.

All customer load-balancer VMs used two common routing domains:

- **PUBLIC** for virtual IPs and Internet-facing reachability
- **LBSVC** for backend-side connectivity

The tenant count did not create more hypervisor VLANs or per-tenant subinterfaces. But tenants did not share load-balancer VMs. A VM failure, noisy neighbour, certificate mistake, or L7 configuration problem remained inside one tenant's fleet.

[![VRF and route-policy structure for dedicated tenant load-balancer VMs on a shared network platform](vrf-isolation.svg)](vrf-isolation.svg)

The attractive simplicity of a shared VRF creates a dangerous fact: the service routing domain can see multiple tenants' backend routes. Isolation therefore depended on three controls:

1. A hub filter allowed each tenant's owner addresses to reach only that tenant's backend prefixes.
2. Per-tenant prefix lists on the leaves restricted which VIP and owner routes each VM could announce.
3. A conditional default route was advertised only when the upstream path was genuinely available.

The lab did not merely check that these controls existed. It removed or violated them.

- With the hub filter removed, a load-balancer VM reached another tenant's backend: three test SYNs got through. With the filter restored, none did.
- A VM attempted to announce another tenant's VIP and owner prefix. The per-tenant import policy rejected both.
- With an unconditional default, a restored leaf blackholed new connections for roughly 31 seconds. With the conditional route, the test observed no failures.

That is stronger evidence than reading the intended policy from configuration. Each rule was shown to be necessary by observing the failure without it.

The final VM variant passed 38 of 38 automated functional checks twice. It also exposed a capacity consequence: load-balancer-to-backend traffic hairpins through the service edge in both directions. Any real design would need to size that path accordingly.

## Two audiences, one evidence set

The agent also built a small UI over live lab state.

The **Story** view explained the design as four journeys: a request arrives, servers reach the Internet, customers remain separate, and a load balancer fails. It showed live requests and the measured failover results without requiring the viewer to interpret a routing table.

The **Engineer** view exposed routes, BGP, EVPN, SR-MPLS, NAT sessions, HAProxy state, BFD, raw client probes, and the stored evidence from each run.

[![A comparison of tested architecture variants in the lab's story view](options-compared-public.png)](options-compared-public.png)

Both views came from the same lab. That matters because an architecture explanation for a stakeholder and a technical review for an engineer should not become two unrelated stories.

## How I divided the work with the agent

I did not ask the agent to “design the network” and return later.

My part was to:

- State the intended service and its constraints
- Choose which alternatives were worth comparing
- Define what evidence would be persuasive
- Challenge results that did not make sense
- Approve rebuilds and scope changes
- Decide when a result was sufficient—and when another test was needed

The agent's part was to:

- Turn the intent into a parameterised topology and native configurations
- Rebuild variants consistently
- Run verification and failure injection
- Preserve evidence
- Draw diagrams and build the demonstration UI
- Correct its implementation when evidence contradicted its explanation

Several guardrails kept the workflow controlled:

- Destructive rebuilds required explicit approval.
- Every command was scoped to this lab; other labs on the host remained untouched.
- Locks prevented two rebuilds or tests from running at once.
- Retried remote actions used run-once markers.
- Credentials and licensed software stayed on the lab host.
- Results were labelled as lab-proven, inferred, draft, or still to be confirmed.

The agent made it cheap to investigate. It did not remove the need to decide what counted as proof.

## What this lab proves—and what it does not

The experiment demonstrated functional behaviour in a containerised model:

- Tenant-specific VIP reachability
- Client identity preservation at the backend
- Independent inbound load balancing and outbound NAT
- Route-policy enforcement against cross-tenant reachability and spoofed announcements
- Measured new-connection behaviour during selected node and leaf failures
- The forwarding consequences of one versus two ECMP stages

It does **not** prove:

- Throughput, connection scale, TLS, or WAF performance
- Hardware forwarding, hashing, BFD timers, or NAT behaviour
- A production hypervisor or SR-IOV design
- Integration with a real SDN controller
- Security approval of the isolation model
- Session high availability

The network appliances used in the lab also include licensed software. The image, licence, licence path, and device configuration are not published. Anyone reproducing the topology would need their own licensed simulator or an open alternative, with the understanding that platform behaviour will differ.

## What changed for me

I started with a load-balancer placement question. I ended with a better way to examine network architecture.

The useful shift was not from engineer to spectator. It was from typing every implementation detail to spending more time on intent, failure models, evidence, and decisions.

The AI agent accelerated the work, but its mistakes were part of the result. The ECMP claim needed correction. The first leaf-failure test model was incomplete. UI defects had to be found and fixed. None of that weakens the case for AI-assisted engineering.

It defines the case more honestly:

> **Let the agent make experiments cheap. Let evidence—not fluency—decide which explanation survives.**

That is the workflow I want to keep exploring.

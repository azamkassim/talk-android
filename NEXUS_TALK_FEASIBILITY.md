# NEXUS Talk — Feasibility Boundary

Status: FEASIBILITY / PROOF-OF-CONCEPT ONLY

This repository is the Android client for Nextcloud Talk. It is not the Nextcloud server and it must not be treated as a NEXUS engine, evidence authority, policy authority, or approval authority.

## Intended role

NEXUS Talk may act as an optional private communications adapter under Workflow / Automation / Approvals.

It may support:

- team chat;
- voice/video calls;
- communication with authorised Nextcloud/Talk users;
- working discussion linked to a NEXUS workspace;
- explicit capture/submission of selected communications back into NEXUS governance.

## Governance boundary

Talk messages, calls, reactions, and attachments remain communications/working material unless explicitly submitted into a governed NEXUS process.

A message such as `Approved` must never become an ApprovalDecision merely because it appears in Talk.

A factual statement made in Talk must not automatically become governed evidence.

Suggested flow:

Talk communication -> explicit capture -> source/sender/timestamp -> NEXUS governance review -> possible evidence/workflow update

## Relationship to other mobile adapters

- TeamPad: temporary collaborative drafting.
- NEXUS Files: files/folders/synchronisation.
- NEXUS Talk: chat/voice/video communication.

These remain separate adapters and are not NEXUS engines.

## Shared Nextcloud server dependency

Do not substantially rebrand or modify this Android client until the shared Nextcloud server architecture is proven.

The intended proof sequence is:

1. establish a local/private Nextcloud server POC;
2. prove Android Nextcloud Files connectivity;
3. enable the Nextcloud Talk server app;
4. prove text chat first;
5. only then evaluate multi-device calling, signaling, STUN/TURN, push notifications, and production network architecture.

## Termux boundary

A same-device Nextcloud/Talk server on Android/Termux is development-only until reliability, persistence, networking, notifications, call routing, and security controls are proven.

Do not use sensitive or production information in the POC.

## Current decision

KEEP the fork.

Do not merge it with TeamPad or the Nextcloud Files Android client.

Do not classify it as a NEXUS engine.

Proceed only after the shared Nextcloud server POC passes its dependency and connectivity gates.

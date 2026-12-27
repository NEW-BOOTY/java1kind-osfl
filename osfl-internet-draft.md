# OSFL: Operating System Federation Layer Protocol
**Item 19 — OSFL Open Standard Internet Draft**  
Copyright (c) 2026 Devin B. Royal. All Rights Reserved.  
**Status:** Pre-IETF Draft — Not yet submitted  

---

## Abstract

The Operating System Federation Layer (OSFL) defines a federation protocol
for enrolling heterogeneous compute nodes into a sovereign compute mesh. OSFL
provides challenge-response identity proof for nodes, secure capacity
negotiation (AFNP), provenance ingestion from build systems, and task
dispatch across enrolled nodes.

---

## 1. Introduction

Modern distributed systems span multiple operating systems, container
runtimes, bare-metal hosts, and cloud regions. Existing federation protocols
(Kubernetes federation, multi-cloud brokers) require centralized control
planes and make trust assumptions that are unsuitable for sovereign
deployments.

OSFL provides:
- Decentralized Ed25519-based node identity
- Challenge-response enrollment without shared secrets
- Capability negotiation via AFNP
- Build provenance anchoring via a 7-step verification pipeline
- Durable task scheduling with lease TTLs and heartbeats

---

## 2. SOSG Genome Format Specification

Each OSFL node is described by a SOSG (Sovereign OS Genome) descriptor:

```json
{
  "$schema": "https://osfl.dev/schemas/sosg-v1.json",
  "node_id": "string (unique, stable, chosen by operator)",
  "os_type": "linux | container | darwin | windows | embedded",
  "os_version": "string",
  "kernel_version": "string (optional)",
  "capabilities": ["string"],
  "resource_model": {
    "cpu_cores": "integer",
    "memory_gb": "float",
    "gpu_vram_gb": "float (optional)"
  },
  "trust_level": "integer (0-10)",
  "enrollment_public_key_hex": "string (Ed25519 public key, 64 hex chars)",
  "metadata": {}
}
```

---

## 3. AFNP Protocol Specification

AFNP (Armored Formation Network Protocol) is a four-phase capacity negotiation:

```
Initiator                    Responder
   |                              |
   |--- OFFER {caps, resources} ->|
   |<-- COUNTER_OFFER {adj} ------|
   |--- AGREEMENT {final} ------->|
   |<-- CONSENSUS {ack} ----------|
   |                              |
```

**Message formats:**

### OFFER
```json
{
  "msg_type": "OFFER",
  "session_id": "uuid",
  "initiator_node_id": "string",
  "offered_capabilities": ["string"],
  "offered_resources": {"cpu_cores": 4, "memory_gb": 8},
  "timestamp": "ISO-8601"
}
```

### COUNTER_OFFER
```json
{
  "msg_type": "COUNTER_OFFER",
  "session_id": "uuid",
  "responder_node_id": "string",
  "adjusted_capabilities": ["string"],
  "counter_resources": {"cpu_cores": 2, "memory_gb": 4},
  "timestamp": "ISO-8601"
}
```

### AGREEMENT
```json
{
  "msg_type": "AGREEMENT",
  "session_id": "uuid",
  "agreed_capabilities": ["string"],
  "agreed_resources": {},
  "agreement_signature_hex": "string (Ed25519)"
}
```

### CONSENSUS
```json
{
  "msg_type": "CONSENSUS",
  "session_id": "uuid",
  "consensus_hash": "string (SHA-256 of agreed terms)"
}
```

**Error codes:** `OFFER_REJECTED`, `COUNTER_REJECTED`, `TIMEOUT`, `SIGNATURE_INVALID`

---

## 4. Enrollment Challenge-Response Specification

```
Client                         OSFL Server
  |                                |
  |--- POST /api/v1/nodes/enroll ->|  {node_id, sosg_genome, public_key}
  |<-- {challenge: bytes(32)} -----|
  |--- {response: sign(challenge)} |
  |<-- {enrolled: true, jwt_token} |
```

The server verifies: `Ed25519Verify(public_key, challenge, response) == True`

JWT token is ES256, contains: `{node_id, enrolled_at, capabilities, exp}`

---

## 5. Provenance Ingestion API Specification

7-step verification pipeline:

1. Receive BLAKE3 hash + SBOM from M3hL@N Stage 40
2. Verify SBOM signature (Ed25519 from build system key)
3. Check reproducibility hash against known-good baseline
4. Validate dependency chain (no unapproved deps)
5. Run AEGIS security scan assertions
6. Record provenance in JSONL audit log
7. Return provenance_id to AURICORE for .auri chaining

**POST /api/v1/provenance**
```json
{
  "node_id": "string",
  "artifact_hash": "sha256:hex",
  "sbom_json": {},
  "build_signature_hex": "string",
  "stage": 40
}
```

---

## 6. Security Considerations

- Node IDs must be stable and operator-chosen (not server-assigned)
- Ed25519 private keys never leave the enrolling node
- Challenge nonces are 256-bit random, single-use
- JWT tokens expire in 24 hours; renewal requires re-challenge
- OSFL server must validate challenge freshness (< 30 seconds)
- AFNP agreements must be signed by both parties

---

## 7. IANA Considerations

OSFL requests registration of:
- Media type: `application/osfl-genome+json`
- Media type: `application/afnp-message+json`
- Well-known URI: `/.well-known/osfl-federation`

---

## 8. Conformance Test Suite Outline

| Test | Description |
|---|---|
| ENROLL-001 | Valid Ed25519 enrollment succeeds |
| ENROLL-002 | Invalid signature rejected |
| ENROLL-003 | Replay of old challenge rejected |
| AFNP-001 | Complete OFFER→CONSENSUS cycle |
| AFNP-002 | COUNTER_OFFER adjustment accepted |
| AFNP-003 | Invalid signature in AGREEMENT rejected |
| PROV-001 | Valid SBOM ingested |
| PROV-002 | Tampered SBOM rejected |
| TASK-001 | Task dispatched to enrolled node |
| TASK-002 | Task TTL expiry revokes lease |

---

*Copyright (c) 2026 Devin B. Royal. All Rights Reserved.*  
*This is a pre-submission draft. Not yet an IETF Internet-Draft.*

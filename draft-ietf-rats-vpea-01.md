%%%
title = "Verifiable Proof of Environment Attestation Profile"
abbrev = "V-PEA"
category = "std"
docName = "draft-ietf-rats-vpea-01"
ipr = "trust200902"
consensus = true
area = "Security"
workgroup = "RATS"
keyword = ["environment attestation", "geofencing", "residency", "attestation", "TPM", "GNSS", "RATS", "workload identity"]
date = 2026-12-26

[seriesInfo]
name = "Internet-Draft"
value = "draft-ietf-rats-vpea-01"
stream = "IETF"
status = "standard"

[[author]]
initials = "R."
surname = "Krishnan"
fullname = "Ram Krishnan"
organization = "JPMorgan Chase & Co."
  [author.address]
  email = "ramkri123@gmail.com"
  country = "United States"

[[author]]
initials = "N."
surname = "Smith"
fullname = "Ned Smith"
organization = "Independent"
  [author.address]
  email = "ned.smith.ietf@gmail.com"
  country = "United States"

[[author]]
initials = "D."
surname = "Lopez"
fullname = "Diego R. Lopez"
organization = "Telefonica"
  [author.address]
  email = "diego.r.lopez@telefonica.com"
  country = "Spain"

[[author]]
initials = "A."
surname = "Prasad"
fullname = "A Prasad"
organization = "Oracle"
  [author.address]
  email = "a.prasad@oracle.com"
  country = "United States"

[[author]]
initials = "S."
surname = "Addepalli"
fullname = "Srinivasa Addepalli"
organization = "Aryaka"
  [author.address]
  email = "srinivasa.addepalli@aryaka.com"
  country = "United States"

[[author]]
initials = "H."
surname = "Birkholz"
fullname = "Henk Birkholz"
organization = "Fraunhofer SIT"
  [author.address]
  email = "henk.birkholz@ietf.contact"
  street = "Rheinstrasse 75"
  code = "64295"
  city = "Darmstadt"
  country = "Germany"

%%%

.# Abstract

Operators of regulated, sovereign, and high-assurance deployments require hardware-rooted, machine-verifiable proof that a workload executes in its approved environment. Current remote attestation mechanisms address two relevant properties in isolation: platform integrity — that the hardware and software stack are in an approved, untampered state — and physical residency — that the hardware resides within an approved geographic boundary. Neither property alone is sufficient: integrity without residency permits a valid platform to operate outside approved boundaries; residency without integrity permits a compromised platform to claim valid placement.

This document defines the **Verifiable Proof of Environment Attestation Profile (V-PEA)**, a profile of the RATS Architecture (RFC 9334) in which a platform binds location Claims to its own integrity Evidence in a single Evidence structure (`lah-bundle`) signed by a TPM quote. V-PEA does not generate location Claims: they are produced by location sources, such as GNSS receivers, mobile network operators, or timing-based anchors, and V-PEA binds them to the particular platform that will receive a credential or key. V-PEA defines two Evidence dimensions: **WHAT** — hardware provenance (TPM Attestation Key registered and manufacturer-endorsed), platform integrity (firmware and OS state matching reference values), and workload agent software integrity (binary digest matching an approved value); and **WHERE** — physical residency within an approved geographic boundary, as reported by one or more location sources. A single TPM quote binds WHAT and WHERE into one signed statement: neither dimension can be forged or transplanted without invalidating the other. This document specifies the binding for TPM 2.0; the binding does not depend on a TPM, and other platform roots of trust can provide it.

For the WHERE dimension, V-PEA supports Transparent Zero-Knowledge Proofs (ZKPs), enabling an Attester to prove geographic compliance without disclosing precise coordinates. A positive V-PEA Attestation Result enables a Relying Party to issue hardware-rooted credentials or authorize operations — combining verified execution environment (WHAT) with verified physical placement (WHERE) — before releasing sensitive assets or granting access. Integration with workload identity systems is described in the WIMSE Integration appendix.

V-PEA's platform-integrity and geographic-residency assurance applies
across workload types. An informative AI inference example shows how
application-defined numerical execution conditions and configurations
evaluated against response-time requirements can be associated with the
appraised platform through complementary evidence and controls. Model
measurement definitions, evaluation criteria and application enforcement
remain external to this profile.

{mainmatter}

# Introduction

Operators of sovereign and high-assurance workloads need cryptographic assurance that sensitive computation occurs only on approved, untampered hardware within approved geographic boundaries. Current attestation and location mechanisms address these concerns in isolation and incompletely. The gaps fall into two categories:

- **WHAT — incomplete execution environment verification:** Platform attestation typically confirms hardware presence (e.g., "a valid TPM is present") without verifying the workload agent binary itself or binding platform state (firmware, OS boot chain) explicitly to the issued credential. A compromised or substituted agent binary may still pass basic node attestation.
- **WHERE — unverifiable physical residency:** Geographic placement is recorded as an administrative label or inferred from network signals (IP geolocation) that are trivially spoofed via VPNs or proxies. There is no mechanism to prove "inside the approved zone" with a hardware root of trust, without disclosing precise coordinates, or without trusting an intermediary.

This document defines the Verifiable Proof of Environment Attestation Profile (V-PEA), a profile of the RATS Architecture [@!RFC9334] that provides hardware-rooted Evidence for both dimensions. V-PEA enables a Verifier to appraise Evidence that:

1. **WHAT:** the Workload Identity Agent (Target Environment) is running on an approved, manufacturer-endorsed TPM whose platform state (PCRs) and agent binary digest match Reference Values — establishing hardware provenance, platform integrity, and software integrity; and
2. **WHERE:** that platform is physically resident within an approved geographic boundary, as reported by one or more location sources whose Claims are bound to the platform, optionally without revealing precise coordinates (privacy-preserving residency via ZKP).

WHAT and WHERE together provide the cryptographic basis for a Relying Party to issue credentials or authorize operations. The Workload Identity Agent is the foundation for the identities of the workloads on its platform: every workload identity it vouches for rests on this proof. For integration with specific workload identity systems, see the WIMSE Integration appendix.

V-PEA provides a common platform-integrity and geographic-residency
assurance foundation that can be composed with workload-specific
attestation profiles. A workload credential can carry, or be verifiably
associated with, the resulting Attestation Results. Each consuming
service's policy determines the assurance and authorization required for
the requested resource and operation. Credential and enforcement
mechanisms preserve the necessary subject associations, scope and
freshness. This permits restricted provisioning access while additional
workload assurance remains pending, provided all conditions required for
that access are satisfied. Identity issuance alone does not grant blanket
authorization. (#workload-artifact-provisioning) illustrates this
composition.

The intended use of workload outputs determines which additional
execution-environment conditions need assurance. V-PEA provides a common
basis for appraising platform integrity and geographic residency across
workload types. AI inference is one illustrative workload: an application
may need confidence that a guardrail uses evaluated numerical execution
conditions, returns a complete verdict within an application-defined
deadline, and processes sensitive data within an approved zone. These
requirements motivate composition with other evidence and controls;
they do not require a separate AI attestation architecture.

Application requirements identify the relevant artifacts, numerical and
runtime settings, security capabilities and operating conditions. A bill
of materials (BOM) and linked manifests can describe the concrete
configuration. Several evaluated configurations can qualify; the same
physical device or one hardware version is not generally required.
Numerical precision, kernels, batching and hardware can affect inference
outputs [@Yuan2025] [@TML2025], while response time also depends on
scheduling, load and the hardware/software environment
[@NVIDIATritonBatcher] [@NVIDIATensorRTPerformance]. Configuration
attestation alone establishes neither guardrail detection performance
nor a response-time guarantee.

The host-rooted binding already used for geolocation is the starting
point for this composition. V-PEA binds collected location Claims to
platform integrity Evidence and a fresh challenge; source trust,
observation age and subject-to-platform association remain appraisal
requirements. Complementary mechanisms associate workload, runtime,
accelerator and serving-key evidence with that platform. The example
in (#ai-inference-use-case) and (#ai-inference-applicability) identifies
those relationships without expanding V-PEA's Target Environment or
Evidence format. Model-measurement derivation, evaluation policy and
application enforcement remain external. (#ai-related-work) describes
reuse of existing mechanisms and the scope of related proposals.

## Scope and Layered Attestation {#scope}

V-PEA does not define how location is determined. Location Claims are produced by location sources, for example GNSS receivers, Mobile Network Operators (MNOs), timing-based anchors, or cloud provider region statements. V-PEA profiles how a platform binds those Claims to its own integrity Evidence, and how a Verifier appraises the result. Location sources fall into two groups:

- A location source that is a device attached to the platform and can produce its own Evidence (for example, a GNSS module or cellular modem with its own root of trust) is an Attester in its own right. The platform is then the lead Attester of a composite Attester ([@!RFC9334], Section 3.3), and the device's Evidence is collected in the same way as Evidence from any other attached component, such as a smart NIC. V-PEA defines no location-specific collection mechanism for such devices.
- Any other location source, such as an attached sensor without its own attestation capability or an external input such as an MNO location statement, is a Claim source (see (#key-terms)) whose output the Evidence assembler collects as Claims.

In both cases, the platform's TPM quote binds what is collected to platform integrity Claims and a fresh nonce. This binding is what V-PEA adds: it ties a location Claim to the particular platform, and the measured software on it, that will receive a credential or key, so that the Claim cannot be reused by another platform or replayed later.

This document specifies the binding for a TPM 2.0 root of trust, as used by server attestation systems in production (for example, Keylime). The binding itself does not depend on a TPM. Another platform root of trust can provide it if it offers: an attestation key that cannot leave the root of trust and is endorsed as belonging to genuine hardware; signed Evidence of the platform's measured state; and a caller-chosen field in that signed Evidence that can carry the digest defined in (#tpm-quote-verification). Examples include platform roots of trust on servers, TEEs or secure elements on mobile devices, and DICE-based devices. Profiles for such roots of trust are left for future work.

Within the platform, V-PEA profiles a two-layer Attester, following the layered attestation model defined in [@!RFC9334], Section 3.2. Using the terminology of RFC 9334 Figure 3:

| Layer | RFC 9334 Role | V-PEA Entity | Responsibility |
| :--- | :--- | :--- | :--- |
| **Layer A** (immutable root) | Attesting Environment | TPM | Establishes WHAT (hardware provenance): manufacturer-endorsed TPM identity (EK cert). Signs a quote over platform state (PCRs), the agent binary digest, and the collected location Claims, binding WHAT and WHERE. |
| **Layer B** (measured agent) | Target Environment + Evidence assembler | Workload Identity Agent | Subject of WHAT verification: its binary digest (`target-environment-image-digest`) is measured through a trusted collection mechanism and bound into TPM-attested Evidence. Collects Claims from the TPM and the location sources, constructs the `lah-bundle`, and conveys Evidence to the Verifier. |
| Outside the platform layers | Claim source, or Attester within a composite Attester | Location sources (for example, GNSS receiver, MNO) | Produce location Claims or Evidence; not part of the platform's Attesting Environment. MNO location statements (`mno-location`), when present, are integrated as a signed Claim source for WHERE. |

The binding of individual workloads to the local Workload Identity Agent — and the credential issuance that follows a positive Attestation Result — are out of scope for this profile. Those concerns are addressed by complementary work such as [@I-D.mw-wimse-transitive-attestation] and the WIMSE Architecture [@I-D.ietf-wimse-arch]. See the WIMSE Integration appendix for a mapping.

## Relationship to Related Work

[@I-D.ietf-rats-geographic-results] defines how a Verifier encodes geographic location conclusions — jurisdiction-level results such as country, subdivision, and city — as EAT Attestation Result Claims for consumption by a Relying Party. That draft addresses the **output encoding** side of the attestation pipeline.

V-PEA addresses the complementary **input side**: the Evidence profile the Attester produces, the hardware-binding mechanism (TPM quote) that makes location evidence verifiable, and the verification procedure the Verifier applies to produce an Attestation Result. V-PEA Evidence is what a Verifier appraises to yield the kind of geographic result claims that [@I-D.ietf-rats-geographic-results] encodes.

The two documents are intended to compose: a Verifier that appraises a V-PEA `lah-bundle` could express its conclusion as an Attestation Result using the geographic Claims defined in [@I-D.ietf-rats-geographic-results]. V-PEA is self-contained; use of that encoding is OPTIONAL and is one possible way a Verifier may express its conclusions — consumers MAY enforce geofence policy directly from the Attestation Result, use the V-PEA X.509 extension (OID `1.3.6.1.4.1.65284.1.1`) as the trust signal, or adopt any other result encoding their deployment requires.

One gap in the combined stack is not addressed by either document: the mapping from a raw location fix or geofence proof to a named legal jurisdiction (for example, from "inside polygon P" to "in jurisdiction X"). This mapping raises its own trust questions — who maintains the polygon-to-jurisdiction database, under what authority, and how that mapping is kept current — and is deferred to future work.

### Platform Ownership and Confidential Computing

Intel's Platform Ownership Endorsement (POE) architecture enables remote parties to establish who is in physical possession of the hardware running workloads, using CoRIM-formatted endorsements tied to Platform Instance Identities (PIIDs). POE addresses a complementary concern to V-PEA: POE establishes platform **ownership** (who controls the hardware), while V-PEA establishes platform **residency** (where the hardware is). In deployments using Intel SGX or Intel TDX, a POE could serve as an additional Endorsement consumed by the V-PEA Verifier, strengthening confidence that the Attester is both owned by an approved party and resident within an approved boundary.

### Geolocation Methods as Composable Claim Sources

V-PEA is designed so that different geolocation methods (GNSS, MNO/CAMARA, timing-based, provider region attestation, latency-bounded anchor networks such as SovCert, and emerging quantum-derived location proofs) can independently produce Claims that feed into a common Evidence structure and ultimately into a common Attestation Result format. Each method has distinct security properties and threat models (see Security Considerations). Implementations SHOULD treat geolocation methods as composable and independently appraised Claim sources rather than requiring a single method. This design allows the security considerations for each method to be evaluated independently while the Attestation Result remains uniform.

### Other Potentially Related Work

The "Sovereign Certificates" initiative (sovcert.org) proposes latency-bounded location inference using dedicated network anchors. The initiative appears to be a single-entity effort without broad community review or standardization process participation. Nonetheless, the SovCert proposal is structurally compatible with V-PEA: SovCert "anchors" produce signed location measurements that are functionally equivalent to other geolocation Claim sources (GNSS, MNO/CAMARA, timing-based). A SovCert location statement could be integrated into the V-PEA Evidence structure as an additional signed Claim source, following the same composable model used for MNO location evidence (see (#mno-location)). Future revisions of this document will assess formal integration if the initiative matures or publishes through a recognized standards body.

## Separation of Concerns {#separation-of-concerns}

Location attestation involves three separable concerns:

1. **Expressing and carrying** location Claims and results in standard formats, for example the EAT location Claim ([@RFC9711], Section 4.2.10), geographic Attestation Results [@I-D.ietf-rats-geographic-results], and the RATS Conceptual Message Wrapper (CMW) [@RFC9999].
2. **Collecting** location Claims: from devices attached to a platform, which follows the composite Attester model ([@!RFC9334], Section 3.3) in the same way as any other component (see, for example, [@I-D.sun-rats-composite-eat]); and from external inputs, such as GNSS signals, MNO location statements, or timing to a known point [@I-D.ramki-ptp-hardware-rooted-attestation], or through Endorsements.
3. **Processing** location Claims under privacy and regulatory policy, including mapping a location to a legal jurisdiction.

V-PEA addresses the binding of collected location Claims to platform integrity Evidence, within the second concern, together with appraisal guidance for location sources (see (#location-trust-levels)). It does not define a location-specific collection mechanism for attached devices, and it does not define processing policy. The optional zero-knowledge proof (`privacy-technique = "zkp"`) is a privacy-preserving form in which a location Claim is expressed, not a processing policy.

This revision carries location Claims in the `lah-bundle` (see (#v-pea-evidence-structure)). Expressing the same content as EAT Claims carried in a CMW collection ([@RFC9999], Section 8.2), including Evidence from location sources that are themselves Attesters, is planned for a future revision.

# Conventions and Definitions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [@!RFC2119] [@!RFC8174] when, and only when, they appear in all capitals, as shown here.

## Abbreviations

- **AK**: Attestation Key
- **BMC**: Baseboard Management Controller
- **DAA**: Direct Anonymous Attestation
- **DICE**: Device Identifier Composition Engine
- **EAT**: Entity Attestation Token
- **EK**: Endorsement Key
- **GNSS**: Global Navigation Satellite System
- **IMA**: Integrity Measurement Architecture
- **IMEI**: International Mobile Equipment Identity
- **IMSI**: International Mobile Subscriber Identity
- **LAH**: Location Anchor Host
- **MNO**: Mobile Network Operator
- **OOB**: Out-of-Band
- **PCR**: Platform Configuration Register
- **PoR**: Proof of Residency
- **SPDM**: Security Protocol and Data Model
- **STARK**: Scalable Transparent ARgument of Knowledge
- **SVID**: SPIFFE Verifiable Identity Document
- **TEE**: Trusted Execution Environment
- **TPM**: Trusted Platform Module
- **V-PEA**: Verifiable Proof of Environment Attestation Profile
- **ZKP**: Zero-Knowledge Proof

# Key Terms {#key-terms}

Data Residency:
: Requirement that data processing and storage remain within an approved geographic boundary.

Geofencing:
: Enforcement that agents and services execute only on approved hosts within an approved geographic boundary.

Attesting Environment:
: An environment capable of collecting Claims about a Target Environment and producing Evidence. In V-PEA, the TPM serves as the Attesting Environment.

Target Environment:
: An environment about which Claims are collected by an Attesting Environment. In V-PEA, the Workload Identity Agent is the Target Environment measured by the TPM.

Workload Identity Agent:
: On-host component (Target Environment) whose binary integrity is measured by the TPM. Once verified, it assembles the V-PEA Evidence structure.

Location Anchor Host (LAH):
: Host or device that acts as the Attester ([@!RFC9334]). Contains the TPM (Attesting Environment) and the Workload Identity Agent (Target Environment), and collects location Claims from one or more location sources (for example, a GNSS receiver or an MNO-connected modem).

Location Source:
: A device or service that produces location Claims, for example a GNSS receiver, an MNO, a timing-based anchor, or a cloud provider region statement. V-PEA does not define how a location source determines location. A location source is either a Claim source or, if it is an attached device that can produce its own Evidence, an Attester within a composite Attester (see (#scope)).

Claim Source (Geolocation):
: A location source whose output the Evidence assembler collects as Claims (for example, coordinates or a ZKP proof), such as a sensor without its own attestation capability or an external service. The Claim source is not an Attesting Environment; a hash of its output is covered by the TPM quote, alongside platform integrity Claims.

Corroborated Location:
: A Verifier's conclusion about the location of a platform, reached by appraising location Claims from one or more independent location sources, and accompanied by a quality indicator that maps to a location trust level (see (#location-trust-levels)). Earlier revisions called this "Composite Geolocation".

Proof of Residency (PoR):
: Conclusion that a platform resides within an approved geofence boundary for a specific attestation interval, as determined by a Verifier appraising V-PEA Evidence.

Silicon Root of Trust:
: Hardware trust anchor (for example, TPM) that supports measured boot, protects attestation keys, and acts as the Attesting Environment.

Transparent Zero-Knowledge Proof:
: ZKP that does not require a trusted setup; used to prove "inside an approved zone" without revealing precise coordinates.

V-PEA (Verifiable Proof of Environment Attestation Profile):
: RATS Evidence profile defined in this document. Binds WHAT (hardware provenance, platform integrity, workload agent software integrity) and WHERE (physical residency as reported by location sources, optionally via ZKP) into a single Evidence structure (`lah-bundle`) signed by a TPM quote, providing the cryptographic basis for issuing a verified workload identity credential (WHO).

N_fusion:
: Fresh nonce issued by the Relying Party for each attestation interval. Corresponds to the `nonce` field in the `lah-bundle`. Provides freshness per [@!RFC9334], Section 10.

# Use Cases

This profile supports hardware-rooted attestation of execution environments for platforms running workload agents and (optionally) user devices. Use cases span server-centric enforcement, user-centric enforcement, and compliance and risk reduction.

## Server-centric Enforcement

Enterprises need cryptographic proof that identity agents run only on approved hosts within an approved geographic boundary, and that credentials are issued only from verified platforms.

- **Platform-to-platform (general):** Relying Parties accept credentials only when the issuing Attester's Evidence demonstrates platform integrity and "in-zone" residency, preventing credentials from being used outside the approved boundary.

- **Agentic AI platforms:** An AI agent platform may issue credentials for sensitive operations only when its Attester presents hardware-rooted integrity Evidence and a verifiable "in-zone" proof (optionally privacy-preserving), binding identity to both platform state and residency.

- **Federated / edge AI (key or model release):** High-value artifacts (e.g., decryption keys or model weights in federated learning) are released only when the partner/edge Attester demonstrates integrity and residency within the required boundary. This is useful for intermittently connected sites.

- **Server verification:** Clients validate that a server endpoint is operating within an approved boundary (e.g., by policy tied to the Attestation Result for that server's platform).


## User-centric Enforcement

Enterprises may also need trustworthy location signals for user-facing access decisions.

- **Geofenced access control:** User access is permitted only when the user (or user device) proves it is within an allowed boundary, ideally without requiring precise location disclosure.

- **On-premises boundaries:** Customer-premises equipment can define an enterprise boundary, with a network or enterprise infrastructure providing supporting evidence for policy enforcement.

- **Restricted support geographies:** Administrative or support actions can be allowed only when the operator proves presence within allowed geographies, reducing policy and insider-risk exposure.


## Compliance and Risk Reduction

V-PEA provides audit-ready Evidence to support data residency and sovereignty controls, and it can also reduce non-compliance risk from misconfiguration or spoofable signals. Even when not mandated, "in-zone" proofs help address: configuration drift, edge relocation/proxying, contractual residency requirements, and location-privacy minimization (proving "inside the zone" without storing coordinates).

## AI Inference as an Illustrative Workload {#ai-inference-use-case}

An enterprise may use an inference workload to screen content or proposed
payment-related actions while processing sensitive data within an
approved geographic boundary. Its application requirements identify
relevant numerical execution conditions and, where applicable, a
response deadline and the operating conditions under which candidate
configurations were evaluated. Multiple hardware/runtime configurations
can satisfy those requirements.

V-PEA supplies platform-integrity and residency appraisal as one input
to the deployment decision. Complementary evidence and enforcement
associate the actual workload, loaded artifacts, configuration and
execution components with that appraised platform. Attestation of the
Workload Identity Agent alone does not establish those properties or
that a particular inference request completes on time.

The informative appendix (#ai-inference-applicability) illustrates
numerical configuration changes, latency-sensitive screening and
regional failover. It reuses the common attestation framework without
defining model hashes, a model-admission protocol, an evaluation policy
or an application deadline-enforcement mechanism.

# Verifiable Proof of Environment Attestation Profile (V-PEA)

V-PEA is a profile of the RATS Architecture [@!RFC9334] that binds location Claims (WHERE) to hardware-rooted Evidence of the platform (WHAT) in a single attestation structure signed by a TPM quote. WHAT — the Workload Identity Agent (Target Environment) is the approved, unmodified binary running on an approved, untampered TPM platform. WHERE — the platform physically resides within an approved geographic boundary. The Attester (Location Anchor Host) produces a `lah-bundle` that a Verifier appraises; a positive Attestation Result authorizes the Relying Party to issue credentials or authorize operations — but only when both WHAT and WHERE pass. For integration with specific workload identity systems, see the WIMSE Integration appendix.

## RATS Role Mapping

V-PEA instantiates the RATS Architecture [@!RFC9334] with the following role assignments.

| RATS Role ([@!RFC9334]) | V-PEA Entity | Function |
|:-------------------------|:-------------|:---------|
| Attester | Location Anchor Host (LAH) | Contains the Attesting Environment (TPM) and Target Environment (Workload Identity Agent). Produces V-PEA Evidence (the `lah-bundle`), including TPM quotes and location Claims collected from location sources. |
| Verifier | Verifier (for example, Keylime Verifier or HPE OneView) | Appraises V-PEA Evidence — validates TPM quotes, checks PCRs against Reference Values, verifies geolocation proofs — and produces an Attestation Result. |
| Endorser | TPM Manufacturer | Provides Endorsements (EK certificate chain) vouching for the TPM's identity and signing capability. |
| Reference Value Provider | Platform administrator or supply chain entity | Supplies Reference Values: known-good PCR values, approved agent binary digests (`target-environment-image-digest`), and geofence boundary definitions. |
| Relying Party | Credential issuer or policy decision point | Consumes the Attestation Result and applies its Appraisal Policy for Attestation Results to decide whether to issue credentials, release keys, or authorize operations. |
| Verifier Owner | Security administrator | Configures the Appraisal Policy for Evidence: freshness windows, required trust levels, approved PCR sets, and geofence policy. |
| Relying Party Owner | Policy administrator | Configures the Appraisal Policy for Attestation Results: which Verifiers are trusted, minimum result freshness, and required Claims in the Attestation Result. |

Note: The Mobile Network Operator (MNO), when present, provides a signed location statement (`mno-location`) that the Attester integrates into its Evidence as a signed Claim source. This is attester-collected Evidence — not a RATS Endorsement — because the MNO asserts network-observed location, not the Attester's identity or characteristics. The same model applies to other external signed location sources (such as SovCert anchors or quantum-derived proofs), which MAY similarly be integrated as signed Claim sources within the `lah-bundle`. Location information can also reach a Verifier as an Endorsement, for example a signed installation record or a provider region statement (see [@I-D.ietf-rats-geographic-results], Appendices A and B); a Verifier MAY consider such Endorsements alongside V-PEA Evidence when it appraises location.

## Evidence Flow

The V-PEA Evidence flow follows the RATS background-check model ([@!RFC9334], Section 5.2): the Attester conveys Evidence to the Verifier (possibly via a Relying Party), the Verifier appraises it using Reference Values and Endorsements, and conveys the Attestation Result to the Relying Party.

~~~
                                    Reference Value
Endorser                             Provider
(TPM Mfr)                            (Admin)
   |                                   |
   | EK cert                           | PCRs, agent digest,
   | chain                             | geofence polygons
   v                                   v
Attester (LAH)                      Verifier
  [TPM: Attesting Env]              Appraises Evidence
  [Agent: Target Env]  -- lah-bundle -->  against Reference Values
  [Location sources]                       and Endorsements
  [MNO (opt): signed Claim source]
                                        |
                          Attestation Result
                                        |
                                        v
                                  Relying Party
                            (applies Appraisal Policy
                             for Attestation Results)
~~~

The Attestation Result produced by the Verifier is the output of V-PEA's RATS pipeline. What the Relying Party does with the Attestation Result — issue a credential, release a key, authorize an operation — is a Relying Party policy decision outside the scope of this profile. See the WIMSE Integration appendix for one such consumption pattern.

## V-PEA Evidence Structure {#v-pea-evidence-structure}

The `lah-bundle` is the RATS Evidence structure defined by this profile. It is produced by the Attester (LAH), bound by a TPM quote, and conveyed to the Verifier for appraisal. It encodes both Evidence dimensions: WHAT (hardware provenance via `tpm-ak` and manufacturer endorsement; platform integrity via PCRs in the TPM quote; software integrity via `target-environment-image-digest`) and WHERE (geofence residency via `geolocation-proof-hash` and `geolocation-payload`, optionally as a privacy-preserving ZKP). All fields are bound by the `tpm-quote` into a single TPM-signed statement — neither dimension can be selectively forged or transplanted without invalidating the quote signature.

### Top-Level Structure

```json
{
  "lah-bundle": { },
  "mno-location": { }
}
```

When present, the `lah-bundle` fields are serialized using JSON Canonicalization Scheme (JCS) for hash computation. In the bundle, `tpm-ak` is carried as a PEM-encoded public key string, but hash inputs such as `tpm-ak-bytes` are derived from the raw DER bytes of the same public key.

### lah-bundle Fields

| Field | Type | Required | Description |
|:------|:-----|:--------:|:------------|
| `tpm-ak` | string (PEM) | Yes | TPM Attestation Key public key (PEM-encoded, `-----BEGIN PUBLIC KEY-----` format). Hardware identity anchor. Only the TPM that holds this key can produce `tpm-quote`; this identifies the platform that produced the quote, not the location sensor (see (#sensor-data-provenance)). |
| `geolocation-id-hash` | string (Base64URL) | Yes | SHA-256 over `tpm-ak-bytes` concatenated with any sensor-specific identifiers (see Sensor Type Input Recipes appendix for per-sensor constructions). Binds the sensor identifier reported by the platform to the TPM identity anchor. Sensor integrity is assumed to be established via an out-of-band channel (for example, hardware inventory or supply chain attestation). |
| `geolocation-proof-hash` | string (Base64URL) | Yes | SHA-256 digest of the location evidence. Required in both privacy modes. When `privacy-technique=zkp`: `SHA-256(zkp-proof-bytes)`, the digest of the proof bytes fetched from `zkp-proof-uri`. When `privacy-technique=none`: `SHA-256(JCS({lat, lon, accuracy}))`. |
| `privacy-technique` | string enum | Yes | `"none"` = raw lat/lon/accuracy in payload. `"zkp"` = zero-knowledge proof URI in payload. Controls location privacy only; device identity privacy is always protected via `geolocation-id-hash`. |
| `geolocation-payload` | object | Yes | Inner location data. Structure depends on `privacy-technique` (see Payload Variants below). Included in the `tpm-quote` qualifying data; in the "zkp" mode, the quote therefore covers the proof URI and format as well as the proof bytes. |
| `nonce` | string (Base64URL) | Yes | Freshness nonce (N_fusion) issued by the Relying Party for each attestation interval, per [@!RFC9334], Section 10.2. Implementations may use chained nonce constructions for additional audit guarantees (see Nonce Chain and Merkle Audit Log appendix). |
| `timestamp` | integer (int64) | Yes | Unix epoch seconds. Set by the Attester (LAH) at bundle construction time. It is not the time at which a location source made its observation (see (#freshness)). |
| `tpm-quote` | string (Base64URL) | Yes | `TPM2_Quote` produced by the AK in `tpm-ak`. Qualifying data = `SHA-256(JCS({tpm-ak, geolocation-id-hash, geolocation-proof-hash, geolocation-payload, privacy-technique, nonce, timestamp, target-environment-image-digest, mno-location-hash}))`, where `mno-location-hash` is included only when `mno-location` is present. Binds WHAT (hardware identity: `tpm-ak`; platform state: PCRs; software integrity: `target-environment-image-digest`) and WHERE (`geolocation-id-hash`, `geolocation-proof-hash`, `geolocation-payload` and, when present, `mno-location-hash`) into a single TPM-signed statement. Neither dimension can be forged or transplanted without invalidating the quote signature. |
| `target-environment-image-digest` | string (hex SHA-256) | Yes | SHA-256 digest of the Target Environment (Workload Identity Agent) binary, measured at attestation time. This digest is computed over the measured binary image bytes or artifact bytes that the TPM records. Compared by the Verifier against Reference Values to detect agent binary compromise. |
| `mno-location-hash` | string (Base64URL) | No | `SHA-256(JCS(mno-location))`: the digest of the signed MNO statement that the Verifier appraises, including `mno-key-cert`, `mno-statement` and `mno-sig`. REQUIRED when `mno-location` is present. Binds that statement into the `tpm-quote`. |

### geolocation-payload Variants

**When `privacy-technique = "none"` (raw coordinates):**

| Field | Type | Required | Description |
|:------|:-----|:--------:|:------------|
| `lat` | number (float64) | Yes | Latitude, WGS-84 decimal degrees |
| `lon` | number (float64) | Yes | Longitude, WGS-84 decimal degrees |
| `accuracy` | number (float64) | Yes | Accuracy radius in meters |

`geolocation-proof-hash = Base64URL(SHA-256(JCS({lat, lon, accuracy})))`

**When `privacy-technique = "zkp"` (zero-knowledge proof):**

| Field | Type | Required | Description |
|:------|:-----|:--------:|:------------|
| `zkp-proof-uri` | string (URI) | Yes | URI to fetch full ZKP proof bytes from the proof depository. Verifier fetches bytes, computes `SHA-256(bytes)`, checks against `geolocation-proof-hash`. |
| `zkp-format` | string enum | Yes | ZKP proof system. Currently: `"plonky2"`. The Verifier accepts only proof systems and circuits that its Appraisal Policy for Evidence approves (see (#zkp-security)). |

`geolocation-proof-hash = Base64URL(SHA-256(zkp-proof-bytes))`

### MNO Location Evidence (Signed Claim Source) {#mno-location}

The `mno-location` element carries a signed location statement from a Mobile Network Operator (MNO). In RATS terms, this is attester-collected Evidence — a signed Claim source — rather than a RATS Endorsement: the MNO asserts network-observed device location within carrier visibility but does not vouch for the Attester's identity or platform characteristics. This element is OPTIONAL at the top level; when present, its fields are REQUIRED, and the `lah-bundle` carries `mno-location-hash`, which binds the element into the `tpm-quote`.

| Field | Type | Required | Description |
|:------|:-----|:--------:|:------------|
| `mno-key-cert` | string (Base64URL DER) | Yes | MNO signing certificate. Verifiers MUST validate that this certificate chains to a known MNO root before accepting the location statement. |
| `mno-statement` | object | Yes | The statement that the MNO signs (see the table below). |
| `mno-sig` | string (Base64URL) | Yes | ECDSA/EdDSA signature by the key in `mno-key-cert` over `JCS(mno-statement)`. The MNO does not sign host fields (`tpm-ak`, `tpm-quote`); the `tpm-quote` covers the signed statement through `mno-location-hash`. |

The `mno-statement` object contains:

| Field | Type | Required | Description |
|:------|:-----|:--------:|:------------|
| `profile` | string | Yes | Identifies the encoding of the statement and how a Verifier matches it to the Target Environment. This document defines `"v-pea-mno-1"`: the statement described in this table, appraised as described in (#mno-appraisal). |
| `subject-ref` | string | Yes | Reference to the device that the MNO located, as the MNO identifies it: its subscription and, where the MNO knows it, its equipment (for example, the IMSI and the IMEI). When authenticated operator information covers both, the Verifier can check for a SIM moved to equipment other than that in the trusted association record (see (#mno-appraisal)). A subscription-only reference does not by itself exclude SIM or eSIM displacement. It is scoped to the deployment so that it does not disclose these network identifiers; for example, a keyed digest over them, agreed between the MNO and the Verifier Owner. |
| `observed-at` | integer (int64) | Yes | Unix epoch seconds at which the MNO obtained the location. When the MNO answers from an earlier location, this is the time of that earlier observation, not the time of signing. |
| `challenge` | string (Base64URL) | Yes | The `nonce` of the exchange, which the Attester passes to the MNO when it requests the statement. It shows that the MNO produced the statement for this exchange, not when it made its observation (see `observed-at`). |
| `location` | object | One of | `lat`, `lon` and `accuracy`, as in the "none" payload. |
| `location-commitment` | string (Base64URL) | One of | A binding and hiding commitment to the MNO's observation, for use with `privacy-technique = "zkp"` (see (#zkp-security)). |

A statement carries exactly one of `location` and `location-commitment`. In the "none" mode, when `geolocation-payload` reports the MNO's observation, its `lat`, `lon` and `accuracy` MUST equal those in `mno-statement.location`.

## Attestation Result {#attestation-result}

Upon successful appraisal of the `lah-bundle`, the Verifier produces an Attestation Result ([@!RFC9334], Section 8.4). This profile does not mandate a specific encoding for the Attestation Result. Implementations MAY express results using:

- EAT Attestation Result Claims, including geographic Claims per [@I-D.ietf-rats-geographic-results];
- an X.509 extension (OID `1.3.6.1.4.1.65284.1.1`) embedded in a credential issued by a Relying Party acting as CA; or
- any other result encoding that satisfies the Relying Party's Appraisal Policy for Attestation Results.

The Attestation Result MUST convey at minimum:

| Claim | Description |
|:------|:------------|
| Platform integrity | Whether the TPM quote was valid and PCR values matched Reference Values. |
| Agent integrity | Whether `target-environment-image-digest` matched a known-good Reference Value. |
| Residency | Whether the geolocation proof (raw or ZKP) satisfied the configured geofence policy. |
| Freshness | The attestation interval (nonce and timestamp) for which the result is valid and, when known, the observation times of the location evidence that the result rests on. |
| Trust level | The location trust level achieved (see (#location-trust-levels)). |

When the Attestation Result is embedded in an X.509 extension and marked CRITICAL, any downstream consumer that does not understand the extension MUST reject the credential, enforcing fail-closed behavior.

When the Verifier expresses its conclusion with the Claims of [@I-D.ietf-rats-geographic-results], it sets `observed-from` and `observed-until` to the earliest and latest observation times of the location evidence that its conclusion rests on, taken from authenticated statements, for example the `observed-at` of an MNO statement. For a single observation, both carry its time. The bundle `timestamp`, the time of the Attestation Result, and any maximum age in a policy or in a request to a location source are not observation times. If any observation that the conclusion rests on has no authenticated observation time, the Verifier omits both fields. Omitting these fields does not waive the MNO appraisal requirements in (#mno-appraisal): an MNO statement without the required authenticated `observed-at` cannot support an MNO-backed residency conclusion. A zone membership conclusion carries the `zone-id` and `boundary-digest` of the trusted policy definition used in appraisal. In geometry-input mode, that digest identifies the policy definition from which the Verifier derived the expected geometry; it does not identify which equivalent encoding the prover used (see (#zkp-security)).

## TPM Quote Verification Procedure {#tpm-quote-verification}

The Verifier MUST perform the following steps to validate the `tpm-quote`:

1. Verify that `tpm-ak` is an accepted Attestation Key of a manufacturer-endorsed TPM (see Key Registry and Synchronization appendix)
2. Decode `tpm-quote` (Base64URL → bytes)
3. Parse `TPMS_ATTEST` structure
4. Assert `TPMS_ATTEST.magic == TPM_GENERATED_VALUE`
5. Assert `TPMS_ATTEST.type == TPM_ST_ATTEST_QUOTE`
6. Compute `expected_qd = SHA-256(JCS({tpm-ak, geolocation-id-hash, geolocation-proof-hash, geolocation-payload, privacy-technique, nonce, timestamp, target-environment-image-digest, mno-location-hash}))`, including `mno-location-hash` only when `mno-location` is present
7. Assert `TPMS_ATTEST.extraData == expected_qd` (`extraData` carries the qualifying data supplied to `TPM2_Quote`)
8. Verify signature over `TPMS_ATTEST` bytes using `tpm-ak` public key (RSASSA-PKCS1-v1_5 or ECDSA)
9. Assert that `TPMS_ATTEST.attested.quote.pcrDigest` matches the digest of PCR values that the Appraisal Policy for Evidence accepts (for example, values that match Reference Values, or values obtained by replaying an event log whose entries the Verifier appraises)

If any step fails, the Verifier MUST reject the Evidence and MUST NOT produce a positive Attestation Result.

Step 4 ensures that the structure was generated by the TPM: a restricted Attestation Key can sign other data, but not data that begins with `TPM_GENERATED_VALUE`.

## MNO Location Statement Appraisal {#mno-appraisal}

Before attributing an MNO observation to the Target Environment for a stated time, the Verifier MUST:

1. verify that `mno-statement.profile` identifies a supported profile, validate `mno-key-cert` to a known MNO root, and verify `mno-sig` over `JCS(mno-statement)`;
2. verify that `mno-location-hash` in the `lah-bundle` equals `SHA-256(JCS(mno-location))`, so that the `tpm-quote` covers the statement being appraised;
3. verify that `observed-at` satisfies its Appraisal Policy for Evidence (see (#freshness));
4. establish that, at `observed-at`, the device identified by `subject-ref` was associated with the platform that holds the quoted Attestation Key; and
5. verify that `challenge` equals the `nonce` in the `lah-bundle`.

A signature produced in response to a challenge can cover a cached observation, so a statement that passes step 5 can still fail step 3.

The association in step 4 MUST come from a source that the Verifier trusts other than the Attester, for example an enrollment record, or an Endorsement from an authoritative inventory, that ties the MNO's reference for the device to the Attestation Key for a stated period. `geolocation-id-hash`, a shared nonce, or a hash of the two cannot establish the association by themselves, because the Attester supplies them. A subscription-only reference does not by itself establish which equipment held the SIM or eSIM at `observed-at`. If the reference and trusted association evidence are insufficient to identify the located device and associate it with the quoted platform at that time, the Verifier MUST NOT credit the observation as MNO-backed residency of that platform. Equipment identifiers and an operator signature do not by themselves establish physical attachment to the quoted platform. For step 4, the trusted association MUST provide a basis, at the observation time, for applying the located device's position to the quoted platform at the spatial resolution required by the Appraisal Policy for Evidence. Administrative assignment alone is insufficient. The deployment establishes and maintains the trusted association; this profile specifies its required appraisal outcome without defining an enrollment or attachment protocol. When a Location Anchor Host locates another host (see Location Anchor Hosts appendix), the deployment also needs a basis for the link between the two hosts.

If any of these steps fails, or a field that it needs is missing, the Verifier MUST NOT attribute the MNO observation to the Target Environment or count it toward MNO-backed residency or a location trust level. This includes an unsupported statement profile, a missing authenticated `observed-at`, or an association record that is not valid at the observation time. An authenticated MNO observation can still be useful for its actual subject and time, for example in an audit record.

A Verifier MAY instead query the MNO directly for an online decision, for example through the CAMARA Location Verification API [@CAMARA-LV]. It then establishes the association in step 4 for the device that the MNO resolves, and checks the reported time of the location (`lastLocationTime` in CAMARA) against its policy. A later reader of the Attestation Result relies on the Verifier for what the MNO reported. A reader that needs to verify the MNO's own statement needs a signed statement, delivered directly or through the Attester.

Other signed location sources, such as a GNSS receiver that signs its own fixes, need the same properties before a Verifier can attribute their observations to the Target Environment: an authenticated observation time, a reference to the source device, the challenge, and an association between that device and the platform that does not rest on the Attester. This document defines a statement only for MNOs. A common statement for all signed location sources, expressed as EAT Claims, is planned for a future revision (see (#separation-of-concerns)).

## Freshness and Replay Prevention {#freshness}

To prevent mix-and-match and replay attacks, Verifiers MUST enforce the following:

- Attestation Results MUST be fresh and MUST be bound to the appraisal event (for example, by cryptographically binding freshness values used for platform quotes within the Attestation Result).
- The `nonce` field in the `lah-bundle` MUST be a freshness value issued by the Relying Party for each attestation interval, per the nonce-based freshness model in [@!RFC9334], Section 10.2.
- Verifiers MUST reject Evidence where the `timestamp` falls outside the configured freshness window.

The `nonce` and `timestamp` show that the `lah-bundle` answers the current challenge and when it was built. They do not show when a location source made its observation. The Appraisal Policy for Evidence states which of the following it requires:

- Fresh exchange: the location statement or proof was produced for this exchange. An MNO statement shows this through its `challenge`, and a zero-knowledge proof through the `nonce` in its public inputs (see (#zkp-security)).
- Observation within policy: the observation time (for example, `observed-at` in an MNO statement) is within the maximum age that the policy allows.
- New observation: the observation time is later than the time at which the challenge was issued.

A statement can be fresh for the exchange while it reports an older observation. Comparing an observation time with the Verifier's clock relies on synchronized clocks ([@!RFC9334], Section 10.1), so the maximum age needs to allow for clock skew.

Where policy requires it, the Verifier can additionally require that the Target Environment measurement (`target-environment-image-digest`) matches an approved Reference Value, reducing the risk that a modified or unauthorized agent produces accepted Evidence.

# Security Considerations

V-PEA provides hardware-rooted assurance of both WHAT (approved, untampered execution environment) and WHERE (approved physical residency), enabling a Relying Party to issue credentials or authorize operations only when both dimensions pass appraisal. The security of issued credentials is only as strong as the weakest of these two dimensions. Implementers must address the following threats:

- **Replay and mix-and-match**: Use nonces and evidence stapling so that old location evidence cannot be combined with a fresh platform quote (or vice versa). A nonce shows that the bundle answers the current challenge, not when a location source made its observation or which device it observed; for MNO statements, Verifiers check those as described in (#mno-appraisal).
- **Location spoofing**: GNSS and mobile network signals must be treated as adversarial inputs; per-source threats and mitigations are detailed in the subsections below.
- **Relay and displacement**: When proximity mechanisms are introduced in future profiles, implementers should be aware that they are vulnerable to relay attacks and anchor displacement. Mitigations (such as tight RTT-based acceptance windows and anchor health attestation) are deferred to those future profiles.
- **Management controller compromise**: OOB paths reduce dependence on the host OS but introduce dependence on the management controller and its network. Protect this component with secure boot, authenticated updates, strong access controls, network segmentation, and audit logging.
- **Time and freshness**: Verifiers MUST enforce bounded freshness windows and MUST define recovery behavior (re-attestation, quarantine, or revocation) when clocks drift or evidence becomes stale.
- **Registry and allowlist integrity**: Protect Reference Value stores and Appraisal Policy configurations against tampering; treat them as high-value privileged assets.
- **Privacy**: Avoid unnecessary collection or retention of precise location data. Prefer "in-zone" proofs (ZKP) where policy permits. See the Privacy Applicability note below.

## Privacy Applicability

The relevance of location privacy varies significantly by deployment context:

- **Datacenter and server environments**: When an Attester is a server in a known datacenter, the physical location of the hardware is typically not sensitive — it may be a matter of public record or contractual documentation. In such deployments, `privacy-technique = "none"` (raw coordinates) is appropriate and the ZKP overhead is unnecessary.
- **User-facing and edge environments**: When an Attester is a user device or edge node, precise coordinates may constitute Personally Identifiable Information (PII). In such deployments, `privacy-technique = "zkp"` SHOULD be used to prove geofence compliance without disclosing exact location.
- **Mixed deployments**: Appraisal Policy for Evidence SHOULD allow the Verifier Owner to configure which privacy technique is acceptable per Attester class or per geofence policy.

Implementers SHOULD select the privacy technique appropriate to their deployment context rather than applying ZKP uniformly.

## Location Spoofing

### Fundamental Limitation: Sensor Data Provenance {#sensor-data-provenance}

It is important to acknowledge that binding location Claims to a TPM quote (hardware provenance) does NOT, by itself, guarantee that the underlying sensor data is correct. A TPM quote can faithfully cover whatever data the sensor provides — including spoofed data. The quote proves that the covered data came from the measured platform; it does not prove that the sensor's input signals were authentic.

Similarly, the TPM binding shows which platform reported a location Claim, not that the location sensor is physically attached to that platform. A location sensor that is an attached device with its own attestation capability can be appraised as an Attester within a composite Attester ([@!RFC9334], Section 3.3), which addresses attachment and the integrity of the sensor's firmware; it still does not make the received signals authentic.

Therefore, the security of V-PEA's geolocation Claims depends on BOTH:

1. **Hardware provenance** (addressed by the TPM quote and `target-environment-image-digest`): ensuring the data was processed by an approved, untampered platform.
2. **Sensor input integrity** (addressed by the mitigations below): ensuring the sensor received authentic signals rather than spoofed or replayed inputs.

Implementers MUST NOT rely solely on TPM binding as evidence of correct location. The Appraisal Policy for Evidence SHOULD require corroborating evidence from independent channels and SHOULD specify minimum signal authentication requirements commensurate with the geofence policy's sensitivity.

### GNSS Spoofing

GNSS signals are unauthenticated by default and can be spoofed via synthetic signal generators (e.g., software-defined radio replay of valid signals) or multipath injection. Implementers SHOULD apply mitigations proportional to the required assurance level:

- **Signal authentication**: Galileo OSNMA (Open Service Navigation Message Authentication) provides cryptographic authentication of navigation messages and is the strongest available civilian countermeasure. GPS GAIA offers equivalent protection for GPS III signals. Implementations SHOULD prefer authenticated GNSS signals where available.
- **Multi-constellation cross-validation**: Cross-checking fixes across independent constellations (GPS, Galileo, GLONASS, BeiDou) substantially raises the cost of spoofing; consistent simultaneous spoofing of all constellations requires significantly more attacker capability.
- **Anomaly detection**: Sudden position jumps, implausible velocity changes, and anomalous signal-to-noise ratios are indicators of spoofing or jamming. Evidence that fails these checks SHOULD be rejected.

### Mobile Network Spoofing

Mobile network location evidence is subject to distinct threats:

- **IMSI catchers and rogue base stations**: Attacker-controlled base stations can force a device onto a fake cell, yielding attacker-controlled location if evidence derives from device-reported cell identity.
- **SS7/Diameter abuse**: Attackers with access to legacy carrier signaling can issue location queries that yield false or manipulated carrier-side location data.
- **MNO root key compromise**: The `mno-location` element is only as trustworthy as the MNO signing root. Verifiers MUST validate the `mno-key-cert` certificate chain to a known MNO root and SHOULD treat a root compromise as requiring immediate policy revocation.

The CAMARA API model — where location is derived from carrier network infrastructure rather than device-reported cell identifiers — is more resistant to IMSI catcher attacks and is the RECOMMENDED approach when MNO corroboration is used. CAMARA Location Verification [@CAMARA-LV] reports whether the network locates the device within a requested circle, and the time of that location (`lastLocationTime`); it does not define a signed response. An MNO observation supports a residency conclusion only if it passes the checks in (#mno-appraisal): all five steps for a signed statement, or the association and time checks for a direct query.

Notwithstanding these mitigations, MNO-derived location is ultimately under the control of the carrier infrastructure. A compromised or coerced MNO can produce false location statements. Verifiers SHOULD treat MNO location statements as corroborating evidence rather than sole proof of residency, and Appraisal Policies SHOULD require independent corroboration (for example, GNSS + MNO) for high-assurance geofence policies.

### Location Trust Levels {#location-trust-levels}

The quality indicator defined in Corroborated Location (see (#key-terms)) SHOULD be mapped to a location trust level enforced by the Verifier as a precondition for a positive Attestation Result. The following non-normative tiers illustrate a conformant policy:

| Trust Level | Evidence Basis |
|:------------|:---------------|
| Low | Single unauthenticated GNSS fix, no corroboration |
| Medium | Multi-constellation GNSS with anomaly detection, or network-side MNO corroboration (CAMARA) alone |
| High | Authenticated GNSS (OSNMA or GAIA), or Medium GNSS + MNO corroboration |
| Highest | Authenticated GNSS + independent network-side MNO corroboration (CAMARA) + anomaly detection |

MNO corroboration counts toward a trust level only when the MNO observation passes the checks in (#mno-appraisal): all five steps for a signed statement, or the association and time checks for a direct query.

A location that is only configured or self-declared (for example, read from a configuration file), with no independent location source, is below Low and MUST NOT by itself yield a positive Attestation Result for a geofence policy.

The security value of multi-source corroboration derives from **channel independence**: GNSS and MNO evidence travel over different physical and logical channels. Requiring consistent evidence from both simultaneously raises the bar for spoofing. Verifiers SHOULD require a minimum trust level commensurate with the sensitivity of the enforced geofence policy, and SHOULD apply conservative policy (downgrade or reject the Attestation Result) when evidence quality degrades.

## Zero-Knowledge Proof Security {#zkp-security}

V-PEA's `privacy-technique = "zkp"` mode uses Plonky2 proofs (a STARK-based proof system using FRI commitments). The following properties and threats apply:

- **Circuit correctness is the primary attack surface.** A ZKP proves only what its arithmetic circuit encodes. Errors in the geofence boundary circuit — including precision errors, off-by-one boundary conditions, or incorrect coordinate system handling — yield proofs that are cryptographically valid but semantically incorrect. The geofence circuit MUST be independently audited before deployment.

- **No trusted setup.** Plonky2 is STARK-based and requires no trusted setup phase, eliminating the class of attacks arising from compromised SNARK setup parameters. Implementations substituting a different `zkp-format` MUST ensure it also provides transparent setup, or MUST document the resulting trust assumptions.

- **Computational soundness.** STARK security is computational, not unconditional, and relies on the collision resistance of the underlying hash function. Implementations SHOULD target at least 128-bit security and MUST document the proof system parameters (field size, hash function, FRI parameters) to enable independent security analysis.

- **URI availability.** When `privacy-technique = "zkp"`, the Verifier MUST reject Evidence if the `zkp-proof-uri` cannot be resolved or the fetched proof bytes do not match `geolocation-proof-hash`.

- **Proof freshness.** A valid ZKP shows that a committed observation satisfies the zone predicate. The time at which the proof was generated does not show when the device was at that location: the observation time comes from the authenticated statement of the location source that formed or verified the commitment (see (#mno-appraisal)). The `nonce` in the proof's public inputs shows that the proof was produced for this exchange, and the requirements of (#freshness) apply to the `lah-bundle` that carries it.

- **Prover and input integrity.** A compromised prover can attempt to prove membership for attacker-chosen inputs. Proof-system soundness does not establish that those inputs describe a real observation of the quoted platform. The `tpm-quote` covers `geolocation-proof-hash`, binding the proof bytes to the platform Evidence, but does not authenticate the location inputs. When the location source forms or verifies the commitment, as described below, a valid proof must concern that source-authenticated observation. When the platform forms the commitment itself, the proof shows only that a value committed by the platform is in the zone. Platform integrity, source authentication and device association remain separate appraisal requirements.

### Binding a Proof to the Observation and the Zone

To attribute a zone proof to an MNO observation, the Verifier MUST validate an MNO statement (see (#mno-appraisal)) whose `location-commitment` is a binding and hiding commitment to the MNO's own observation. The MNO MUST form the commitment, or verify its opening against the observation it made, before signing. The statement binds the observation time, the observed device and the challenge, and the Verifier checks them as for any other MNO statement. The `tpm-quote` covers the proof bytes (`geolocation-proof-hash`), the proof URI and format (`geolocation-payload`), and the MNO statement (`mno-location-hash`).

The Verifier MUST verify the proof against a circuit and verification parameters that its Appraisal Policy for Evidence approves, and MUST supply or check the following public inputs:

1. the commitment to the observation, which for an MNO-backed proof is `location-commitment` from the validated MNO statement;
2. the zone definition in its policy: either the SHA-256 digest of its exact octets, or the zone geometry itself, encoded from those octets as the circuit specification defines; and
3. the `nonce` of the exchange, or a value derived from it as the circuit specification defines.

The Verifier MUST reject the proof if any of these differs from the value it expects. The circuit MUST establish membership for the observation that opens the commitment and for the zone specified by the expected public input.

When the zone geometry is supplied as a public input, the Verifier MUST derive the expected geometry and compute or verify the boundary digest from the same exact zone-definition octets in its Appraisal Policy for Evidence. The Verifier MUST verify the proof against that expected geometry. The derivation MUST preserve the zone semantics under the approved circuit specification. Supplying geometry avoids computing the digest inside the circuit, but a geometry-bound proof does not establish which zone-file octets the prover used: different octets can encode the same geometry. Any `boundary-digest` reported in the Attestation Result MUST identify the policy definition used in appraisal.

When the zone-definition digest is supplied as a public input, the proof relation MUST bind that digest to the geometry whose membership predicate the circuit evaluates. Checking the expected digest as a public input without establishing that relation is insufficient. A proof bound to a different digest MUST be rejected, even if the corresponding zone files encode the same geometry.

The circuit specification MUST define the commitment scheme, the form in which the zone definition is supplied, the coordinate encoding, the treatment of points on the boundary, and what membership means for an observation with uncertainty, for example whether the whole uncertainty region or only its center lies within the zone. The MNO forms `location-commitment` with that commitment scheme and coordinate encoding.

A deployment MUST state which party holds the opening of the commitment and generates the proof: for example, the MNO itself, or the Attester after it receives the opening from the MNO over an authenticated and confidential channel. The Verifier does not need the opening.

MNO-backed zone proofs are OPTIONAL. A Verifier that needs only the MNO's online answer for a circle can query the MNO directly (see (#mno-appraisal)). An MNO that signs a membership result for a zone supports later readers that trust the MNO's geometry without a proof; this document does not define such a statement. A proof adds value when the Verifier needs to check the zone predicate itself, over a source-authenticated observation, without receiving coordinates.

# IANA Considerations

This document has no IANA actions.

The X.509 extension OID `1.3.6.1.4.1.65284.1.1` referenced in (#attestation-result) and (#wimse-integration) is allocated under Private Enterprise Number 65284 by its holder and requires no IANA action. As the working group has adopted this document, a later revision is expected to request an OID under an IETF-controlled arc instead.

{backmatter}

<reference anchor="CAMARA-LV" target="https://github.com/camaraproject/DeviceLocation/releases/tag/r4.3">
  <front>
    <title>Device Location Verification API, version 3.1.0</title>
    <author>
      <organization>CAMARA Project</organization>
    </author>
    <date year="2026" month="November"/>
  </front>
</reference>

# Contributors

The following individuals have contributed to this document:

Bala Siva Sai Akhil Malepati  
Independent  
Email: saiakhil2012@yahoo.com

Ghada Arfaoui  
Orange  
Email: ghada.arfaoui@orange.com

Michael Epley  
Red Hat  
Email: mepley@redhat.com

Vijay Masilamani  
Independent  
Email: saanvijay20@gmail.com

<reference anchor="Yuan2025" target="https://arxiv.org/abs/2506.09501v2">
    <front>
      <title>Understanding and Mitigating Numerical Sources of Nondeterminism in LLM Inference</title>
      <author initials="J." surname="Yuan" fullname="Jiayi Yuan" />
      <author initials="H." surname="Li" fullname="Hao Li" />
      <author initials="X." surname="Ding" fullname="Xinheng Ding" />
      <author initials="W." surname="Xie" fullname="Wenya Xie" />
      <author initials="Y.-J." surname="Li" fullname="Yu-Jhe Li" />
      <author initials="W." surname="Zhao" fullname="Wentian Zhao" />
      <author initials="K." surname="Wan" fullname="Kun Wan" />
      <author initials="J." surname="Shi" fullname="Jing Shi" />
      <author initials="X." surname="Hu" fullname="Xia Hu" />
      <author initials="Z." surname="Liu" fullname="Zirui Liu" />
      <date year="2025" month="October" day="24" />
    </front>
    <seriesInfo name="arXiv" value="2506.09501v2" />
  </reference>

<reference anchor="TML2025" target="https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/">
    <front>
      <title>Defeating Nondeterminism in LLM Inference</title>
      <author initials="H." surname="He" fullname="Horace He">
        <organization>Thinking Machines Lab</organization>
      </author>
      <date year="2025" month="September" day="10" />
    </front>
  </reference>

<reference anchor="vLLMBatchInvariance" target="https://docs.vllm.ai/en/latest/features/batch_invariance/">
    <front>
      <title>Batch Invariance</title>
      <author>
        <organization>vLLM Project</organization>
      </author>
    </front>
    <annotation>Documentation retrieved 12 December 2026. Implementation support and limitations are version-dependent.</annotation>
  </reference>

<reference anchor="AttestableAudits2025" target="https://arxiv.org/abs/2506.23706v1">
    <front>
      <title>Attestable Audits: Verifiable AI Safety Benchmarks Using Trusted Execution Environments</title>
      <author initials="C." surname="Schnabl" fullname="Christoph Schnabl" />
      <author initials="D." surname="Hugenroth" fullname="Daniel Hugenroth" />
      <author initials="B." surname="Marino" fullname="Bill Marino" />
      <author initials="A. R." surname="Beresford" fullname="Alastair R. Beresford" />
      <date year="2025" month="June" day="30" />
    </front>
    <seriesInfo name="arXiv" value="2506.23706v1" />
  </reference>

<reference anchor="Modelwrap2026" target="https://tinfoil.sh/blog/2026-02-03-proving-model-identity">
    <front>
      <title>How Tinfoil Proves Exactly What Model Is Running</title>
      <author>
        <organization>Tinfoil</organization>
      </author>
      <date year="2026" month="February" day="3" />
    </front>
  </reference>

<reference anchor="CycloneDX17" target="https://cyclonedx.org/docs/1.7/json/">
    <front>
      <title>CycloneDX v1.7 JSON Reference</title>
      <author>
        <organization>OWASP CycloneDX</organization>
      </author>
      <date year="2025" month="October" />
    </front>
    <seriesInfo name="CycloneDX" value="1.7" />
  </reference>

<reference anchor="SPDXAI301" target="https://spdx.github.io/spdx-spec/v3.0.1/model/AI/AI/">
    <front>
      <title>SPDX Specification 3.0.1: AI Profile</title>
      <author>
        <organization>SPDX</organization>
      </author>
    </front>
    <seriesInfo name="SPDX" value="3.0.1" />
  </reference>

<reference anchor="CycloneDXOBOM" target="https://cyclonedx.org/capabilities/obom/">
    <front>
      <title>Operations Bill of Materials (OBOM)</title>
      <author>
        <organization>OWASP CycloneDX</organization>
      </author>
    </front>
    <annotation>Documentation retrieved 12 December 2026.</annotation>
  </reference>

<reference anchor="RATSCharter" target="https://datatracker.ietf.org/doc/charter-ietf-rats/02/">
    <front>
      <title>Remote ATtestation ProcedureS Working Group Charter</title>
      <author>
        <organization>IETF</organization>
      </author>
    </front>
    <seriesInfo name="RATS Charter" value="02" />
    <annotation>Approved charter version 02, retrieved 12 December 2026.</annotation>
  </reference>

<reference anchor="NVIDIATritonBatcher" target="https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/batcher.html">
    <front>
      <title>Triton Inference Server: Batchers</title>
      <author>
        <organization>NVIDIA</organization>
      </author>
    </front>
    <annotation>Documentation retrieved 12 December 2026. Configuration support and behavior depend on the deployed version.</annotation>
  </reference>

<reference anchor="NVIDIATensorRTPerformance" target="https://docs.nvidia.com/deeplearning/tensorrt/latest/performance/benchmarking.html">
    <front>
      <title>TensorRT: Performance Benchmarking</title>
      <author>
        <organization>NVIDIA</organization>
      </author>
    </front>
    <annotation>Documentation retrieved 12 December 2026; see Hardware/Software Environment for Performance Measurements. The latest-documentation URL can change.</annotation>
  </reference>

<reference anchor="SPIREConcepts" target="https://spiffe.io/docs/latest/spire-about/spire-concepts/">
    <front>
      <title>SPIRE Concepts</title>
      <author><organization>SPIFFE Project</organization></author>
    </front>
    <annotation>Documentation retrieved 14 December 2026. Workload attestation depends on the configured plugins and trusted local information sources.</annotation>
  </reference>

<reference anchor="I-D.novak-rats-tacra" target="https://datatracker.ietf.org/doc/html/draft-novak-rats-tacra-03">
    <front>
      <title>Trustworthy Acquisition of Credentials via Remote Attestation</title>
      <author initials="M." surname="Novak" fullname="Mark Novak" />
      <author initials="M." surname="Richardson" fullname="Michael Richardson" />
      <author initials="H." surname="Birkholz" fullname="Henk Birkholz" />
      <author initials="S." surname="Nikolaichuk" fullname="Serhii Nikolaichuk" />
      <date year="2026" month="November" day="2" />
    </front>
    <seriesInfo name="Internet-Draft" value="draft-novak-rats-tacra-03" />
    <refcontent>Work in Progress</refcontent>
  </reference>

# Operational Guidance

## Gating Decisions on Attestation Results

A Relying Party consumes the Attestation Result produced by the Verifier and applies its Appraisal Policy for Attestation Results to make application-specific decisions. Common decision types include:

- **Credential issuance**: Issue or renew a workload credential only when the Attestation Result satisfies policy.
- **Key release**: Release decryption keys or model weights only to Attesters with a positive, fresh Attestation Result.
- **Access authorization**: Gate access to sensitive APIs or data stores on a valid Attestation Result.

In intermittently connected edge deployments, local operation can continue during outages, while centralized policy can be enforced on renewal and on release of high-value secrets once connectivity is available.

## Distributed Credential Issuance and Scaling

To support edge deployments and intermittent connectivity, credential issuance by a Relying Party may be distributed within a sovereign boundary.

- **Edge issuance**: Credentials may be issued by a Relying Party deployed within the same boundary as the Attesters.
- **Scoping**: Issued credentials should be scoped so they are not accepted outside the intended deployment boundary (for example, via trust bundle partitioning and policy).
- **Renewal gating**: Relying Parties should renew short-lived credentials only when the Attestation Result for integrity and residency is valid for the requested freshness window.

## Mobility and Handover

When an Attester moves between anchors or boundaries, the Target Environment (Workload Identity Agent) should trigger a new V-PEA attestation cycle that reflects the new LAH and current residency.

Verifiers should treat this as a normal re-attestation event:
- platform integrity continuity can remain stable, but
- residency Claims should be re-evaluated against the geofence policy for the new anchor/boundary.

## Location Anchor Hosts

To scale location sensing, a deployment may use dedicated anchors:

- **End-user anchors**: A user device (for example, a phone) can serve as an LAH for a nearby client device. The mechanism by which the anchor establishes its own location (and any proximity evidence it may provide) is out of scope for this document.
- **Data center anchors**: A small set of hosts can act as LAHs for a cluster. Timing-based mechanisms (for example, PTP-derived) may assist in establishing relative location; protocol details are deferred to future profiling work (see [@I-D.ramki-ptp-hardware-rooted-attestation]).

# Scalable Fleet Management

Large deployments need lifecycle management for the attestation keys referenced by V-PEA (for example, `tpm-ak`) and for the policies that authorize them.

## Nonce Chain and Merkle Audit Log

One way to satisfy the freshness requirements in this profile is through a chained nonce and Merkle audit log. Where `bundle[n]` denotes the JCS-canonicalized `lah-bundle` object at attestation interval `n`:

```
chain[n] = SHA-256(chain[n-1] || SHA-256(JCS(bundle[n])))
nonce[n]  = HMAC(secret, n || chain[n-1])
```

| Mechanism | Role |
|:----------|:-----|
| Chained nonce | Input control — Attester cannot submit without responding to the Verifier's current state. |
| Merkle chain | Audit output — proves inclusion of past bundles, detects gaps, and enables regulatory audit. |

## Key Registry and Synchronization

- A central Verifier maintains a registry of accepted AK public keys and associated metadata (for example, EK certificate chain, hardware identity, and status).
- An Edge Verifier may maintain a local registry to support disconnected operation and periodically synchronizes updates to the central registry.

## Key Rotation

To prevent rogue key injection during rotation:

- The central registry should accept a new AK only if the Edge Verifier provides a rotation proof that chains the new AK to previously accepted state.
- A rotation proof should be a JCS-canonicalized object signed by the previously accepted AK (or, if available, validated by a fresh hardware-rooted OOB quote).

### Example Rotation Proof

```json
{
 "new-ak-pub": "Base64URL_Encoded_Public_Key",
 "serial-number": "AK_Serial_XYZ",
 "timestamp": 1708845600,
 "hardware-uuid": "Host_Hardware_UUID",
 "signature": "Base64URL_Signature_from_Previous_AK"
}
```

## Credential Activation and Re-Verification

Credential activation (for example, `TPM2_MakeCredential`) is expensive to run on every request. Verifiers should perform it on events such as:

- Initial onboarding  
- Reboot / reset detection (for example, TPM clock/reset counters)  
- Policy violations or drift signals (for example, firmware or inventory changes)  
- Failure of location evidence checks  
- Explicit elevation to higher assurance policy  

Between full activations, Verifiers may accept fresh quotes from registered AKs as proof of continued compliance, subject to policy.

## Revocation and Health Signals

- The Edge Verifier should maintain a per-node health signal (for example, tamper, firmware policy violations).
- On severe health signals, the Verifier should revoke the relevant AK(s) and reject identities derived from them according to policy.

## Disconnected Operation (Leased Attestation Result)

For intermittent connectivity, the Verifier may produce Attestation Results with extended validity (a lease) under policy. If a lease is used:

- The Verifier should revoke or cease producing positive results locally on tamper/drift signals.
- The Attester should re-attest and satisfy current policy on reconnection before the Relying Party accepts a new Attestation Result or releases high-value secrets.

# Deployment Patterns {#deployment-patterns-informative}

Implementations commonly fall into the following patterns, differing in how platform integrity Evidence and the `tpm-quote` are collected:

- **In-band host attestation**: Evidence collected by host software (for example, Keylime-style deployments). In this pattern, the Relying Party generates `N_fusion` and shares it with the Verifier (for example, the Keylime Verifier) over a server-to-server channel. The Verifier then delivers `N_fusion` to the Attester on the host, which collects TPM and geolocation Claims, assembles the `lah-bundle`, and returns it via the host-side channel. This pattern is well-suited to commodity servers and cloud VMs where a BMC path is not available or not required.

- **Out-of-band management**: Evidence collected via a management controller / BMC path (for example, iLO-class OOB management such as HPE OneView). In this pattern, the Relying Party generates `N_fusion` and shares it with the Verifier (for example, HPE OneView) over a server-to-server channel. The Verifier delivers `N_fusion` to the host via the BMC / OOB path — bypassing the host OS entirely. The host TPM signs a quote over the `lah-bundle` with that nonce, and the bundle is returned via the same OOB path. This pattern is recommended for high-assurance environments where the host OS is part of the threat model.

- **Cloud-hosted attestation environments**: Provider mechanisms exposing measured boot and TPM-backed Claims (for example, Nitro-class enclaves or shielded VM instances). The cloud provider supplies a hardware-rooted quote that can serve as the `tpm-quote`; the geolocation Claim is typically derived from the provider's zone or region attestation. Implementations should verify that the provider's attestation scope satisfies the geofence policy.

# Policy Use

Relying parties and credential issuers can use V-PEA Attestation Results as inputs to authorization.

- **ABAC**: Residency and integrity Claims from the Attestation Result can be mandatory attributes for sensitive operations.
- **KMS gatekeeping**: Release of high-value assets (for example, decryption keys) should depend on a recent, positive Attestation Result.
- **Fail closed**: When the Attestation Result is embedded in an X.509 extension marked CRITICAL, any consumer that does not understand the extension will reject the credential.

# V-PEA Examples and Sensor Recipes

## Example Instance (privacy-technique = "zkp")

```json
{
  "lah-bundle": {
    "tpm-ak": "-----BEGIN PUBLIC KEY-----\nMIIB...\n-----END...",
    "geolocation-id-hash": "7f4a2c1b9e3d8f0a6b5c4d2e1f0a9b8c...",
    "geolocation-proof-hash": "c8bc2ed62a7a650d99e0884197cdf345...",
    "privacy-technique": "zkp",
    "geolocation-payload": {
      "zkp-proof-uri": "https://verifier.example/proof/c8bc2ed6...",
      "zkp-format": "plonky2"
    },
    "mno-location-hash": "4b1d9e07c2a85f3e6d0b7a19c4e2f853...",
    "nonce": "ZmUyZjdmMzlmZGVlZWQxOTM1YjY0Mjk0...",
    "timestamp": 1740693456,
    "tpm-quote": "ARoAAQALAAUACwEA...",
    "target-environment-image-digest": "a1b2c3d4e5f6...(SHA-256 hex)"
  },
  "mno-location": {
    "mno-key-cert": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8A...",
    "mno-statement": {
      "profile": "v-pea-mno-1",
      "subject-ref": "q3V8x0Lr2mFz7Tc1...",
      "observed-at": 1740693420,
      "challenge": "ZmUyZjdmMzlmZGVlZWQxOTM1YjY0Mjk0...",
      "location-commitment": "9d2f61c0ab47e8d3..."
    },
    "mno-sig": "MEYCIQDx9z2k..."
  }
}
```

In this example, the MNO statement carries the `nonce` as its `challenge` and a commitment to an observation made 36 seconds before the bundle was built. The public inputs of the proof are that commitment, the zone definition (or its digest), and the `nonce`.

## End-to-End Example with Geographic Results {#end-to-end-example}

This example follows one attestation from the location source to the Relying Party, using the values of the example instance above. This document defines the Evidence and its appraisal; [@I-D.ietf-rats-geographic-results] defines the Claims that carry the Verifier's conclusion.

Before the exchange, the operator that assigns the zone identifier `fra-dc-1` writes its zone definition, for example as a GeoJSON Polygon [@RFC7946], and gives the same file to the Verifier and to the Attester. `D` denotes the SHA-256 digest of that file. The Relying Party's Appraisal Policy for Attestation Results accepts `fra-dc-1` with digest `D`, and a trusted enrollment record ties the MNO's reference for the located device to the Attestation Key for a period that includes the observation time (see (#mno-appraisal)).

1. The Relying Party issues the `nonce` for the attestation interval. The Verifier passes it to the Attester, which passes it to the MNO when it requests a statement. Defined in this document ((#freshness)).
2. The MNO observes the device at 1740693420, commits to the location, and signs an `mno-statement` carrying that `observed-at`, its `subject-ref`, the `nonce` as `challenge`, and the `location-commitment`. It sends the opening of the commitment to the Attester over a confidential channel. Defined in this document ((#mno-location) and (#zkp-security)).
3. The Attester proves that the committed location lies inside the zone definition, builds the `lah-bundle` at 1740693456, and obtains a `tpm-quote` over it. Defined in this document ((#v-pea-evidence-structure) and (#zkp-security)).
4. The Verifier verifies the quote, the supported MNO statement profile and signature, the trusted association of the device with the Attestation Key at `observed-at`, and the age of the observation. From the same trusted policy file it derives the expected geometry and computes or verifies `D`. It verifies the proof with the authenticated commitment, the exchange nonce, and either that expected geometry or `D` as public inputs. In digest-input mode, the proof relation also binds `D` to the geometry being evaluated. Defined in this document ((#tpm-quote-verification), (#mno-appraisal) and (#zkp-security)).
5. The Verifier issues an Attestation Result at 1740693460 that carries `zone-membership` with `fra-dc-1` and `D`, `observed-from` and `observed-until` both set to 1740693420, and `basis` set to evidence. These Claims are defined in [@I-D.ietf-rats-geographic-results], Section 4; (#attestation-result) describes how this document's Evidence populates them.
6. The Relying Party matches the zone identifier and digest against its policy ([@I-D.ietf-rats-geographic-results], Section 4.1), checks that the observation is recent enough, and makes its decision, for example issuing a credential. The decision is outside the scope of both documents.

Only `observed-at` is an observation time: 1740693456 is when the bundle was built, and 1740693460 is when the result was issued. Had the MNO statement lacked the required authenticated observation time, it could not support this MNO-backed residency or zone-membership conclusion. Other sufficient evidence may support a separate conclusion; if any observation that conclusion rests on has no authenticated observation time, the Verifier omits both `observed-from` and `observed-until`. Omitting the bounds does not make the deficient MNO statement acceptable.

In geometry-input mode, `D` identifies the Verifier's policy file. A proof for the same expected geometry can verify even if the prover obtained it from a differently serialized file; it does not establish identity of the prover's zone-file octets. In digest-input mode, a proof bound to a different digest fails the expected-input check.

## Sensor Type Input Recipes

The following recipes define how `geolocation-id-hash` is constructed from different sensor types. The Verifier sees only the opaque hash — never the raw identifiers.

- Mobile (CAMARA): `SHA-256(tpm-ak-bytes || IMEI-bytes || IMSI-bytes)`
- GNSS receiver: `SHA-256(tpm-ak-bytes || sensor-serial-bytes || sensor-class-id-bytes)`

`geolocation-id-hash` binds a sensor identifier reported by the platform to the TPM Attestation Key. It is not attestation of the sensor itself: it does not show that the sensor is genuine or physically attached to the platform. Where a location sensor can produce its own Evidence, Verifiers SHOULD prefer that Evidence (see (#scope)). For an MNO statement, the Verifier establishes the association between the device that the MNO located and the platform from a source other than the Attester, not from `geolocation-id-hash` (see (#mno-appraisal)).

## Appraisal Cases {#appraisal-cases}

The following negative cases exercise the checks in (#mno-appraisal) and (#zkp-security). In each case, the `tpm-quote` and every signature verify, and the expected outcome is no MNO-backed residency or zone membership for the Target Environment from the affected observation or proof. Other independently sufficient evidence is appraised separately.

1. Observation age: the `tpm-quote` and the MNO statement are produced for the current exchange, and only `observed-at` changes, to just outside the maximum age that the policy allows. As a control, the same exchange with `observed-at` just within that age is accepted.
2. Other device: the challenge, time and location are unchanged, but the MNO statement is a valid statement for a different enrolled device.
3. Mixed commitments: the MNO made two observations of the same enrolled device, in the same zone and exchange, and committed to each. The bundle carries the statement for one and an otherwise valid proof for the other.
4. Other geometry: in geometry-input mode, the policy and `zone-id` are unchanged, but the proof has a geometry public input different from the expected geometry derived from the trusted policy definition. The expected-input check fails.
5. Other digest: in digest-input mode, the policy and `zone-id` are unchanged, but the proof is bound to a digest different from that of the exact policy definition. The expected-input check fails even if the two files encode the same geometry. The approved proof relation also binds the accepted digest to the evaluated geometry.
6. Unsupported profile: a correctly signed MNO statement identifies a profile the Verifier does not support. Its observation is not credited to the Target Environment.
7. Missing observation time: the signed MNO statement lacks the required authenticated `observed-at`. Omitting observation bounds in the result does not permit the Verifier to credit this statement as MNO-backed residency.
8. Insufficient device association: a signed statement identifies a subscription, but trusted evidence does not establish which equipment held it and its association with the quoted platform at the observation time. A current challenge and an Attester-supplied identifier do not repair this gap. The same outcome applies when the trusted association record covers a different period. As a control, a sufficient trusted association valid at `observed-at` passes this check.

A positive geometry-mode control uses two zone files with different octets but the same geometry under the approved circuit specification. A proof with the expected geometry may verify regardless of which representation the prover used, provided the other checks pass. The `boundary-digest` in the Attestation Result still identifies the trusted policy file used by the Verifier, not the prover's representation. This control does not establish that any arbitrary numeric encoding preserves the zone semantics.

Cases 4 and 5 complement the check in [@I-D.ietf-rats-geographic-results], Section 4.1, under which a Relying Party matches both the `zone-id` and the `boundary-digest`: here the Verifier rejects an unexpected proof input before it issues an Attestation Result. These cases describe expected appraisal outcomes; they are not a claim of executed proof-system or implementation tests.

# Implementation Status {#implementation-status}

[Note to RFC Editor: This section may be removed before publication as per [@RFC7942].]

An open-source proof of concept of the environment-attestation and
workload-identity integration is publicly available:

- **Repository**: <https://github.com/lfedgeai/AegisSovereignAI>
- **Path**: `hybrid-cloud-poc/`
- **License**: Apache 2.0
- **Reviewed revision**: [091712727f026c1d571c9b98f4adc7cbb9829613](https://github.com/lfedgeai/AegisSovereignAI/tree/091712727f026c1d571c9b98f4adc7cbb9829613) (source inspection, 14 December 2026)

The implementation demonstrates the **in-band host attestation** deployment pattern ((#deployment-patterns-informative)) using:

- **TPM 2.0** hardware root of trust (AK-based quotes and PCR 15 binding of collected Claims)
- **SPIRE** (Relying Party) with a custom `unifiedidentity` plugin that consumes V-PEA Attestation Results and embeds them as an X.509 extension (OID `1.3.6.1.4.1.65284.1.1`)
- **Keylime** integration for TPM quote verification and collection of a Target Environment binary digest; trustworthy measurement collection and Reference Value appraisal remain deployment requirements
- **Plonky2** STARK prover for `privacy-technique = "zkp"` geofence proofs
- **Geolocation sensor cascade**: Mobile/CAMARA, GNSS/GPS, and config-file fallback with IMEI/IMSI binding for `geolocation-id-hash`. The config-file fallback supplies a self-declared location for testing; under (#location-trust-levels) it does not by itself support a positive Attestation Result.

The repository provides `./run-demo.sh` for its attestation and
credential flow. This implementation description reports source
inspection, not a new execution or a conformance result for this revision.
The reviewed [CredentialComposer](https://github.com/lfedgeai/AegisSovereignAI/blob/091712727f026c1d571c9b98f4adc7cbb9829613/spire-fork/pkg/server/plugin/credentialcomposer/unifiedidentity/plugin.go#L213-L238)
contains a fallback to the latest verified bundle for a single-node
proof of concept. General composition requires associating the bundle
with the authenticated originating node, applying appropriate freshness
and rejecting a decision that lacks required assurance. The artifact
provisioning example below is a deployment pattern; this description
does not report implemented model, skills or configuration loaders.

The implementation uses the field name `tpm-quote-seal` from revisions before -01, which renamed it to `tpm-quote`. It also predates the MNO statement (`mno-statement`, `mno-location-hash`) and the qualifying data defined in this revision.

# WIMSE Integration {#wimse-integration}

This appendix describes how a WIMSE deployment consumes V-PEA Attestation Results. The mapping is informative and does not constrain V-PEA's RATS profile.

## Relationship to WIMSE Architecture

The WIMSE Architecture [@I-D.ietf-wimse-arch] defines a credential issuance and workload identity framework. V-PEA produces Attestation Results that WIMSE credential issuers consume as trust inputs. The following mapping shows how V-PEA RATS roles correspond to WIMSE entities:

| V-PEA RATS Role | WIMSE Entity | Function |
|:----------------|:-------------|:---------|
| Attester (LAH) | Platform hosting the SPIRE Agent | Produces V-PEA Evidence about the agent and platform. |
| Verifier | Platform integrity service (for example, Keylime) | Appraises Evidence and produces Attestation Results. |
| Relying Party | SPIRE Server (Credential Issuer / CA) | Consumes the Attestation Result; issues or renews X.509-SVIDs only when the result satisfies its Appraisal Policy for Attestation Results. |
| (out of V-PEA scope) | Workload | Receives its credential (for example, SVID) from the SPIRE Agent via transitive attestation [@I-D.mw-wimse-transitive-attestation]. |
| (out of V-PEA scope) | Downstream service consumer (mTLS peer) | Consumes the issued credential; trusts the CA signature as proxy for verified integrity and residency. |

## Illustrative Artifact Provisioning {#workload-artifact-provisioning}

This example composes existing mechanisms without changing V-PEA's
Evidence format or Target Environment. The credential issuer trusts a
configured Verifier and its appraisal policy. The artifact service
trusts the credential issuer and the assurance associations it consumes.

Extensibility is provided through complementary profiles and mechanisms
that identify the asserted properties and subjects, authenticate their
measurement and appraisal sources, and specify instance/credential
associations, scope and freshness handling. The consuming service's
policy selects the required assurance; the requesting workload cannot
reduce those requirements. This example defines no new extension
registry, authorization protocol or policy language.

1. The Verifier appraises platform integrity, Workload Identity Agent
   integrity and residency. The SPIRE Server conditions Agent credential
   issuance or renewal on an acceptable, associated Attestation Result.
2. The SPIRE Agent identifies the local application through configured
   workload attestors and Server-managed registration policy
   [@SPIREConcepts]. Where supported, a digest selector identifies an
   approved application image. Its assurance depends on the attestor and
   underlying operating-system or container-runtime information source.
3. The application obtains a workload SVID and authenticates to an
   artifact service. That service authorizes release using application
   policy and associated environment assurance, through trusted issuance
   policy or explicitly associated Attestation Results.
4. An inference server retrieves model artifacts, an AI agent retrieves
   a skills bundle, or a conventional service retrieves configuration.
   The approved loading mechanism validates the artifacts against
   accepted digests or signed manifests before use.

The release decision associates the workload credential, approved
executable identity and appraised platform with the same instance,
with freshness appropriate to the decision. A SPIFFE ID or a common
nonce alone does not establish these associations. Refusing renewal
does not invalidate an already issued credential or existing session;
the deployment defines expiry, current-state checks and termination
where required.

Authorized release establishes provisioning. Evidence about actual
loading or a particular operation requires the corresponding loading,
enforcement and operation-association mechanisms. Those mechanisms can
include complementary workload-specific RATS profiles; they remain
external to this V-PEA profile. (#ai-host-rooted-binding) describes the
association requirements, including accelerator coverage.

### Per-Operation Assurance and Restricted Access {#workload-operation-policy}

Assume that identity, approved application-image and required V-PEA
integrity/residency checks have passed, while complementary model/runtime
assurance remains pending. The following policies are illustrative;
they are selected by each consuming service, not imposed on all
production services by this profile.

| Requested operation | Service policy requires | Decision in this example |
|:--------------------|:------------------------|:-------------------------|
| Retrieve an approved model, skills bundle or configuration | Acceptable identity and environment assurance; approved application image; permission for the specified artifact | Allow only the authorized provisioning operation |
| Read production customer data | Acceptable identity and environment assurance; applicable model/runtime assurance; data-access permission | Deny while required model/runtime assurance is pending |
| Invoke a production peer service | Required identity, environment and workload assurance; permission for this caller, target and operation | Deny while required workload assurance is pending |

Only complementary workload assurance is pending here. Both WHAT and
WHERE still satisfy the V-PEA appraisal policy. An absent, unsupported,
stale or pending input does not satisfy a required assurance condition.
The service or its gateway enforces its authorization decision; a
credential's validity is not blanket permission to use other resources.

## Workload Binding Fields

In a WIMSE deployment the Relying Party (SPIRE Server) may require additional context to associate the Attestation Result with a specific credential issuance event. The following fields are carried outside the V-PEA Evidence structure, typically in the credential issuance request or as Relying Party policy inputs:

| Field | Type | Description |
|:------|:-----|:------------|
| `workload-id` | string (SPIFFE ID) | The workload's SPIFFE identity URI (for example, `spiffe://example.org/python-app`). |
| `key-source` | string | Identifier for the origin of the workload's key material (for example, `"tpm-app-key"`). Deployment-specific. |

These fields are not part of V-PEA Evidence. They are consumed by the Relying Party when applying its Appraisal Policy for Attestation Results.

## X.509 Extension for Downstream Consumers

When the WIMSE Relying Party acts as a CA (for example, SPIRE Server issuing X.509-SVIDs), it MAY embed V-PEA Attestation Result information as an X.509 extension (OID `1.3.6.1.4.1.65284.1.1`). Implementations SHOULD mark this extension as CRITICAL so that any downstream consumer that does not understand it will reject the credential, enforcing fail-closed behavior for residency-constrained workloads.

# Data Residency References

India -- Reserve Bank of India (RBI): Payment System Data Localization (2018): From RBI Circular RBI/2017-18/153 (April 6, 2018): "All system providers shall ensure that the entire data relating to payment systems operated by them are stored in a system only in India. This data should include the full end-to-end transaction details / information collected / carried / processed as part of the message / payment instruction."

South Korea's Data Localization Regulations -- Geospatial Information Management Act (Spatial Data Act): Article 16, Paragraph 1: Prohibits the export of state-led survey data.

# Workload Environment Requirements: AI Inference Example (Informative) {#ai-inference-applicability}

V-PEA's platform-integrity and residency appraisal is independent of
workload type. This appendix develops (#ai-inference-use-case) as an
example of composing it with externally defined measurements,
application requirements and enforcement. It adds no Evidence fields,
AI attestation profile, model-admission protocol or evaluation method.
A deployment without a residency requirement may use other RATS
profiles; this example does not make WHERE optional in V-PEA.

## Common Assurance and Workload-Specific Requirements {#ai-workload-comparison}

V-PEA's platform-integrity and residency appraisal is common across
the following workload examples. Applicable Reference Values, permitted
zones and freshness policies depend on application requirements. The
table illustrates complementary assurance inputs and application
controls, not separate V-PEA protocols or mandatory workload profiles.
Only conditions required by the application need to be constrained.

| Workload example | Examples of complementary assurance inputs | Application responsibilities outside V-PEA |
|:----------------|:------------------------------------------|:-----------------------------------|
| Conventional application/service | Approved application image, dependencies and configuration; verified association with the appraised platform and serving endpoint | Application authorization, business rules and functional correctness |
| AI agent/orchestration workload | Approved orchestration code, configuration and skills bundles with their referenced resources; relevant model, tool and connector endpoints; assurance covering remote execution dependencies where required | Delegated authority, task scope, tool permissions, action approval and data-flow controls |
| Model-serving inference workload | Actual loaded model representation and adapters; runtime, numerical settings, accelerators and protected execution paths | Model evaluation, detection performance, output handling, operational performance and deadline enforcement |

These illustrative labels overlap. An AI agent can perform inference
locally or invoke a separate model-serving workload. A model artifact
is data; the model-serving workload is the runtime executing it.
Numerical and response-time conditions can also matter to non-AI
workloads.

The Workload Identity Agent in (#scope) is infrastructure distinct from
the AI agent in this comparison. Its attestation does not automatically
establish the integrity or configuration of these application workloads,
their loaded models or their tools. The association requirements in
(#ai-host-rooted-binding) still apply. An agent's appraised platform does
not confer residency assurance on remote model or tool services; each
component within the application's residency scope needs appropriate
coverage and verified association.

## Application-Defined Environment Requirements {#ai-deployment-profile}

The application determines which conditions require assurance and which
configuration variations are acceptable. The following mapping is
illustrative, not a new profile format or risk taxonomy.

| Application requirement | Relevant execution conditions | Complementary control or evidence |
|:------------------------|:------------------------------|:----------------------------------|
| Evaluated numerical execution | Model representation, numerical formats, accumulation, kernels and batching | Trustworthy measurements and enforcement of evaluated settings |
| Timely screening verdict | Hardware/runtime configuration, input limits, scheduling and resource allocation under specified load | Performance evaluation, operational monitoring and deadline handling |
| Confidential processing | Isolation, security modes, protected transfers, logging and egress | Appropriate platform/workload evidence and data-path controls |
| Residency-restricted processing | Permitted zones, observation age and relevant execution components | V-PEA appraisal and verified association with the workload |

Requirements can constrain hardware capabilities, classes or revisions
when justified by security, compatibility or performance evaluation.
They need not require the same physical device, or one product version,
when several evaluated configurations qualify. A GPU's support for a
numerical format does not establish which format its runtime uses.

### External Configuration and Measurement Definitions {#ai-bom-configuration}

A BOM, including an AI BOM where appropriate, and linked configuration
manifests can describe the concrete candidate deployment. Depending on
the application, relevant information includes model artifacts and
adapters, preprocessing and thresholds, runtime and kernel versions,
quantization and accumulation formats, batching and parallelism,
accelerators, firmware, isolation, and scheduling/resource settings.
CycloneDX 1.7 [@CycloneDX17] and the SPDX 3.0.1 AI profile [@SPDXAI301]
provide artifact and related metadata; CycloneDX Operations BOM
[@CycloneDXOBOM] describes runtime environments and configurations.
Additional settings can be supplied by linked, versioned manifests.
This example defines no new BOM format or field-level mapping.

An existing application approval process can reference the exact BOM,
manifest and artifact digests accepted for the intended use. A missing
required setting does not establish compliance. A signature authenticates
an inventory or approval; covering its digest in a quote does not prove
that its described configuration is loaded or enforced. Complementary
measurements and a protected loading/enforcement path establish actual
use by the serving instance. Approval authority and evaluation criteria
are supplied by application policy, independently of platform endorsements.

Model-measurement definitions are external to V-PEA. The applicable
method identifies the bytes or components measured, their representation,
and any transformations, for example source weights versus a compiled
or quantized representation, shards and adapters. A digest without
those semantics can be ambiguous. V-PEA does not define tensor
canonicalization, checkpoint aggregation or a model-integrity algorithm.
This boundary does not exclude generic measurement representation or
binding from RATS: [@RFC10013] already represents measured components
with identity, measured value and digest-algorithm information.

## Illustrative Deployment Scenarios {#ai-deployment-scenarios}

These scenarios motivate requirements, not reported experiments on a
particular guardrail or payment system. They distinguish numerical
repeatability, application detection performance and response time.

### Numerical Execution Conditions {#ai-guardrail-migration}

Numerical execution conditions are the arithmetic formats and runtime
choices that affect computed scores and outputs. Finite precision and
calculation order can produce different values for the same model and
input. Changing GPU type or count and evaluation batch size can change
LLM outputs [@Yuan2025]. Batch-dependent kernels can also change outputs
as serving load changes on otherwise unchanged hardware [@TML2025].

For a guardrail, such differences can matter near a decision threshold;
they do not establish that every change degrades detection performance.
The application evaluates its applicable inputs and false-negative and
false-positive criteria. Its accepted conditions can cover multiple
hardware/runtime combinations, supported batch ranges, or a validated
batch-invariant implementation. vLLM documents one such implementation
mode, with version-dependent support and limitations
[@vLLMBatchInvariance]. Incident replay may require these runtime
conditions as well as the recorded model and inputs.

The relevant requirement is the numerical configuration actually used,
including intermediate computations where material, not a device's
advertised precision or a generic rule of "equal or higher precision".
Exact output reproducibility, bounded numerical variation and acceptable
application performance are different acceptance criteria supplied
externally to V-PEA.

### Latency-Sensitive Screening {#ai-latency-sensitive-screening}

An enterprise may require a model-based guardrail to return a complete
screening verdict before a payment-related action can proceed. The
deadline and timeout response are application choices; this example
asserts no industry-wide payment deadline. Independent transaction limits
and authorization controls remain application responsibilities.

The deployment can accept hardware/runtime configurations evaluated
against that deadline under specified input limits, concurrency,
scheduling, batching and resource allocation. Hardware identity alone
does not establish end-to-end response time. Triton's batcher documents
queueing, batching delay and timeout controls [@NVIDIATritonBatcher].
TensorRT documents performance variation due to clocks, power/thermal
conditions and the hardware/software environment
[@NVIDIATensorRTPerformance]. A matching accelerator model can therefore
be relevant to qualification without being sufficient to guarantee a
timely verdict.

Attestation can support confidence in relevant measured or enforced
settings where the complementary mechanism covers them. Performance
evaluation and runtime monitoring address operational behavior;
scheduling, admission and resource controls support the required service.
A percentile latency target is not a worst-case timing guarantee. A
release controller checks completion against its own deadline and holds
the action or uses an independently approved fallback if screening is
unavailable or late. A positive attestation cannot override a missed
deadline. This appendix defines neither a timing-proof mechanism nor
the application control protocol.

### Residency-Constrained Failover {#ai-regional-failover}

A workload handling sensitive data fails over to another region or
hardware/runtime configuration. The destination qualifies only when
both its execution conditions and the platform-bound residency appraisal
meet the application's requirements. An approved configuration outside
the permitted zone fails the residency condition; an in-zone host with
an unapproved configuration fails the execution condition.

The residency scope identifies the data, processing and storage covered
by applicable law, contract or organizational policy. Remote inference
workers and accelerators require their own location coverage where in
scope; they do not inherit the coordinating host's location. Retrieval
stores, logs, telemetry, caches, outputs, backups and external services
also need appropriate coverage. Host location alone establishes neither
complete data residency nor other sovereignty properties such as
jurisdiction over an operator or third-party access.

## Association with the Appraised Platform {#ai-host-rooted-binding}

The scope in (#scope) still applies: V-PEA's Target Environment is the
Workload Identity Agent. Its measurement does not measure every workload,
loaded model, accelerator or operation. The following are requirements
for complementary mechanisms, not guarantees added to V-PEA:

1. A trustworthy measurement path associates the workload's loader,
   runtime, configuration and execution instance with the appraised
   platform. The selected attestation mechanism authenticates the
   measurement source and its signing key. A quote over an untrusted
   application's supplied digest alone does not establish actual use.
2. A protected loading/enforcement path covers relevant artifacts,
   transformations and dynamic settings. Relevant accelerators retain
   their own evidence provenance and have verified associations with
   the instance and protected data path. A CPU/platform quote does not
   automatically cover GPU state, remote execution or its residency.
3. The serving credential or channel key is associated with that
   instance through the protected enforcement path. Host-TPM key
   possession alone does not identify the workload using it. Request
   and result association requires complementary operation binding;
   a channel credential alone does not prove which component executed
   a request.
4. Freshness and continued applicability are assessed for each input,
   including platform/runtime Evidence, location observations and
   application approval. A fresh nonce does not make an old observation
   recent. Relevant changes require the deployment's reappraisal or
   suspension controls, including treatment of existing sessions.

Valid integrity/residency Evidence for host A cannot authorize an
unrelated workload instance on host B. A shared nonce, configuration
hash or instance string does not establish that the records concern the
same execution instance. Layered/composite Evidence or separate
Attestation Results can be used when their subject relationships are
verified under the selected mechanisms. Sources need not share a host
attestation key, and every request need not trigger a new TPM quote.
Other roots of trust can provide the binding described in (#scope).

## Illustrative Appraisal and Use {#ai-guardrail-flow}

An enterprise consumes a provider-hosted screening service. Its security
team operates the Verifier, and its application's release controller is
the Relying Party. The Relying Party Owner configures trust in the
Verifier, accepted attestation roots, measurement sources and appraisal
policy. The provider's Workload Identity Agent assembles V-PEA Evidence
protected by the host TPM quote; supplementary workload Evidence comes
from the protected measurement/loading mechanism selected above. That
mechanism and its platform association are deployment assumptions, not
specified implementations supplied by this appendix.

1. The application owner supplies environment requirements, approved
   configurations and their external measurement definitions through
   its existing process.
2. In the RATS background-check model [@RFC9334], the controller conveys
   candidate Evidence to the Verifier and receives authenticated
   Results. The Verifier appraises integrity, residency and the
   complementary workload evidence, reporting subject relationships,
   coverage, limits and freshness. Specialized Verifiers can be used
   if their Results establish the required relationships.
3. The controller combines those Results with application approval. Its
   authorization makes the particular serving instance eligible for
   screening; it does not approve every transaction or certify model
   safety. Dispatch uses the instance-bound endpoint and protected path.
4. The application associates the returned verdict with the outstanding
   content/action and context, checks freshness and any deadline, and
   applies its release or fallback policy. Runtime changes or stale
   evidence trigger the established reappraisal/suspension procedure.

Candidate negative checks include combining unrelated host-A residency
and host-B runtime evidence; an authenticated BOM missing a required
setting; use of an unapproved numerical mode on a capable GPU; remote
execution lacking required residency coverage; a missed deadline despite
valid attestation; and a changed runtime still using an earlier serving
authorization. These are expected outcomes to test in a future
implementation, not executed conformance tests or a new admission protocol.

## Reuse and Relationship to Related Work {#ai-related-work}

RATS already supplies a processor- and Claim-neutral architecture,
including confidential machine-learning model protection [@RFC9334].
Host-rooted binding and model-related attestation are not unique to
this example. The RATS charter includes Evidence, Attestation Results,
Endorsements and Reference Values, while excluding formats/protocols
for appraisal policies [@RATSCharter]. This appendix consumes external
application requirements without standardizing their policy format.

| Reusable work | Contribution to this composition |
|:--------------|:---------------------------------|
| EAT [@RFC9711] and measured components [@RFC10013] | Protected Claims, profiles and component measurements |
| CoRIM [@I-D.ietf-rats-corim] | Reference Values, Endorsements and environment/key relationships |
| EAT Attestation Results [@I-D.ietf-rats-ear] and Geographic Results [@I-D.ietf-rats-geographic-results] | Appraisal context, component structure and geographic conclusions |
| TACRA [@I-D.novak-rats-tacra] | Attestation-conditioned credential acquisition, including SPIFFE/SPIRE integration |
| External BOMs/manifests (see (#ai-bom-configuration)) | Concrete configuration descriptions to match to trustworthy runtime evidence |

CoRIM, EAT Attestation Results and Geographic Results are RATS Working
Group drafts, not published RFCs. Their reuse still requires selecting
applicable profiles, authorities and measurement semantics. TACRA is
an individual Internet-Draft and work in progress. An encoding of a
measurement or relationship does not itself establish its truth.

The AI Model Admission draft [@I-D.elekula-rats-ai-model-admission]
combines model-package manifests, admission authorization statements
and associated attestation and status exchanges within a dedicated AI
model-admission profile, reusing RATS mechanisms. The separate Admission
Profile series [@I-D.elekula-rats-ai-model-admission-profile], AI
Inference Binding [@I-D.elekula-rats-ai-inference-binding] and Attested
Inference Receipts [@I-D.tsyrulnikov-rats-attested-inference-receipt]
also address aspects of model/runtime or operation binding. These are
individual Internet-Drafts and work in progress. Their hardware-backed
binding coverage is relevant to workload-specific RATS assurance.
Complementary mechanisms can establish authenticated relationships among
application artifacts, runtime instances and execution components.
Composition with V-PEA requires verified subject associations, appropriate
measurement coverage and compatible freshness. These proposals need not
use V-PEA, and V-PEA does not require their protocols. Attestable Audits
[@AttestableAudits2025] and Modelwrap [@Modelwrap2026] provide prior work
on attested evaluation and protected model identity, respectively.

This contribution applies the common platform-integrity/residency
profile across workload types, with inference as an example. Model
measurement definitions and application requirements remain external to
V-PEA. This scope boundary does not exclude workload-specific attestation
from RATS: authenticated component identity, configuration and operational
state can be relevant to its architecture and charter. Application
approval criteria and business authorization are supplied externally.
Additional workload-specific claims, formats or exchanges warrant an
identified interoperability need beyond existing mechanisms. The same
criterion applies here: this appendix identifies composition requirements
without specifying a complete AI binding protocol. External measurement
semantics, protected loading/accelerator association and request/result
binding need explicit specifications or deployment agreements, and
independent implementations to demonstrate the resulting assurance.

# Document History

## Changes from draft-ietf-rats-vpea-00

This revision incorporates the merged location-binding and workload-assurance
changes from the working-group repository source previously named
`draft-ietf-rats-verifiable-proof-of-environment-02.md`.

- Profiles signed MNO location statements, authenticated observation times,
  freshness and trusted device-to-platform association at observation time.
  Adds `mno-location-hash` and includes it and `geolocation-payload` in TPM
  quote qualifying data. These location-binding changes affect Evidence
  processing and are separate from the informative composition guidance.
- Clarifies geometry-input and digest-input ZKP assurance, authentication
  of location inputs, and the positive and negative appraisal cases.
- Adds informative inference use cases and guidance on associating
  application-defined configuration requirements with the appraised platform.
- Explains composition with workload-specific attestation, credential
  associations and per-operation authorization, including restricted artifact
  provisioning while complementary workload assurance remains pending.
- Identifies complementary RATS and WIMSE work, including TACRA, and qualifies
  the AegisSovereignAI proof-of-concept description and its implementation scope.
- Updates the document name, revision and publication date for the
  `draft-ietf-rats-vpea` series.

draft-ietf-rats-verifiable-proof-of-environment-00 was draft-lkspa-rats-verifiable-geo-fence-04, renamed when the RATS working group adopted it, with no content changes.

## Changes from draft-ietf-rats-verifiable-proof-of-environment-01

- Defined the statement that the MNO signs (`mno-statement`): a profile identifier, a scoped reference to the located device (its subscription and, where known, its equipment), the observation time, the exchange nonce as a challenge, and the location or a commitment to it. The MNO no longer signs `geolocation-payload` ((#mno-location)).
- Added `mno-location-hash`, and added it and `geolocation-payload` to the `tpm-quote` qualifying data, so that the quote covers the signed MNO statement and the proof URI and format ((#v-pea-evidence-structure) and (#tpm-quote-verification)).
- Added (#mno-appraisal): the checks a Verifier makes before it attributes an MNO observation to the Target Environment, including the observation time and an association between the located device and the platform that does not rest on the Attester. A Verifier can also query the MNO directly. MNO corroboration counts toward a location trust level only when it passes these checks. Noted that other signed location sources, such as GNSS receivers that sign their fixes, need the same properties.
- Distinguished a fresh exchange, an observation within policy, and a new observation ((#freshness)).
- Described how a Verifier conveys observation times, and how it sets the observation window and zone membership Claims of [@I-D.ietf-rats-geographic-results] ((#attestation-result)).
- Required the Verifier to check three public inputs of a zero-knowledge proof: the commitment to the observation (for an MNO-backed proof, the MNO's commitment), the zone definition (as its digest or its geometry), and the nonce. Required deployments to state who holds the commitment opening and the circuit specification to define the commitment scheme, and corrected the statement that a proof shows location at proof-generation time ((#zkp-security)).
- Corrected the `geolocation-proof-hash` description, and aligned the `mno-key-cert` validation requirement with Security Considerations.
- Added negative appraisal cases and a positive equivalent-geometry control (V-PEA Examples and Sensor Recipes appendix).
- Added an end-to-end example that follows one attestation through this document and [@I-D.ietf-rats-geographic-results], showing which document defines each step ((#end-to-end-example)).
- Distinguished geometry-input assurance from identity of the prover's zone-file octets; required the Verifier to derive the expected geometry and boundary digest from the same trusted policy definition, and the digest-input proof relation to bind that digest to the evaluated geometry ((#zkp-security)).
- Made unsupported profiles, missing authenticated observation times and insufficient device-to-platform association at observation time explicit rejection conditions for MNO-backed residency, including the limit of subscription-only references ((#mno-appraisal)).
- Clarified that omitting unknown observation bounds cannot make a deficient MNO statement acceptable, and aligned the worked example and appraisal cases ((#attestation-result) and (#appraisal-cases)).
- Clarified that proof-system soundness and TPM binding do not by themselves establish the authenticity of location inputs ((#zkp-security)).
- Updated the Geographic Attestation Results reference to the working group draft, and added a reference to CAMARA Location Verification.
- Updated the IANA note, now that the working group has adopted this document.
- Listed the sensor input recipes instead of tabulating them, so that the concatenation operator `||` renders correctly.

## Changes from draft-ietf-rats-verifiable-proof-of-environment-00

- Replaced "sealed" wording: the TPM quote is a signature by the Attestation Key, and nothing is sealed in the TPM 2.0 sense.
- Renamed the `tpm-quote-seal` field to `tpm-quote`.
- Corrected the `tpm-ak` and `geolocation-id-hash` descriptions, which overstated the binding: the quote identifies the platform that produced it, not the location sensor ((#v-pea-evidence-structure)).
- Stated that this document specifies the binding for TPM 2.0, that the binding does not depend on a TPM, and what another platform root of trust needs to provide (Abstract and (#scope)).
- Added checks to (#tpm-quote-verification) that the Attestation Key is accepted, that the quote's magic value is `TPM_GENERATED_VALUE`, and that the PCR digest matches accepted PCR values; corrected the field name to `extraData`.
- Described the Workload Identity Agent as the foundation for the identities of the workloads on its platform (Introduction).
- Noted that the reference implementation still uses the earlier field name (Implementation Status appendix).
- Added an Acknowledgments section.

## Changes from draft-lkspa-rats-verifiable-geo-fence-03

- Stated that V-PEA does not generate location Claims; it binds location Claims from location sources to platform integrity Evidence (Abstract and (#scope)).
- Described location sources that are attached devices with their own attestation capability as Attesters within a composite Attester ([@!RFC9334], Section 3.3); V-PEA defines no location-specific collection mechanism for them ((#scope)).
- Corrected the attester model table: location sources are not part of the platform's Attesting Environment ((#scope)).
- Added (#separation-of-concerns), which separates expressing and carrying location Claims, collecting them, and processing them under privacy and regulatory policy.
- Added the Location Source term, and renamed "Composite Geolocation" to "Corroborated Location", a Verifier-side conclusion ((#key-terms)).
- Noted, in the RATS Role Mapping section, that location information can also reach a Verifier as an Endorsement.
- Noted, in Security Considerations, that the TPM binding does not show that a location sensor is physically attached to the platform.
- Stated that a configured or self-declared location alone must not yield a positive Attestation Result ((#location-trust-levels)), and that `geolocation-id-hash` is not attestation of the sensor (V-PEA Examples and Sensor Recipes appendix).
- Replaced the IANA request with no IANA actions; the X.509 extension OID is allocated under a Private Enterprise Number.
- Converted citations so that the reference sections are generated, and listed optional and related documents as informative references.
- Corrected the WIMSE architecture reference to [@I-D.ietf-wimse-arch], and shortened values in the example instance so that all lines fit the 72-character limit.

{numbered="false"}
# Acknowledgments

The authors thank Mark Novak for his review of this document and for the discussions on roots of trust and on the separation of concerns for location claims that shaped draft-ietf-rats-verifiable-proof-of-environment-01. The authors thank Mikhail Sergeev for his review of the observation-time and device binding of location evidence, and of the scope of the MNO signature in the ZKP mode.


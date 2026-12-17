# Content Provenance Specification – Draft 0.4

November 13, 2026 · Olivier Dobberkau

## Status and changes

This is a working draft of an open, CMS-agnostic specification that lets automated agents verify who published a piece of web content, when, and on what sources.

### Changes since Draft 0.4 (unreleased)

| Change | Reason |
| --- | --- |
| The MX crosswalk (Section 5.1) no longer treats `generator` and `provenanceOrigin` as equivalent | In the current MX Provenance note `provenanceOrigin` states how content was created, not which system produced it |
| Section 5.2 lists MX fields without a CPS counterpart | The MX drafts gained fields since Draft 0.2 that overlap with CPS; they are named as open questions rather than adopted silently |
| Section 3.1 adds the optional members `image`, `video` and `audio` for the media of a Document | Agents could learn who wrote a page but not who made its pictures, under which licence they stand or whether AI produced them; the signature covered an image only through its `alt` text |
| A media entry carries the SHA-256 of the original file, and Publishers re-issue the Record when a listed file is replaced | Binds the signed Record to the bytes of the files it names; standalone media records are left to a later draft |
| Fact ids are unique per site (Section 3.3) | `/facts/{factId}` names no Document, so an id used twice on one site could not be resolved |
| Annex A.1 names the request a verifier makes to fetch a Document | A site that serves other representations, such as Markdown, to some clients would otherwise be hashed in different forms |
| Verifiers follow redirects; the Document URL is the URL after redirects (Annex A.1) | Sites redirect `/` to an index page; implementers recorded different URLs |
| The Record is a top-level JSON-LD object of its script element, not an element of an array or `@graph` (Annex A.4) | Two implementers searched for the Record differently |
| NFC is applied as of Unicode 15.1 (Annex A.2.4) | The normalisation result for characters assigned after an implementation's Unicode version was not fixed |
| A Record MAY carry further schema.org members, which the signature covers (Section 3.1) | Implementations emit members such as `dateModified` that the table does not list |
| A `keyId` is percent-encoded as one path segment in `/keys/{keyId}` (Section 3.4) | Key ids that are DID URLs contain `:` and `#` |
| A signed Record carries `url`, and verifiers check that it belongs to the origin the Document was fetched from (Annex A.5.2, step 2) | A signed Record could be copied to another site together with its public key and verified there; a registry key that signs for several sites made this possible by design |
| Section 3.5 defines attestations: identity attestations by a registry about a site and its keys, the challenge that proves control of domain and key, publication, revocation and verification. They never affect a level | A registry wanted to state who stands behind a site, and the specification had no place for third-party statements; Annex B lists signing-identity governance as open |
| The listing's `site` object MAY carry `attestations`; Section 3.4 defines the sub-path `registry-challenge` | Sites need a defined place for attestations and for the challenge answer, because other sub-paths are reserved |
| The vocabulary gains the terms of attestations and challenge responses, among them `domainAndKeyControl` | Attestations are JSON-LD; their validity ends with schema.org `expires`, because `validUntil` is a date for Facts |
| Records, attestations and challenge answers are signed with a W3C Data Integrity proof using the cryptosuite `eddsa-jcs-2022`, carried in `proof`; the member `signature` is withdrawn (Annex A.5) | The signature did not cover a signing time, the key it names or its purpose. A standard proof covers all three and can be checked with existing libraries and the W3C test suites |
| A proof states when it was made in `created`, and a verifier rejects a proof made after its key was retired (Annex A.5.2) | The rule that retired keys stay valid for earlier signatures could not be checked without a signing time |
| A Site Key is a verification method in the site's `did:web` DID document; a proof names it in `verificationMethod`, which is signed, and it must belong to the host of the Document | The `keyId` was not signed, and the key document format was CPS's own |
| RSA-PSS is no longer allowed; Site Keys are Ed25519 | `eddsa-jcs-2022` is Ed25519 only, and verifiers already had to support Ed25519 |
| A signed Record adds `https://w3id.org/security/data-integrity/v2` to its `@context`; the vocabulary drops `nonce` and `registry` | The Data Integrity context defines the terms of `proof` and protects `nonce`; a challenge answer now carries the nonce in `proof.challenge` and the registry in `proof.domain` |
| A Record MAY carry several proofs (a proof set) | A reviewer can add a proof without changing the Site Key proof; what such a proof means stays open (Annex B) |

### Changes in Draft 0.4

| Change | Reason |
| --- | --- |
| Section 3.4 defines the representation of the Audit Endpoint listing, its Document entries and the key resources | Implementations and verifiers need the same field names; until now they were fixed only by the reference implementation |
| URLs published in Records and at the Audit Endpoint MUST be absolute | A relative site base produced relative key URLs that verifiers could not resolve |
| Section 3.1 defines the JSON-LD representation of a Record and when it is complete | L2 requires a complete Record, which could not be checked without field names |
| Section 4 states testable requirements for every level, makes levels cumulative and per Document, and forbids claiming a level that is not reached | Implementations claimed levels from configuration rather than from what a Document actually offers |

### Changes in Draft 0.3

| Change | Reason |
| --- | --- |
| Annex A defines canonicalisation and signing normatively | Without a fixed algorithm, signatures cannot be checked by third parties |
| The content hash is carried in the Record as `contentHash`; the signature covers the canonical Record | One signature then binds text and Record, and the Record stays self-describing |
| Records may contain integers only, no fractional numbers | Removes the hardest part of JCS number serialisation and a common source of mismatches |
| Test vectors and a reference implementation are published in the conformance repository | Implementations can prove they compute the same bytes |
| Section 3.3 defines how Facts appear in the Record, the Document and as Web Annotations; the vocabulary gains `claim`, `subject`, `predicate`, `object`, `evidence`, `confidence`, `validUntil` | A reference implementation of Layer 3 exists and the shape needed to be fixed |
| Section 3.4 lists the defined sub-paths of the Audit Endpoint; Section 10 adds the IANA registration of the well-known URI suffix | RFC 8615 asks for well-known names to be registered, and implementations need a fixed path layout |

### Changes in Draft 0.2

Draft 0.2 reconstructed Draft 0.1 (May 2026) and folded in the open points raised since.

| Change | Reason |
| --- | --- |
| Namespace is `https://cms-provenance.org/ns/v1` | Draft 0.1 used `contentprovenance.org`; the initiative's chosen domain is cms-provenance.org |
| Layer 2 now requires verification, not only presence, of signatures | The closed WordPress PR #294 was criticised for shallow cryptographic verification |
| Canonicalisation must be invisible-byte safe | The same PR injected invisible Unicode bytes that corrupted adjacent plugins |
| Section 5 adds a mapping to the MX vocabulary | Tom Cranstoun (The Gathering) proposed CPS as the CMS binding profile of MX |
| Terms that collided with MX are resolved | `maintainedDate` adopted alongside `lastSubstantiveRevision`; `conformanceLevel` renamed to `cpsConformance`; `generator` kept, `provenanceOrigin` documented as the MX counterpart (Section 5.1) |
| Governance is an explicit open question | Vocabulary stewardship currently rests with one person; signing-identity governance is unresolved |

**Status.** Draft 0.3, November 2026. **Maintainers:** to be decided; initial drafting by dkd Internet Service GmbH, intended stewardship through a neutral body (TYPO3 Association, Open Website Alliance or a new working group). **Reference implementation:** TYPO3 first; Drupal, WordPress and Joomla are the stated follow-on goal.

## 1 Motivation

Schema.org describes what a page is; it does not say who made an assertion, when, or whether to trust it. As AI agents weight structured data more heavily for consequential decisions, that gap grows. This specification closes it with four layers that can be adopted independently or together.

The specification rewards content that is real, sourced and authored. It does not invent facts; it makes them legible when they exist.

## 2 Terminology

The keywords MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be read as in RFC 2119.

| Term | Meaning |
| --- | --- |
| Document | A single addressable resource published by the CMS, typically one URL |
| Fact | A discrete claim inside a Document, addressable by URI fragment or annotation target |
| Provenance Record | Structured metadata on origin, authorship and history of a Document or Fact |
| Site Key | The key pair a publisher uses to sign Provenance Records |
| Audit Endpoint | A well-known URL on the publisher's domain exposing machine-readable Provenance Records |
| Attestation | A statement by a third party about a site or a Record, signed with that party's key (Section 3.5) |
| Registry | A party that issues identity attestations; it is identified by a DID |

## 3 The four layers

Each layer builds on the one before, but a site can stop at any layer and claim the matching conformance level (Section 4).

### 3.1 Layer 1: Provenance Record

Every published Document MUST carry a Provenance Record containing at least:

- A stable Document identifier that survives URL changes.
- One or more authors, each identified by a URI (an ORCID, a schema.org/Person profile URL, or an internal user URI exposed by the CMS).
- The first publication timestamp, immutable after first publication.
- The last *substantive* revision timestamp (`lastSubstantiveRevision`), distinct from any technical save or republish.
- Optionally the date the content was last confirmed as still accurate (`maintainedDate`, adopted from MX). A confirmation without an edit updates `maintainedDate` only, never `lastSubstantiveRevision`.
- Optionally a reviewer or approver, identified by URI.
- A source list; each source has a URL, a human-readable description and an access date.
- The CMS that produced the Record, by name and version.

Records MUST be exposed in the Document as JSON-LD using schema.org plus the namespace in Section 6. They MAY also be exposed as Microdata or RDFa.

**Representation.** In JSON-LD, a Record is an object with:

| Property | Content |
| --- | --- |
| `@context` | `["https://schema.org", "https://cms-provenance.org/ns/v1"]`; a signed Record appends `"https://w3id.org/security/data-integrity/v2"` as a third element |
| `@type` | A schema.org type of creative work, such as `WebPage` or `Article` |
| `@id` | The stable Document identifier, a URI such as a `urn:uuid` |
| `author` | One or more objects of type `Person`, each with an `@id` that is the author's URI; `name` is optional |
| `datePublished` | The first publication timestamp |
| `lastSubstantiveRevision` | The last substantive revision timestamp |
| `maintainedDate` | Optional, see above |
| `reviewedBy` | Optional, an object of type `Person` with an `@id` |
| `citation` | The sources, each an object with `url`, `name` (the human-readable description) and `accessDate` (a date); MAY be omitted when there are none |
| `generator` | The CMS and its version |
| `cpsConformance` | The level the Document reaches (Section 4) |
| `url` | The absolute URL of the Document; required when the Record is signed (Annex A.5) |

Layers 2 and 3 add `contentHash`, `key`, `proof` and `claim`; `url` is required from Layer 2. A Record MAY carry further schema.org members, such as `headline` or `dateModified`; they are part of the canonical Record (Annex A.4) and therefore covered by the signature, and verifiers MUST NOT reject a Record because of them. A Record is **complete** when it has every member of this table that is not marked optional. Timestamps are date-times and dates as defined in RFC 3339.

**Media.** A Record MAY list the media used in the Document in the members `image`, `video` and `audio`, each an array of objects of type `ImageObject`, `VideoObject` or `AudioObject` in the order the media appear. Each medium appears once. An entry has the following properties, each omitted when it is not known; publishers MUST NOT emit empty or guessed values:

| Property | Content |
| --- | --- |
| `@id` | A stable identifier of the medium, a URI such as a `urn:uuid`. It survives replacing the file and is never reused for another medium |
| `contentUrl` | The absolute URL of the original file |
| `sha256` | SHA-256 over the bytes of the original file, lowercase hexadecimal |
| `encodingFormat` | The media type of the file |
| `creator` | An object with `name`; `@type` MAY be omitted when it is not known whether a person or an organisation made the medium |
| `copyrightNotice` | The copyright notice |
| `license` | The URL of the licence |
| `isBasedOn` | The URL the medium was taken from |
| `digitalSourceType` | How the medium came to exist, as a term IRI of the [IPTC Digital Source Type](https://cv.iptc.org/newscodes/digitalsourcetype/) vocabulary |

Media members are not part of completeness: a Record is complete without them and with incomplete entries, and missing media data MUST NOT lower the level a Document reaches.

`sha256` is computed over the original file as published at `contentUrl` at the time of signing. Verifiers MUST NOT expect a differently sized or converted variant served in the page to match it. Publishers MUST re-issue the Record when a listed file is replaced, so the signed hash matches the file at `contentUrl`.

Because the media members are part of the Record, the Layer 2 signature covers them (Annex A.4) and binds the Document to the hashes of the original files. The `alt` text of an image remains part of the canonical text (Annex A.2.3). A record per medium that can be verified without the Document, for example a medium found elsewhere and looked up by its hash, is left to a later draft.

### 3.2 Layer 2: Signature

A Provenance Record MAY be signed. If it is, the signature MUST cover a canonical hash of the Document content plus the Provenance Record.

- Hash: SHA-256 over the canonical text of the Document, carried in the Record as `contentHash` (Annex A.3).
- Signature: a W3C Data Integrity proof with the cryptosuite `eddsa-jcs-2022` (Ed25519), in the Record's `proof` member. It covers the canonical Record and the proof options, among them the signing time `created`, the key `verificationMethod` and the purpose `proofPurpose` (Annex A.4, A.5).
- The Site Key is a verification method in the DID document of the site, resolved with the `did:web` method (Section 3.4). Its public part MUST also be discoverable through the Audit Endpoint and MAY be linked from the Record via a `key` field.
- The proof MUST appear both in the Document (as a JSON-LD field) and in the Audit Endpoint entry.
- Rotation works through verification methods: a new key gets a new `keyId`, and retired keys stay in the DID document and at their stable URLs.
- **New in 0.2:** Verifiers MUST recompute the hash from the canonical form and check the signature against the published key. Reading the `proof` field is not verification.

Canonicalisation, signing and verification are defined in Annex A.

### 3.3 Layer 3: Fact-level addressing

A Document MAY expose individual Facts as separately addressable units. A Fact has:

- A URI of the form `https://example.org/document#fact-{id}`, or a Web Annotation target. The `{id}` MUST be unique among the Facts of a site, because `/.well-known/content-provenance/facts/{factId}` names no Document; it consists of the characters `a`–`z`, `0`–`9`, `-` and `_`. A publisher MUST NOT reuse an id for a different Fact, and SHOULD refuse a colliding id rather than change it, so that the Fact URI an editor chose stays stable.
- A subject, predicate and object in a vocabulary the publisher declares.
- An optional source URI.
- An optional confidence or recency annotation.

Facts MUST be embedded in the Document and SHOULD also be exposed as Web Annotations (a W3C Recommendation) at the Audit Endpoint.

**Representation.** In the Record, Facts are listed under `claim`, each as an object of type `Claim` with:

| Property | Content |
| --- | --- |
| `@id` | The Fact URI, `{Document URL}#fact-{id}` |
| `text` | The exact quoted words in the Document |
| `subject` | URI of what the Fact is about |
| `predicate` | URI of the property stated; a bare term is read as a schema.org term |
| `object` | The value: a string, or `{"@id": URI}` |
| `evidence` | Optional URI of a source supporting the Fact |
| `confidence` | Optional: `measured`, `estimated` or `asserted` |
| `validFrom`, `validUntil` | Optional dates bounding the validity of the Fact |

In the Document body, the quoted words SHOULD be wrapped in an element with the id `fact-{id}`, so the Fact URI resolves to them. Such wrapping MUST NOT change the canonical text (Annex A.2). Because the `claim` list is part of the Record, a signature covers the Facts.

At `/.well-known/content-provenance/facts/{id}`, a Fact is a W3C Web Annotation with motivation `describing`, the structured statement as its body and the Document as its target, selected by a `FragmentSelector` (`fact-{id}`) and a `TextQuoteSelector` with the quoted words. The TextQuoteSelector keeps a Fact identifiable when the fragment element is missing.

### 3.4 Layer 4: Audit Endpoint

Every implementing site MUST expose an Audit Endpoint at `/.well-known/content-provenance` returning JSON with:

- The site identity, including the public Site Key or a link to it.
- A list of published Documents, each with URL, stable identifier, hash, signature (if signed), publication timestamp and last substantive revision timestamp.
- Pagination through Link headers (RFC 8288).
- A `generator` field naming the CMS and version.

The Endpoint MAY expose Facts as Web Annotations under `/.well-known/content-provenance/facts`.

The following paths below `/.well-known/content-provenance` are defined. Other sub-paths are reserved for future versions of this specification; implementations MUST NOT define their own.

| Path | Content |
| --- | --- |
| `/.well-known/content-provenance` | The Audit Endpoint listing; further pages through Link headers |
| `/.well-known/content-provenance/keys` | All Site Keys, including retired ones, as JWK (RFC 7517, RFC 8037) |
| `/.well-known/content-provenance/keys/{keyId}` | One Site Key; the target of a Record's `key`. The `keyId` is placed in the path as a single segment, percent-encoded as in RFC 3986, Section 2.1; for a DID URL, `:` becomes `%3A` and `#` becomes `%23` |
| `/.well-known/content-provenance/facts/{factId}` | One Fact as a Web Annotation (Layer 3) |
| `/.well-known/content-provenance/registry-challenge` | Optional: the site's answer to a registry challenge (Section 3.5), present only while a registry checks the site |

All of these resources MUST be readable without authentication by the auditors the publisher admits (Section 7) and SHOULD allow cross-origin reads (`Access-Control-Allow-Origin: *`), so that browser-based verifiers work.

**Representation.** The listing is a JSON object (`application/json`) with:

| Property | Content |
| --- | --- |
| `@context` | `["https://schema.org", "https://cms-provenance.org/ns/v1"]`; when an entry carries a `proof`, `"https://w3id.org/security/data-integrity/v2"` is appended as a third element |
| `specVersion` | The version of this specification the listing follows, such as `"0.4"` |
| `generator` | The CMS and its version, as in the Record |
| `cpsConformance` | The level the site claims (Section 4), an integer from 1 to 4 |
| `site` | An object with `url`, the site's base URL, and `keys`, the URL of the key list; `keys` is required from L3. It MAY carry `attestations`, an array of identity attestations about the site (Section 3.5), each exactly as its issuer signed it |
| `totalItems` | The number of Documents across all pages |
| `page`, `pageSize` | The number of this page, counted from 1, and the maximum number of entries per page |
| `documents` | The Document entries of this page |

Each Document entry has:

| Property | Content |
| --- | --- |
| `url` | The Document URL |
| `@id` | The stable Document identifier, the same as the Record's `@id` |
| `datePublished`, `lastSubstantiveRevision` | As in the Record |
| `maintainedDate` | Optional, as in the Record |
| `cpsConformance` | The level the Document's Record claims |
| `contentHash`, `proof` | As in the signed Record, unchanged; required when the Document is signed, absent otherwise |

Pages are linked with the relations `next` and `prev` (RFC 8288); `first` and `last` SHOULD be given as well. A page number beyond the last page MUST be answered with status 404.

The key list at `/keys` is a JSON object with one member, `keys`, an array of key entries. The resource `/keys/{keyId}` is a single key entry. A key entry has:

| Property | Content |
| --- | --- |
| `keyId` | The `id` of the key's verification method in the site's DID document, a DID URL such as `did:web:example.org#site-key-2026-11`. A proof names the key with this value in `verificationMethod` |
| `algorithm` | `Ed25519` |
| `publicKeyJwk` | The public key as a JWK (RFC 7517; RFC 8037 for Ed25519), the same key as in the DID document. It MUST NOT contain private key members such as `d` |
| `createdAt` | When the key was created |
| `retiredAt` | When the key was retired, or `null` while it is active. A proof made with the key at or after this time does not verify (Annex A.5.2) |

**Site DID.** The DID of a site is `did:web:` followed by the host of its origin; a port is written as `%3A` and the port number, as in `did:web:example.org%3A8443`. Its DID document is served at `https://{host}/.well-known/did.json`, as the `did:web` method defines. From L3, the DID document MUST list every Site Key, active or retired, under `verificationMethod` as a verification method of type `Multikey`, with `controller` the site's DID and `publicKeyMultibase` the Ed25519 public key (multicodec prefix `0xed01`, base58-btc, beginning with `z6Mk`). It MUST reference each of them from `assertionMethod`. A retired key stays listed, so that Records signed before its retirement keep verifying; when it was retired is stated by `retiredAt` at `/keys`. A key that answers a registry challenge (Section 3.5) MUST also be referenced from `authentication`. A compromised key is removed (Section 7).

All URLs in the listing, in key entries, in Records (`@id` of Facts, `key`) and in Web Annotations MUST be absolute. All timestamps are date-times as defined in RFC 3339.

### 3.5 Attestations

An attestation is a statement by a third party, signed with that party's key. It is optional and never part of conformance: a Document reaches the same level with or without attestations, and a verifier MUST NOT raise or lower a level because of one. Which issuers a verifier trusts is the verifier's own policy; this specification names none.

This draft defines one type, `identity`: a registry states that a site and its signing keys belong to a named publisher. The types `review` (a reviewer approves a Record) and `transparency` (a log has recorded a Record) are reserved for later drafts.

**Representation.** An attestation is a JSON object with:

| Property | Content |
| --- | --- |
| `@context` | `["https://schema.org", "https://cms-provenance.org/ns/v1", "https://w3id.org/security/data-integrity/v2"]` |
| `@type` | `ProvenanceAttestation` |
| `@id` | The absolute URL at which the issuer publishes the attestation |
| `attestationType` | `identity` |
| `issuer` | The DID of the issuer; verifiers MUST support `did:web` |
| `subject` | An object with `site`, the origin of the site (scheme, host and port), and `keys`, the site keys the issuer checked, each an object with `keyId` and `publicKeyJwk` |
| `statement` | An object with `publisher` (an object with `name` and optionally `@id`, a URI of the publisher), `method` (an IRI naming what the issuer checked) and optionally `comment` |
| `issuedAt`, `expires` | When the attestation was made and when it stops being valid (RFC 3339 date-times) |
| `proof` | A Data Integrity proof as in A.5.1; its `verificationMethod` names a verification method of the issuer |

Keys are listed with their JWK, not only their `keyId`, so that a different key published later under the same `keyId` is not covered. The method `https://cms-provenance.org/ns/v1#domainAndKeyControl` means that the issuer checked control of the domain and possession of the keys (below), and nothing about the publisher's legal identity. Issuers that check more name their own method.

**Signature.** The issuer signs the attestation as a Record is signed (A.5.1): with a Data Integrity proof using `eddsa-jcs-2022` and `proofPurpose` `assertionMethod`, over the attestation without its `proof` member, with the same restriction to integers. Because `@type` and `attestationType` are among the signed bytes, an attestation proof cannot be mistaken for a Record proof.

**Proving control.** Before it attests with the method `domainAndKeyControl`, an issuer sends the site a nonce. The site answers at `/.well-known/content-provenance/registry-challenge` with a JSON object:

| Property | Content |
| --- | --- |
| `@type` | `RegistryChallengeResponse` |
| `site` | The origin of the site |
| `proof` | A Data Integrity proof as in A.5.1, made with an active Site Key, with `proofPurpose` `authentication`, `challenge` the nonce, unchanged, and `domain` the DID of the issuer that sent it |

The issuer fetches the answer over HTTPS, checks `site`, `proof.challenge` and `proof.domain`, and verifies the proof as in A.5.2, step 8. The key MUST be referenced from `authentication` in the site's DID document (Section 3.4) and MUST be the key the site publishes at `/keys`; `created` MUST lie after the issuer sent the nonce. Fetching it from the domain shows control of the domain; the proof shows possession of the key. An attestation covers only keys proven this way. Sites SHOULD serve an answer only while the check runs, for at most an hour, and with `Cache-Control: no-store`.

**Publication.** The issuer publishes each attestation at its `@id`. Its DID document names a revocation list as a service of type `CpsRevocationList`: a JSON object with one member, `revoked`, an array of objects with `@id` and `revokedAt`. The site copies the attestation, unchanged, into `site.attestations` of its listing (Section 3.4).

**Verification.** A verifier checks an identity attestation as follows. It is valid only if every step succeeds.

1. Resolve `issuer` and take the verification method named in `proof.verificationMethod`. Its DID MUST be `issuer`, it MUST be referenced from `assertionMethod`, and `proof.proofPurpose` MUST be `assertionMethod`.
2. Verify the proof as in A.5.2, step 8, over the attestation without `proof`.
3. Check that `issuedAt` ≤ now < `expires`. Fetch the revocation list; the attestation MUST NOT be listed. If the list cannot be fetched, the verifier reports that revocation was not checked.
4. Check that `subject.site` is the origin of the Audit Endpoint the attestation was read from.
5. For each Record proof, the attestation covers the key only if the key's `keyId` and JWK at `/keys` both equal an entry of `subject.keys`.

A verifier reports a valid attestation next to the level, with the publisher, the issuer and the method, and reports which signing keys it does not cover. It reports an invalid attestation and otherwise ignores it.

## 4 Conformance levels

A site conforms at one of four levels and claims it with a `cpsConformance` field in the Audit Endpoint and in each Provenance Record.

| Level | Name | Requires |
| --- | --- | --- |
| L1 | Discoverable | Roughly today's SEO baseline: the Document is listed in an XML sitemap ([sitemaps.org](https://www.sitemaps.org/protocol.html)) at `/sitemap.xml` or named in `/robots.txt`, names its canonical URL with an absolute `<link rel="canonical">`, and carries schema.org metadata as JSON-LD |
| L2 | Provenance | Layer 1: the Document has a complete Provenance Record (Section 3.1) |
| L3 | Verifiable | Layers 1 and 2: the Record is signed and verifies (Annex A.5.2) |
| L4 | Citable | Layers 1 to 4: the Audit Endpoint conforms to Section 3.4 and lists the Document, and every Fact the Record lists conforms to Section 3.3. A Document without Facts can reach L4 |

Levels are cumulative: a Document reaches a level only if it also meets every lower one. A Record MUST NOT claim a higher level than its Document reaches; a Record that is not complete claims at most L1. The Audit Endpoint claims the lowest level among the Documents it lists. Attestations (Section 3.5) do not affect any level.

## 5 Relationship to existing standards

| Standard | Relationship |
| --- | --- |
| schema.org | Extended, not replaced. Records map to Article, CreativeWork, Person and, where applicable, Claim |
| C2PA (content credentials, originally for images) | Informs the signature layer; manifests are not required. Media entries (Section 3.1) state origin, licence and hash of a file without a manifest; a future profile MAY reference existing C2PA manifests and define manifest emission for text |
| W3C Web Annotations | Canonical external representation of Facts (Layer 3) |
| W3C Data Integrity and EdDSA Cryptosuites | Records, attestations and challenge answers carry Data Integrity proofs with the cryptosuite `eddsa-jcs-2022`. Annex A.5 profiles it: it requires `created`, fixes the context and the key's DID, and forbids some proof options |
| W3C DID and Verifiable Credentials | Site Keys are verification methods in the site's `did:web` DID document (Section 3.4); issuers of attestations are identified by DIDs (Section 3.5). Verifiers MUST support `did:web`. Attestations use the proof format of Verifiable Credentials but are not Verifiable Credentials; a later draft may offer them in that form |
| Sitemaps protocol | Complemented, not replaced, by the Audit Endpoint |
| MX (Machine Experience vocabulary, The Gathering) | Proposed layering: MX governs the vocabulary, CPS defines how a CMS emits and serves it. Crosswalk below |

### 5.1 MX crosswalk: names to resolve first

These terms meant different things in CPS and MX, or the same thing under two names. They are settled in Draft 0.2 so that CMS fields can be fixed without later migrations.

| CPS | MX | Issue | Resolution |
| --- | --- | --- | --- |
| `lastSubstantiveRevision` | `maintainedDate` | Similar sounding, different semantics: last real edit vs last confirmation that the content is still accurate | Both kept. CPS adopts `maintainedDate` from MX as an optional Layer 1 field; merging them would lose information |
| `cpsConformance` (formerly `conformanceLevel`) | `mxCompliance` | Format compliance vs editorial truthfulness must stay separate | Renamed with a `cps` prefix so the two can never be confused |
| `generator` | `provenanceOrigin` | Different meanings: `generator` names the CMS and its version; `provenanceOrigin` states how the content was created (`human-directed`, `ai-assisted`, `automated-fact-check`) | Not equivalent; consumers MUST NOT treat one as the other. `generator` is kept, following HTML `meta name="generator"` and Atom. CPS has no counterpart to `provenanceOrigin` yet (Section 5.2) |

The first version of this crosswalk (Draft 0.2) compared MX against the TYPO3 implementation described in the PRD. It was checked against this specification text and the MX drafts as published on 24 October 2026 (MX Provenance note v1.3, MX Core Metadata note, MX Carrier Formats note, MX Contract Fingerprinting and Signing note); that check corrected the `generator` row.

### 5.2 MX fields without a CPS counterpart

These MX fields have no counterpart in this specification. None is adopted yet; each is an open question for a later draft.

| MX field | MX meaning | Relation to CPS |
| --- | --- | --- |
| `provenanceOrigin` | How the content was created: `human-directed`, `ai-assisted` or `automated-fact-check` | Fits Layer 1 as an optional Record field; would let a Record disclose AI involvement per Document |
| `reviewCycle` | How often the content is reviewed (`quarterly`, `on-change` …); with `maintainedDate` it lets agents spot stale content | Complements `maintainedDate`, which CPS already adopts |
| `provenanceUri`, hosted `.mxprov.json` record | Link to a separate record of the parties, regulatory frameworks and steps behind a document, aimed at AI governance | Different scope from the CPS Record, which states authorship, dates and sources and is signed with the text. A CPS Record could link such a record; the two are not merged |
| `canonicalUri`, `summary`, `conformsTo`, `trainingDataPolicy` | The four fields MX requires at its Level 2, carried in HTML as `<meta name="mx:…">` | `canonicalUri` equals the Document URL, `conformsTo` can name this specification. `summary` and `trainingDataPolicy` have no CPS source. Emitting them is a CMS matter, not part of the Record or its signature |

MX carries media metadata in the file (XMP, Carrier Formats §3.5) or in a sidecar file (`.mx.yaml`, §3.7), and derives an IPTC `digitalSourceType` from its AI Usage Declaration. Both are compatible with the media entries of Section 3.1, which use the same IPTC vocabulary; a CMS can emit both from the same metadata. Neither is adopted.

MX signs contracts over a fingerprint of its own (canonical JSON, SHA-256; signature algorithm left open). It has not been compared byte for byte with the canonicalisation in Annex A.

## 6 Vocabulary

Fields that schema.org does not cover live in a small extension vocabulary under `https://cms-provenance.org/ns/v1`. The vocabulary file is normative and published alongside this specification. Who governs changes to it is an open question (Annex B).

Attestations use the schema.org terms `publisher`, `expires` and `comment` and the vocabulary terms `ProvenanceAttestation`, `RegistryChallengeResponse`, `attestationType`, `issuer`, `issuedAt`, `statement`, `method`, `domainAndKeyControl`, `site`, `keys` and `attestations`. The end of an attestation's validity is `expires`, not `validUntil`, because the vocabulary defines `validUntil` as a date for Facts.

Proofs use the terms of the Data Integrity context `https://w3id.org/security/data-integrity/v2`, which a signed Record, an attestation and a listing with proofs name in `@context`. The vocabulary defines no term that context defines. It keeps `signature`, `algorithm`, `signatureValue` and `keyId`: the first three for Records signed in the Draft 0.4 format (Annex A.5.2), `algorithm` and `keyId` for key entries.

## 7 Privacy and security considerations

- Authors MAY be identified pseudonymously through opaque URIs; real names are not required.
- The Audit Endpoint exposes publication metadata, which can be sensitive. Publishers MAY apply rate limits or authentication, provided good-faith auditors can still reach it.
- Private Site Key material MUST NOT appear in the Endpoint or in any Document.
- If a Site Key is compromised, the publisher MUST remove it from the site's DID document and from `assertionMethod`, set its `retiredAt` at `/keys`, and re-sign the affected Records with a new key. Proofs made with a removed key no longer verify, whatever their `created`.
- `created` is stated by the signer. It lets a verifier apply the retirement of a key (Annex A.5.2), but it does not prove when a proof was made: whoever holds a key can backdate a proof. Proof of time needs a third party, such as a transparency log (the reserved attestation type `transparency`, Section 3.5).
- **New in 0.2:** Whatever is embedded in a Document (identifiers, hashes, signatures) MUST NOT use invisible or non-printing characters, so that embedding cannot corrupt content handled by other plugins or extensions.
- **New in 0.2:** The trust anchor for a signature is the Site Key published by the site. Who is allowed to hold that key, and how a publisher proves who it is, is not defined here (Annex B).
- An identity attestation does not replace that anchor; it adds a third party's statement about who runs the site. With the method `domainAndKeyControl` it says nothing about legal identity: a verifier MUST NOT present it as proof of who the publisher is.
- A registry's private key signs statements about many sites. Issuers SHOULD keep it offline and sign attestations outside the server that publishes them.

## 8 Reference implementation

The TYPO3 reference implementation is the extension family [`provenance`](https://github.com/dkd-dobberkau/typo3-provenance) (Layer 1), with [`provenance_signing`](https://github.com/dkd-dobberkau/typo3-provenance-signing), [`provenance_facts`](https://github.com/dkd-dobberkau/typo3-provenance-facts) and [`provenance_audit`](https://github.com/dkd-dobberkau/typo3-provenance-audit) for Layers 2 to 4. Implementations for other CMS are encouraged. The conformance repository also holds a reference registry tool (`registry.py`) that issues identity attestations as static files. Conformance is determined by this specification, not by any implementation. Reviews of the implementation should be kept small enough to review; the data model for TYPO3 is kept in a separate document, the [TYPO3 PRD](https://github.com/dkd-dobberkau/cms-provenance.org/blob/main/docs/prd-typo3-extensions.md).

## 9 Versioning

This specification follows semantic versioning. A breaking change increments the major version. The Audit Endpoint declares the implemented version in a `specVersion` field.

## 10 IANA considerations

This specification registers the following entry in the "Well-Known URIs" registry established by RFC 8615:

| Field | Value |
| --- | --- |
| URI suffix | `content-provenance` |
| Change controller | Content Provenance Specification maintainers, contact <hello@cms-provenance.org>. Change control is intended to move to the neutral body that takes over stewardship (see Status). |
| Specification document(s) | This document, Section 3.4 and Section 10 |
| Status | provisional |
| Related information | Sub-paths are defined in Section 3.4. The suffix is used by the Audit Endpoint, the Site Key documents and Fact annotations of the Content Provenance Specification. |

The status is provisional while the specification is a draft. It will be changed to permanent with version 1.0.

## Annex A: Canonicalisation and signing (normative)

This annex turns a published Document and its Provenance Record into exactly defined bytes, so that any party can recompute the hash and check the signature. A reference implementation and test vectors are published in the [conformance repository](https://github.com/dkd-dobberkau/content-provenance-conformance) (`reference/python`, `vectors/canonicalization`). Where they disagree with this annex, this annex wins.

Overview:

1. Extract the canonical text of the Document (A.2) and hash it into `contentHash` (A.3).
2. Serialise the Record, including `contentHash` and excluding `proof`, with JCS (A.4).
3. Build the proof options, hash them and the Record, sign both hashes with `eddsa-jcs-2022`, and add the `proof` object to the Record (A.5).

### A.1 Input

The input is the HTML of the Document as served at its URL in response to an HTTP `GET` request with the header `Accept: text/html` and without cookies or other credentials. A publisher MUST serve the signed HTML to that request. Verifiers follow redirects (HTTP status 301, 302, 303, 307 and 308); the Document URL used in every later step is the URL after the last redirect. Publishers SHOULD list that final URL as `url` at the Audit Endpoint. The response is parsed with the HTML parsing algorithm of the WHATWG HTML Living Standard. Element names are compared by local name, regardless of namespace (SVG and MathML elements live in their own namespaces after parsing). Text is a sequence of Unicode code points.

### A.2 Canonical text

#### A.2.1 Content roots

The content roots are determined as follows, in this order:

1. If any element carries the attribute `data-cps-content`, the content roots are those elements in document order, except elements that are descendants of another such element.
2. Otherwise, the first `main` element.
3. Otherwise, the `body` element.

Publishers SHOULD mark the editorial content explicitly with `data-cps-content` or keep navigation, headers and footers outside `main`. Text outside the content roots is not covered by the signature.

#### A.2.2 Excluded subtrees

A walk over a content root skips an element and all its descendants if

- its local name is one of `head`, `script`, `style`, `template`, `noscript`, `iframe`, `object`, `embed`, `canvas`, `svg`, `button`, `input`, `select`, `textarea`; or
- it carries the attribute `hidden`; or
- it carries the attribute `aria-hidden` with the value `true` (ASCII case-insensitive); or
- it carries the attribute `data-cps-ignore`.

Comments and processing instructions are skipped. Publishers SHOULD mark per-request content inside a content root, such as form tokens or personalised greetings, with `data-cps-ignore`.

#### A.2.3 Text extraction

Walk each content root depth-first in document order and build a string:

- Before each content root and after it, emit a line break (U+000A).
- When entering and when leaving an element whose local name is one of `address`, `article`, `aside`, `blockquote`, `caption`, `dd`, `details`, `dialog`, `div`, `dl`, `dt`, `fieldset`, `figcaption`, `figure`, `footer`, `form`, `h1` to `h6`, `header`, `hgroup`, `hr`, `li`, `main`, `nav`, `ol`, `p`, `pre`, `section`, `summary`, `table`, `tbody`, `td`, `tfoot`, `th`, `thead`, `tr`, `ul`, emit a line break.
- For a `br` element, emit a line break.
- For an `img` element, emit the value of its `alt` attribute, if any.
- For a text node, emit its data. Outside a `pre` element, each U+000A in the data is emitted as U+0020; inside a `pre` element it is emitted unchanged.

Line breaks therefore come from document structure only; how the HTML source is wrapped has no effect.

#### A.2.4 Normalisation

Apply these steps to the extracted string, in order:

1. **Remove invisible and control characters.** Remove every code point in the following ranges. They are the code points of General Category Cf as of Unicode 15.1, frozen here so that the result does not depend on an implementation's Unicode version, plus the C0 and C1 controls not handled in step 3:
   U+0000–U+0008, U+000E–U+001F, U+007F–U+009F, U+00AD, U+0600–U+0605, U+061C, U+06DD, U+070F, U+0890–U+0891, U+08E2, U+180E, U+200B–U+200F, U+202A–U+202E, U+2060–U+2064, U+2066–U+206F, U+FEFF, U+FFF9–U+FFFB, U+110BD, U+110CD, U+13430–U+1343F, U+1BCA0–U+1BCA3, U+1D173–U+1D17A, U+E0001, U+E0020–U+E007F.
2. **Compose.** Convert to Unicode Normalization Form C as defined in Unicode Standard Annex #15 for Unicode 15.1. By the Unicode normalization stability policy, the result does not change in later versions for characters assigned in 15.1; for characters assigned later, implementations on an older Unicode version leave them unchanged, and publishers SHOULD NOT rely on them being composed.
3. **Unify whitespace.** Replace each of U+0009, U+000B, U+000C, U+000D, U+00A0, U+1680, U+2000–U+200A, U+2028, U+2029, U+202F, U+205F, U+3000 with U+0020.
4. **Collapse.** Split the string at U+000A into lines. In each line, replace every run of U+0020 with a single U+0020 and remove leading and trailing U+0020. Drop empty lines. Join the remaining lines with U+000A. There is no line break at the start or end.

The result is the **canonical text**. Encoded as UTF-8, without byte order mark, it forms the **canonical text bytes**.

Step 1 makes the hash insensitive to invisible bytes injected into content, as required in Section 7.

### A.3 Content hash

`contentHash` is the string `sha256:` followed by the SHA-256 digest of the canonical text bytes, written as 64 lowercase hexadecimal digits. It is a top-level property of the Record.

### A.4 Canonical Record

The **Record** is the JSON-LD object of the Document whose `@context` contains `https://cms-provenance.org/ns/v1`, either as the string value of `@context` or as an element of its array. It MUST be the top-level value of a `script` element of type `application/ld+json`; an object inside an array or inside `@graph` is not a Record. If a Document contains more than one such object, it is not conformant at L3.

The **canonical Record bytes** are the UTF-8 encoding of the JSON Canonicalization Scheme (RFC 8785) serialisation of the Record after removing its top-level `proof` member. All other members, including `@context` and `contentHash`, are part of the canonical Record. A Record MUST NOT carry the member `signature`, except a Record signed in the Draft 0.4 format (A.5.2).

Records MUST NOT contain numbers other than integers in the range −(2^53−1) to 2^53−1. With that restriction, RFC 8785 reduces to: object members sorted by the UTF-16 code units of their names; no insignificant whitespace; strings escaped only for `"`, `\`, and code points below U+0020 (`\b`, `\f`, `\n`, `\r`, `\t`, otherwise `\u00xx` in lowercase hex); integers in plain decimal notation.

### A.5 Signature

A Record is signed with a Data Integrity proof (W3C Verifiable Credential Data Integrity 1.0) using the cryptosuite `eddsa-jcs-2022` (W3C Data Integrity EdDSA Cryptosuites v1.0). This annex profiles that cryptosuite: every proof defined here is a valid `eddsa-jcs-2022` proof, and a conforming library computes the same bytes. The profile adds requirements the cryptosuite leaves open; where the two differ, this annex wins.

#### A.5.1 Signing

1. Set `url` to the absolute URL of the Document, compute `contentHash` (A.3) and set it on the Record. Set `@context` to `["https://schema.org", "https://cms-provenance.org/ns/v1", "https://w3id.org/security/data-integrity/v2"]`.
2. Compute the canonical Record bytes (A.4).
3. Build the **proof options**, an object with these members:

   | Member | Value |
   | --- | --- |
   | `@context` | The Record's `@context`, copied unchanged |
   | `type` | `DataIntegrityProof` |
   | `cryptosuite` | `eddsa-jcs-2022` |
   | `created` | The time of signing, in UTC, in the form `YYYY-MM-DDThh:mm:ssZ` |
   | `verificationMethod` | The `keyId` of an active Site Key, a DID URL under the site's DID (Section 3.4) |
   | `proofPurpose` | `assertionMethod` |

   A Site Key proof on a Record MUST NOT carry `expires`, `domain`, `challenge`, `nonce` or `previousProof`. It MAY carry `id`.
4. Compute the **canonical proof bytes**, the UTF-8 encoding of the JCS serialisation of the proof options.
5. Compute **hashData**, 64 bytes: the SHA-256 of the canonical proof bytes, followed by the SHA-256 of the canonical Record bytes.
6. Sign hashData with the private Site Key, Ed25519 as in RFC 8032 (PureEdDSA). The input to Ed25519 is hashData, not the canonical Record bytes.
7. Encode the 64-byte signature as a Multibase value in base58-btc: the character `z` followed by the signature in the base58 Bitcoin alphabet. This is `proofValue`.
8. Add the proof options with `proofValue` as the top-level member `proof` of the Record:

```json
"proof": {
  "@context": ["https://schema.org", "https://cms-provenance.org/ns/v1", "https://w3id.org/security/data-integrity/v2"],
  "type": "DataIntegrityProof",
  "cryptosuite": "eddsa-jcs-2022",
  "created": "2026-12-17T09:30:00Z",
  "verificationMethod": "did:web:example.org#site-key-2026-11",
  "proofPurpose": "assertionMethod",
  "proofValue": "z…"
}
```

**Proof sets.** `proof` MAY be an array of proofs. Each proof in the array is made over the Record without its `proof` member, as for a single proof. A signed Record carries exactly one Site Key proof, the one whose `verificationMethod` belongs to the site's DID. What other proofs state, and whether a verifier reports them, is not defined in this draft (Annex B); they do not affect any level.

#### A.5.2 Verification

A verifier MUST perform all of the following steps. The signature is valid only if every step succeeds.

1. Fetch the Document as defined in A.1, following redirects, and find the Record (A.4).
2. Check that the Record is bound to the fetched Document. The Record's `url` MUST have the same origin (scheme, host and port) as the Document URL after redirects (A.1), and MUST equal either that URL or the absolute URL the Document names with `<link rel="canonical">`.
3. Compute the canonical text of the fetched Document (A.2) and its content hash (A.3). Compare it with the Record's `contentHash`. They MUST be equal.
4. Select the Site Key proof: the proof, or the element of the `proof` array, whose `verificationMethod` is a DID URL whose DID is the DID of the Document URL's origin (Section 3.4). There MUST be exactly one. Its `type` MUST be `DataIntegrityProof`, its `cryptosuite` `eddsa-jcs-2022` and its `proofPurpose` `assertionMethod`, and it MUST carry `created` and no member that A.5.1 forbids.
5. The proof's `@context` MUST be equal to the Record's `@context`. (The cryptosuite requires only that the Record's `@context` starts with it.)
6. Resolve the site's DID with the `did:web` method and take the verification method named in `verificationMethod`. It MUST be of type `Multikey` with an Ed25519 public key, and it MUST be referenced from `assertionMethod`.
7. Fetch the key entry at `/keys/{keyId}` (Section 3.4) for the same `keyId`. Its public key MUST be the same as in the DID document. `created` MUST NOT be later than the time of verification, allowing for at most five minutes of clock skew. If `retiredAt` is not `null`, `created` MUST be earlier than `retiredAt`.
8. Compute the canonical Record bytes (A.4), and the canonical proof bytes from the proof without `proofValue` (A.5.1, step 4). Compute hashData (A.5.1, step 5), decode `proofValue` and verify it as an Ed25519 signature over hashData with the public key.

A Record that carries a `proof` but fails any step MUST be treated as unsigned, and the Document MUST NOT be reported as conforming at L3 or above.

Step 2 prevents a signed Record from being served, together with a copy of its public key, by another site; step 4 does the same for the key, because `verificationMethod` is covered by the proof. Because `url` is covered by the proof, it cannot be removed.

**Records signed in the Draft 0.4 format.** Such a Record carries `signature` instead of `proof`. While this specification is a draft (0.x), a verifier MAY verify it as Draft 0.4, Annex A.5.2 defines, and MUST then report the Document as signed in the Draft 0.4 format, without a signing time. If the Record carries `url`, step 2 above applies as well; if it does not, the verifier skips step 2 and MUST report the Document as not bound to its origin. A Record that carries both `signature` and `proof` is treated as unsigned. From version 1.0, a Record without a `proof` is unsigned.

### A.6 Test vectors

The conformance repository holds vectors under `vectors/canonicalization`. Each vector has an `input.html`, a hand-written `expected-text.txt` with the canonical text, a `record.json`, and an `expected.json` with `contentHash`, the canonical Record bytes, the proof options, the canonical proof bytes, hashData in hexadecimal, and the Record signed with the Ed25519 test key from RFC 8032, Section 7.1, TEST 1 (`vectors/keys/test-key.json`). In the vectors, the test key is the verification method of the DID document in `vectors/keys`, and `created` is fixed, so that the proof is reproducible. An implementation conforms to this annex if it reproduces every `expected-text.txt` and every value in `expected.json`.

Vectors for attestations (Section 3.5) are under `vectors/attestations`: a challenge response, an identity attestation and the issuer's DID document, all signed with the same test key, and an `expected.json` with their canonical serialisations, their canonical proof bytes and hashData.

## Annex B: Open questions

- Whether Annex A should cover documents other than HTML (PDF, feeds).
- Reviewer signatures: a Record MAY carry a proof set (Annex A.5.1), so a reviewer can add a proof without changing the Site Key proof. What such a proof states, and how its key is bound to `reviewedBy`, is open.
- Whether the Audit Endpoint stays a paginated listing or gains a query interface.
- How to express a deprecated Document (404, redirect or tombstone Record).
- Federation: whether one Endpoint can reference Records hosted elsewhere.
- Editor UX expectations for Layer 3.
- Signing-identity governance: who may hold a Site Key and how a publisher proves it. Identity attestations (Section 3.5) let a third party state who runs a site; whether a registry may hold a Site Key on behalf of a site, and how a key entry would say so, is still open.
- Vocabulary governance: how the namespace is stewarded beyond a single person, and how it relates to MX under The Gathering.

## Annex C: Non-goals

- The specification does not rank, score or evaluate content quality; it makes provenance legible.
- It does not prescribe a business model.
- It does not require any commercial registry. Public registries may emerge but are not part of conformance. Attestations (Section 3.5) are optional, and this specification does not say which registries to trust. The reference registry at `did:web:cms-provenance.org:registry` exists to show the format and to test this specification; it has no special standing.

---
name: RFC Proposal
about: Propose a substantive change to the OJCP specification
labels: rfc
---

## RFC: ESCO and ISCO-08 occupation code sets: classify jobs outside the United States

- **Author:** Ligia Adam, ReLoop.me (ZORRI S.R.L.)
- **Status:** Proposed
- **Created:** 2026-12-12
- **Revised:** 2026-12-22 (draft 4)
- **Resolves:** RFC 0009, Open question 2
- **Related:** RFC 0008 (standing mandates), RFC 0009 (occupation codes and binding actions)

## Summary

RFC 0009 lets a job description say what job it is, using a code from just one code set: O\*NET-SOC 2019, the U.S. Department of Labor's taxonomy. Its Open question 2 asks whether ISCO-08 or ESCO should be a second code set for postings outside the United States, and how a consumer chooses between them. This RFC answers that question.

It adds two code sets to core:

1. **ESCO occupations**, the European Commission's multilingual classification, for detailed codes. EU public employment services already exchange job vacancies in it.
2. **ISCO-08 unit groups**, the International Labour Organization's four-digit groups, for a coarser code where the detailed ESCO occupation is uncertain, and for countries that use ISCO-08 directly.

A posting can then carry the same occupation in more than one code set. Each consumer uses the code set it recognizes. Codes are never translated from one code set to another to check a mandate's scope or to authorize an action. Search filtering across code sets is allowed, because it is discovery, not a decision. Hierarchy matching in `search_jobs` is OPTIONAL for providers.

*Example.* Ana, in Lisbon, asks her AI agent to apply to general-care nursing jobs in Portugal and Spain under a standing mandate. A Spanish hospital's posting carries the ESCO occupation "nurse responsible for general care". Ana's mandate scope is written in ESCO, so the provider can check it exactly. A U.S. hospital's posting on the same board carries only an O\*NET-SOC code. It sits outside Ana's ESCO scope, and the agent doesn't guess that the two are the same job.

## Motivation

### O\*NET-SOC alone leaves most of the world unclassified

O\*NET-SOC describes the U.S. labour market. Its titles, groupings and definitions follow U.S. practice, and it is published in English. A provider listing jobs in Romania, Germany or Poland would have to classify local roles into U.S. categories, or omit the field. Under RFC 0009's "no guessing" rule (§1.2.3), it will usually omit it. Those jobs then sit outside occupation filters and outside every standing-mandate occupation scope (RFC 0008). For non-U.S. job seekers, the field becomes effectively empty.

### ESCO is already the EU's code set for job vacancies

- **It's the legal reference.** Article 19 of the EURES Regulation (EU) 2016/589 requires a European classification for the vacancies and job seeker profiles exchanged through the EURES portal, and [Implementing Decision (EU) 2018/1020](https://eur-lex.europa.eu/eli/dec_impl/2018/1020/oj/eng) makes ESCO that classification. Member States adopt it or map their national classifications to it; the [mapping tables](https://esco.ec.europa.eu/en/use-esco/eures-countries-mapping-tables) are published on the ESCO portal.
- **It's multilingual.** ESCO v1.2 has [3,039 occupations in 28 languages](https://esco.ec.europa.eu/en/about-esco/what-esco): the 24 official EU languages plus Icelandic, Norwegian, Ukrainian and Arabic. A posting in Romanian and an agent working in English can refer to the same concept.
- **It's maintained, with a versioning rule that suits exact matching.** ESCO [distinguishes](https://esco.ec.europa.eu/en/about-esco/escopedia/escopedia/esco-versions) major versions, which introduce new concepts and revise existing ones, from minor versions, which bring quality improvements without new content. The current major version is v1.2 (May 2024); its latest minor release, v1.2.1, was published in December 2025. Each concept has a persistent URI.
- **It's open.** Under Commission Decision 2011/833/EU, ESCO can be downloaded, used, reproduced and reused free of charge, for any purpose. The conditions are attribution and marking any modified version as modified.

### ISCO-08 is the shared backbone

ISCO-08 classifies jobs into 436 four-digit unit groups and is the international standard that national classifications map to. ESCO is built on it: [each ESCO occupation is mapped to exactly one ISCO-08 code](https://esco.ec.europa.eu/en/classification/occupation_main), and ESCO adds the more detailed levels below. That gives a coarse code a provider can assign honestly when the detailed occupation is uncertain, and it covers countries that use ISCO-08 directly rather than ESCO.

### A bridge to O\*NET already exists, but only for discovery

The European Commission and the U.S. Department of Labor published an official ESCO to O\*NET crosswalk, built with machine-learning suggestions and human validation. Its matches are typed (exact, narrow, broad, close). It's useful for search and deduplication. It isn't a basis for a scope check, because a "close" or "broad" match isn't the same occupation. This RFC keeps that distinction explicit.

### Example: a role with no detailed code (informative)

ReLoop.me, the author's company, had read 1,259 Revenue Operations job ads from one niche job board by mid-December 2026. Neither ESCO v1.2.1 nor O\*NET-SOC 2019 has a Revenue Operations occupation; a search of either returns only partial neighbours, such as operations manager, business intelligence manager or sales managers. Under RFC 0009's "no guessing" rule these ads stay unclassified, or reach only a coarse ISCO-08 group. New roles are often the ones a job seeker most needs to find, which is why this RFC adds a coarse code set (ISCO-08) next to a detailed one (ESCO), and why Open question 4 asks how roles that no code set covers yet could be handled.

## Proposal

### 1. Code set: ESCO occupations

**Identifier.** `inCodeSet` is the exact string of ESCO's own page for the major version, following RFC 0009's pattern of using the taxonomy authority's own listing for the edition. For ESCO v1.2:

```
https://esco.ec.europa.eu/en/about-esco/escopedia/escopedia/esco-v12
```

The identifier is an opaque string, compared exactly and never dereferenced to make a decision. Other spellings of the same page (another language segment, a trailing slash) are different strings, and a consumer ignores them as unknown code sets.

**Editions.** The identifier names a major version only.

1. **Minor releases are one code set.** Every release of the named major version (v1.2.0, v1.2.1 and later v1.2.x) is the same code set. ESCO's minor releases don't introduce or remove occupations, so an occupation URI valid in one is valid in all of them. If a minor release ever withdrew an occupation, its URI would stay valid as a `codeValue` under this identifier. Minor releases can change relations between concepts, which is why the next two rules fix the release a party reads relations from.
2. **A mandate names its release.** A standing mandate scoped in ESCO carries the ESCO release its scope was approved in, as `taxonomy_release` (§6). Issuer, agent and provider read relations from that release, so coverage doesn't change after the user approves, whatever ESCO publishes later.
3. **Filters use the latest release the provider holds.** For search filters (§5), a provider reads relations from the latest minor release of the named major version it holds. Results can differ slightly between providers; that is acceptable for discovery and never affects a scope.
4. **New major versions.** A new major version gets a new identifier, added by a later RFC, as RFC 0009 does for SOC. A consumer MAY recognize several major versions; each is a separate code set, compared exactly. A standing mandate scoped in one major version doesn't cover postings coded only in another. For twelve months after a new major version is published, a provider MAY carry the same occupation in both ESCO major versions; the two count as one code set for the limit of two code sets per occupation (§3.4). The other limits in §3.4 apply unchanged: three entries and unique codes in each major version, six entries in total.

**Code value.** `codeValue` is the occupation's ESCO concept URI, for example `http://data.europa.eu/esco/occupation/8d3e8aaa-791b-4c75-a465-f3f827028f50` (nurse responsible for general care).

- The URI MUST identify an occupation in the named major version.
- Providers MUST NOT use ESCO's dotted occupation codes (such as `2221.2`) as `codeValue`. They are display aids, not persistent identifiers.
- `name` (OPTIONAL) is the occupation's preferred term in that version, in a language ESCO publishes it in (Open question 3).

```json
"occupationalCategory": [
  {
    "@type": "CategoryCode",
    "codeValue": "http://data.europa.eu/esco/occupation/8d3e8aaa-791b-4c75-a465-f3f827028f50",
    "inCodeSet": "https://esco.ec.europa.eu/en/about-esco/escopedia/escopedia/esco-v12",
    "name": "nurse responsible for general care"
  }
]
```

### 2. Code set: ISCO-08 unit groups

**Identifier.** `inCodeSet` is the string `https://isco.ilo.org/en/isco-08`, the ILO's own address for ISCO-08. As of December 2026 it redirects to the ILO's occupation classification page on ILOSTAT. Like the ESCO identifier, it is opaque, compared exactly and never dereferenced to make a decision, so the redirect changes nothing for a consumer.

**Code value.** `codeValue` is a four-digit ISCO-08 unit group code, such as `2221` (Nursing professionals). Major, sub-major and minor group codes (one to three digits) MUST NOT appear in postings. They are allowed only in filters (§5) and in mandate scopes (§6).

- `name` (OPTIONAL) is the unit group's English title as published by the ILO.
- **Unit groups are ISCO-08's most detailed level.** RFC 0009 declined SOC group codes in postings (its Open question 1). A unit group isn't a group code in that sense: ISCO-08 has nothing finer, so postings still use one level of one list, with one comparison rule.
- **Residual groups.** Unit groups whose ISCO-08 title ends in "not elsewhere classified" (for example `2619`, Legal professionals not elsewhere classified) are residual categories. RFC 0009 §1.2.4 applies to them unchanged.

**When to use it.** A provider that uses ESCO or ISCO-08 SHOULD use ESCO where it can place the posting in one ESCO occupation, and MAY use ISCO-08 where it can place the posting in a unit group but not in one ESCO occupation. RFC 0009 §1.2 applies unchanged: classify the work, not the title; no default, fallback or title-only codes.

**Licensing (at risk).** ISCO-08 is ILO copyright, published in 2012. The author has asked the ILO to confirm that the codes and English titles can be carried in postings and in a CC BY 4.0 specification (Open question 1). Until the answer is recorded here, every ISCO-08 part of this RFC is at risk: §2, the ISCO-08 parts of §3.3, §4.3, §5, §6 and §7, and the fixtures that use ISCO-08. If there is no confirmation by the close of the comment period, those parts move to a separate RFC. The ESCO code set doesn't depend on them and proceeds alone.

### 3. Several code sets on one posting

RFC 0009 allows one to three entries, all for different occupations the requisition hires into, and makes the first entry the primary. This RFC amends RFC 0009 §1.1 as follows. In this section, an *occupation* is one occupation the requisition hires into (RFC 0009 §1.1).

1. **One primary occupation.** For each code set, the first entry in that code set is the posting's primary classification in that code set. The first entry in every code set MUST classify the same occupation: the posting's primary occupation. A code set that can't classify the primary occupation carries no entries. A posting that carries an O\*NET-SOC entry SHOULD list it before entries in other code sets, so that consumers that implement only RFC 0009 still find it as the first entry.
2. **Equivalent codes allowed.** A posting MAY carry the same occupation in more than one code set, for example an ESCO occupation and an O\*NET-SOC code. Each entry MUST be the provider's own classification of the work in that code set, made under RFC 0009 §1.2. It MUST NOT be derived from an entry in another code set through a crosswalk.
3. **The one allowed derivation.** A provider that has classified an occupation into ESCO MAY add the ISCO-08 unit group that ESCO itself assigns to that ESCO occupation, in a minor release of the named major version. That assignment is part of the ESCO classification, not a crosswalk. Such an entry meets RFC 0009 §1.2.4, because ESCO has placed the occupation in that group, and it isn't a lever under RFC 0009 §1.2.6. Where a posting carries both an ESCO entry and an ISCO-08 entry for the same occupation, the ISCO-08 entry MUST be the unit group ESCO assigns in at least one release of the named major version. The ESCO to O\*NET crosswalk, national correspondence tables and every other mapping stay prohibited as a source of entries.
4. **Limit.** At most three occupations per posting, as in RFC 0009, each in at most two code sets: at most three entries in any one code set and at most six entries in total. Because every code set present classifies the primary occupation (rule 1), a posting carries entries in at most two of the code sets defined for OJCP. Within one code set, each `codeValue` appears once. The schema enforces the two entry limits (§7). Which entries describe the same occupation is the provider's assertion; a consumer can check it only between ESCO and ISCO-08 (rule 3).
5. **Same requisition rule.** Within one code set, further entries are still allowed only when the requisition hires into each listed occupation (RFC 0009 §1.1).

### 4. How a consumer chooses

1. A consumer uses the primary entry in a code set it recognizes, and ignores entries in code sets it doesn't recognize. This amends RFC 0009 §1.1, under which a posting whose first entry is in an unrecognized code set is unclassified: under this RFC the consumer looks for the first entry in a code set it recognizes.
2. Where a scope check or an authorization is stated in a code set, such as a standing-mandate scope (RFC 0008), the consumer uses only entries in that same code set.
3. **No translation for decisions.** A consumer MUST NOT translate a code from one code set to another (through the ESCO to O\*NET crosswalk, ESCO's assignment of occupations to ISCO-08 unit groups, or any other mapping) to decide whether a posting falls within a mandate scope, or to authorize an action. A posting with no entry in the scope's code set is unclassified for that scope. An ISCO-08 entry the provider added under §3.3 is the provider's own published classification and counts for ISCO-08 scopes; what this rule forbids is the consumer making that inference itself.
4. **Translation for discovery.** A consumer MAY use a published crosswalk to suggest postings, rank them or deduplicate them, provided it doesn't present a crosswalked match as the posting's own classification. Search filtering (§5) is discovery in this sense, not a decision. An agent MUST NOT treat a posting's presence in filtered results as evidence that it falls within a mandate scope.
5. **`name` is display only.** A consumer MUST NOT use `name` for a decision or on a consent screen. Titles come from the code set itself.

### 5. Filtering in `search_jobs`

`filters.occupational_category` accepts, in addition to RFC 0009's O\*NET-SOC and SOC group codes, the values below. Support for them is OPTIONAL for providers. A provider that doesn't support a value ignores that value; if it supports none of the values in the filter, it ignores the filter (*Schema Extensibility*). Agents check the codes on the results, as RFC 0009 §1.3 already requires.

1. **An ESCO occupation URI.** It matches a job whose ESCO entry, in any ESCO major version the provider recognizes, equals it or is a narrower occupation under it, at any depth, following ESCO's broader/narrower relation between occupations.
2. **An ISCO-08 group code at any level** (`2`, `22`, `222`, `2221`). It matches a job whose ISCO-08 entry falls under it in the ISCO-08 structure, or whose ESCO entry ESCO assigns to a unit group under it. An agent checking such results accepts either kind of entry.
3. **A code-set-qualified value**, `{ "value": "…", "inCodeSet": "…" }`. It matches only entries in the named code set, by that code set's own hierarchy, with no matching across code sets. An agent that wants the strict reading of an ISCO-08 filter uses this form. A qualified value whose `inCodeSet` the provider doesn't recognize is ignored. The qualified form also accepts O\*NET-SOC codes and SOC group codes, with RFC 0009's identifier.

The cross-code-set match in item 2 uses ESCO's own assignment of each occupation to one ISCO-08 unit group, and it is allowed only because filtering is discovery (§4.4). The same assignment never widens a mandate scope (§4.3, §6).

**Telling bare values apart.** A provider tells bare values apart by form: a URI starting `http://data.europa.eu/esco/occupation/` is ESCO, one to four digits is ISCO-08, and the `NN-NNNN(.NN)` pattern is O\*NET-SOC or SOC. A code set added later whose values can't be told apart from these by form MUST be filtered with the qualified form.

### 6. Standing mandates (amendments to RFC 0008)

RFC 0008 was written for O\*NET-SOC only. This RFC amends it in six places. Everything else in RFC 0008 is unchanged.

1. **Credential type (§2, §3.1).** The amended scope vocabulary is published as a new credential type, `https://spec.ojcp.dev/vct/standing-mandate/v2`, with its own Type Metadata and its own schema for the `authorization_details` member, at `https://spec.ojcp.dev/vct/standing-mandate/v2/authorization-details.json`. Issuers pin the metadata by `vct#integrity` as RFC 0008 §2 requires. `v1` stays O\*NET-SOC only, and existing `v1` mandates are unaffected: for them, only the first entry of the whole array counts, as before this RFC.
2. **`taxonomy` row (§2.2).** Replaced by:

| Member | Required | Element | Job covered when |
| --- | --- | --- | --- |
| `taxonomy` | Yes, always disclosed | One code set identifier: O\*NET-SOC 2019 (`https://www.onetcenter.org/taxonomy/2019/list.html`), an ESCO major version (§1) or ISCO-08 (§2). | The provider lists it in `standing.taxonomies`. |

3. **`taxonomy_release` row (§2.2).** New:

| Member | Required | Element | Job covered when |
| --- | --- | --- | --- |
| `taxonomy_release` | Yes, and always disclosed, when `taxonomy` is an ESCO major version. Absent otherwise. | The ESCO release the user approved the scope in, as `vMAJOR.MINOR.PATCH`, compared exactly: `"v1.2.0"` for the first release of v1.2, `"v1.2.1"` for the next. | The provider holds that release and evaluates `job_families` in it. |

   The issuer MUST set `taxonomy_release` to the release it rendered the consent screen from, which SHOULD be the latest one published. The agent doesn't propose it. A provider that doesn't hold the named release rejects the mandate, as RFC 0008 §8 already requires for an unsupported taxonomy; it MUST NOT substitute another release. It also rejects a mandate that names an ESCO major version without `taxonomy_release`, carries `taxonomy_release` with another taxonomy, or hides it behind a digest. A credential reissued without the user (RFC 0008 §7.3) keeps the same value.

4. **`job_families` row (§2.2).** Replaced by:

| Member | Required | Element | Job covered when |
| --- | --- | --- | --- |
| `job_families` | Yes | A code at any level in the code set named by `taxonomy`. O\*NET-SOC 2019: major group `15-0000` down to occupation `15-2051.00`. ESCO: an occupation URI in the named major version. ISCO-08: a group code of one to four digits. | The job's primary entry in the code set named by `taxonomy` (the first entry whose `inCodeSet` equals `taxonomy`, RFC 0016 §3.1) equals a disclosed code or lies beneath it in that code set's own hierarchy. O\*NET-SOC: the 2018 SOC structure published with the taxonomy; hierarchy, not string prefix, so broad occupation `29-1210` contains `29-1221` to `29-1229`. ESCO: the broader/narrower relation between occupations, at any depth, in the release named by `taxonomy_release`. ISCO-08: the ISCO-08 structure. A job is never covered through a mapping between code sets, including ESCO's assignment of occupations to ISCO-08 unit groups. A residual code (an O\*NET title ending in "All Other", an ISCO-08 title ending in "not elsewhere classified") matches only when disclosed exactly. A job without a matchable code in that code set is not covered. |

5. **Consent screen (§3.3).** "The job families as O\*NET titles" becomes "the job families as titles in the code set named by `taxonomy`, in the user's language where the code set publishes it, read from the issuer's pinned copy of that code set and never from a posting's `name`". For ESCO, the pinned copy is the release named by `taxonomy_release`.
6. **Manifest (§9).** `standing.taxonomies` lists every code set identifier the provider admits, and `standing.vct_values` lists `v2` where the provider admits the new code sets. A provider that doesn't list a code set rejects mandates in it, as RFC 0008 §8 already requires ("The version and taxonomy are supported"). A provider that lists an ESCO major version also lists the releases of it that it holds, in a new member `standing.taxonomy_releases` (for example `["v1.2.0", "v1.2.1"]`), so that an agent can tell in advance whether a mandate will be accepted. One mandate names one code set; a user who wants scopes in two code sets holds two mandates.

### 7. Schemas and examples

These replace the `occupationalCategory`, `CategoryCode` and `occupational_category` definitions in RFC 0009 §4.

```json
// schemas/job-posting.json — properties (search-jobs.json jobs[].properties identical)
"occupationalCategory": {
  "description": "Occupation of the role. Array form: one to six CategoryCode entries, at most three per code set; the first entry in each code set classifies the posting's primary occupation. Absent means unclassified; providers MUST NOT guess. The string form is schema.org's literal: display only, never a classification. See spec § JobPosting.",
  "oneOf": [
    {
      "type": "array",
      "items": { "$ref": "#/$defs/CategoryCode" },
      "minItems": 1,
      "maxItems": 6,
      "uniqueItems": true,
      "allOf": [
        { "contains": { "properties": { "inCodeSet": { "const": "https://www.onetcenter.org/taxonomy/2019/list.html" } } }, "minContains": 0, "maxContains": 3 },
        { "contains": { "properties": { "inCodeSet": { "const": "https://esco.ec.europa.eu/en/about-esco/escopedia/escopedia/esco-v12" } } }, "minContains": 0, "maxContains": 3 },
        { "contains": { "properties": { "inCodeSet": { "const": "https://isco.ilo.org/en/isco-08" } } }, "minContains": 0, "maxContains": 3 }
      ]
    },
    { "type": "string" }
  ]
}

// $defs/CategoryCode
"CategoryCode": {
  "type": "object",
  "required": ["@type", "codeValue", "inCodeSet"],
  "properties": {
    "@type": { "type": "string", "const": "CategoryCode" },
    "codeValue": { "type": "string", "description": "A code listed in the code set: an O*NET-SOC 2019 code (29-1141.00), an ESCO occupation URI, or a four-digit ISCO-08 unit group code (2221)." },
    "inCodeSet": { "type": "string", "format": "uri", "description": "Code set and edition, an opaque string compared exactly. O*NET-SOC 2019: https://www.onetcenter.org/taxonomy/2019/list.html. ESCO v1.2: https://esco.ec.europa.eu/en/about-esco/escopedia/escopedia/esco-v12. ISCO-08: https://isco.ilo.org/en/isco-08. Ignore entries from unrecognized code sets." },
    "name": { "type": "string", "description": "The code's title, for display only." }
  },
  "allOf": [
    { "if": { "properties": { "inCodeSet": { "const": "https://www.onetcenter.org/taxonomy/2019/list.html" } } },
      "then": { "properties": { "codeValue": { "pattern": "^\\d{2}-\\d{4}\\.\\d{2}$" } } } },
    { "if": { "properties": { "inCodeSet": { "const": "https://esco.ec.europa.eu/en/about-esco/escopedia/escopedia/esco-v12" } } },
      "then": { "properties": { "codeValue": { "pattern": "^http://data\\.europa\\.eu/esco/occupation/[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$" } } } },
    { "if": { "properties": { "inCodeSet": { "const": "https://isco.ilo.org/en/isco-08" } } },
      "then": { "properties": { "codeValue": { "pattern": "^\\d{4}$" } } } }
  ]
}

// schemas/tools/search-jobs-input.json — filters.properties
"occupational_category": {
  "type": "array",
  "items": {
    "oneOf": [
      { "type": "string", "pattern": "^\\d{2}-\\d{4}(\\.\\d{2})?$" },
      { "type": "string", "pattern": "^http://data\\.europa\\.eu/esco/occupation/[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$" },
      { "type": "string", "pattern": "^\\d{1,4}$" },
      {
        "type": "object",
        "required": ["value", "inCodeSet"],
        "additionalProperties": false,
        "properties": {
          "value": { "type": "string", "minLength": 1 },
          "inCodeSet": { "type": "string", "minLength": 1 }
        }
      }
    ]
  },
  "description": "O*NET-SOC 2019 or 2018 SOC group codes, ESCO occupation URIs, ISCO-08 group codes (1 to 4 digits), or code-set-qualified values. Returns jobs with a code equal to or under one of them; a bare ISCO-08 value also returns jobs whose ESCO entry ESCO assigns under it. Support beyond O*NET-SOC is OPTIONAL; check the codes on the results."
}
```

The schema enforces the per-code-set patterns and entry limits. The conformance suite checks three rules it can't express: a posting uses at most two code sets (§3.4), an ISCO-08 entry matches ESCO's assignment (§3.3), and a `codeValue` appears once per code set even when `name` differs (§3.4). The schema checks the form of a code, not whether the code set lists it. Group codes in a posting's ISCO-08 entry fail the four-digit pattern.

- `examples/job-posting.json`: add a posting carrying an ESCO entry and the ISCO-08 unit group ESCO assigns to it (§3.3), and a posting carrying an O\*NET-SOC entry and an ESCO entry for the same occupation.
- `examples/responses/search-response.json`: add a job with only an ISCO-08 entry.

## Security and privacy considerations

- **Scope widening through crosswalks.** If agents could treat a "close" crosswalk match as a scope match, a mandate for one occupation could authorize applications to another. §4.3 forbids this, for ESCO's own ISCO-08 assignment as much as for the ESCO to O\*NET crosswalk. Filters are different: a bare ISCO-08 filter returns ESCO-only postings by design, and §4.4 forbids an agent from treating a filter match as scope coverage.
- **Scope widening through ESCO releases.** A minor ESCO release can change relations between concepts, and so what lies beneath a disclosed occupation. `taxonomy_release` (§6) fixes the release at the one the user approved, so a mandate never comes to cover an occupation because ESCO moved it later, and a provider can't pick the release that gives the widest coverage. Filters read the latest release; that affects only discovery.
- **Several primaries.** If each code set could name a different primary occupation, one posting could reach mandates for three occupations. §3.1 requires every code set's first entry to classify the same occupation, and §3.3 ties an ISCO-08 entry to ESCO's assignment, so RFC 0009's primary-only rule holds across code sets. Between O\*NET-SOC and the other code sets a consumer can't verify this; the rule binds the provider, and where a posting is signed (RFC 0012) a violation is attributable.
- **Code set shopping.** A provider might add an entry in a second code set to reach agents or mandates it wouldn't otherwise reach. RFC 0009 §1.2.6 ("never as a lever") applies to every code set, and §3.2 requires each entry to be the provider's own classification. The one allowed derivation (§3.3) adds only the unit group the ESCO occupation already belongs to.
- **Crosswalks passed off as classification.** A provider could map codes through a crosswalk and publish the result as its own classification, and no consumer can tell. That is a violation of §3.2, but it can't be detected from the posting alone. Disclosing how each code was assigned would make it visible; that is RFC 0009's Open question 4, carried here as Open question 5.
- **Entry limit.** RFC 0009 counts "at most three codes" among its protections against classification being used as a lever. §3.4 keeps the limit of three occupations and caps a posting at six entries.
- **Fingerprint.** `taxonomy` is always disclosed. In `v1` it has one value and says nothing about the user; in `v2` it has several, and `taxonomy_release` adds one more value for ESCO. Both can hint at a user's region or at when the user approved. They name a code set and its release, never an occupation. They add to the always-disclosed claims RFC 0008 lists under "Remaining fingerprint".
- No candidate data is involved in postings or filters.

## Affected areas

- Core spec (`spec/ojcp.bs`): the `occupationalCategory` section added by RFC 0009 gains the two code sets and §3 to §5, and RFC 0009 §1.1 is amended as in §3 and §4.1. Hierarchy matching in `search_jobs` (§5) is OPTIONAL for providers.
- Mandates extension (`spec/ojcp-mandates.bs`): RFC 0008 is amended as in §6, with a new credential type `standing-mandate/v2`, its Type Metadata and its `authorization_details` schema.
- Schemas: as in §7.
- Conformance suite, so that the rules can be tested rather than read. Mandate cases extend RFC 0008's `standing_scope` class. Unless stated, the party under test is a provider evaluating a standing-mandate scope, or validating a posting.
  1. a posting with only an ESCO entry, matched against an O\*NET-SOC scope that discloses the code the ESCO to O\*NET crosswalk gives for it (not covered: no translation);
  2. an ESCO dotted code used as `codeValue` (posting fails the schema);
  3. an ISCO-08 minor group in a posting (posting fails the schema);
  4. seven entries on one posting, or four in one of the code sets defined here (posting fails the schema);
  5. a posting with O\*NET-SOC and ESCO entries for one occupation, matched against a `v2` scope in each code set that discloses the occupation (covered in each);
  6. an ESCO entry for an occupation directly beneath a disclosed ESCO occupation in v1.2.1 but not in v1.2.0, matched against a mandate with `taxonomy_release` `v1.2.1` (covered) and against one with the earlier release (not covered);
  7. an entry in an unknown code set, an ESCO entry whose identifier names a major version the consumer doesn't recognize, or an ESCO identifier with another language segment (ignored, never an error);
  8. a posting with an ESCO entry and the ISCO-08 unit group ESCO assigns to it, matched against an ISCO-08 scope disclosing that unit group (covered: the provider published that entry);
  9. a posting with only an ESCO entry, matched against an ISCO-08 scope (not covered: unclassified for that mandate);
  10. the same posting, at a provider that supports §5, matched by a bare ISCO-08 filter (returned: discovery) and by a qualified ISCO-08 filter (not returned);
  11. a posting whose primary ISCO-08 entry is not a unit group ESCO assigns to its primary ESCO entry in any release of the named major version (posting fails §3);
  12. a standing mandate scoped in ESCO meeting a posting with only an ISCO-08 entry (not covered: unclassified for that mandate);
  13. a residual ISCO-08 unit group under a minor group disclosed in a mandate scope (not covered unless the unit group is disclosed exactly);
  14. an ESCO mandate without `taxonomy_release`, or naming a release the provider doesn't hold, or an O\*NET-SOC mandate that carries `taxonomy_release` (rejected);
  15. a posting whose first entry is ESCO and second is O\*NET-SOC, matched against a `v1` mandate (not covered) and against a `v2` mandate scoped in O\*NET-SOC (covered);
  16. a posting with entries in three code sets (posting fails §3.4).

## Alternatives considered

- **ISCO-08 only.** Simpler, and global. Rejected as the only addition: 436 unit groups are too coarse for many searches and mandates ("nursing professionals" covers specialist nurses and advanced practitioners), and ISCO-08 titles aren't published in all EU languages by the ILO.
- **ESCO only.** Rejected: countries outside the EU that use ISCO-08 directly would gain nothing, and providers would lose an honest coarse code.
- **Minor release in the identifier** (`…#v1.2.1`, draft 1). Rejected. Consumers compare `inCodeSet` exactly, so every minor release would leave postings and mandates on the previous string unmatched, although no occupation was added or removed.
- **ESCO's concept-scheme URI with a version fragment** (`http://data.europa.eu/esco/concept-scheme/occupations#v1.2`). Rejected in favour of ESCO's own page for the version: OJCP shouldn't mint identifiers in another authority's namespace, and RFC 0009 already uses the authority's own page.
- **ESCO release taken from the mandate's `nbf`**, with no new member. Rejected: `nbf` is the first day of a calendar month (RFC 0008 §2.7) and can fall after the user approved. A release published in between would apply without the user having seen it.
- **Exact ESCO occupations only in mandate scopes.** Simpler, and immune to hierarchy changes. Rejected: a user approving "nurse responsible for general care" expects its narrower specialisations to be covered, as RFC 0008 already allows for O\*NET-SOC. Naming the release in the mandate gives the same stability.
- **Three entries in total** (RFC 0009 unchanged). Rejected: a posting couldn't carry three occupations in two code sets. **Three per code set across three code sets** (draft 1) was rejected too: up to nine entries weakens RFC 0009's limit.
- **National classifications** (such as COR in Romania, KldB in Germany). Rejected for now. There are dozens, and EURES already maps them to ESCO.

## Breaking changes

- None for providers that publish only O\*NET-SOC entries, and none for existing `v1` mandates over those postings.
- **Order of entries.** A consumer that implements only RFC 0009, and any provider evaluating a `v1` mandate, reads the first entry of the whole array. A posting whose first entry is not O\*NET-SOC is unclassified for them, even if an O\*NET-SOC entry follows. That fails closed. §3.1 asks providers to list the O\*NET-SOC entry first.
- Consumers that assumed a single entry is always O\*NET-SOC must check `inCodeSet`, as RFC 0009 already requires.
- Consumers built on RFC 0009 that read every further entry as another occupation the requisition hires into will over-count when a posting carries the same occupation in two code sets. They must count occupations within one code set.
- RFC 0009's limit of three entries becomes three occupations and six entries, at most three per code set. Validators pinned to `maxItems: 3` reject postings with more than three entries.
- `filters.occupational_category` items widen from one string pattern to the forms in §7. A provider that validates requests against the RFC 0009 schema rejects such a request instead of ignoring the value; agents fall back to RFC 0009 values and check the codes on the results.
- RFC 0008's scope check reads "the primary entry in the scope's code set" rather than "the first entry", for `v2` mandates. For postings with only O\*NET-SOC entries the result is the same.

## Open questions

1. **ISCO-08 licensing.** The author has asked the ILO's rights and permissions office to confirm that four-digit codes and English titles can be carried in postings and in a CC BY 4.0 specification, and whether ILOSTAT's ISCO-08 structure file falls under the ILO's open licence for datasets. The answer will be recorded here; §2 says what happens without one.
2. **ISCO-08 revision.** The ILO is revising ISCO-08. A later RFC would add the new edition as a separate identifier, as RFC 0009 does for SOC.
3. **Language of `name`.** Should `name` be in the posting's language, in English, or both (`name` plus an OPTIONAL `alternateName`)? §1 allows any language ESCO publishes until this is answered.
4. **Occupations that no code set has yet.** Some roles, such as Revenue Operations, have no ESCO or O\*NET-SOC occupation. Should OJCP describe how any provider may publish an extension code set for them: its own `inCodeSet`, which consumers already ignore unless they recognize it, with a stable URI and a public definition for every code? Under this RFC such entries would follow RFC 0009 §1.2 (no default or fallback codes), count toward the limits in §3.4, and never count for a mandate scope written in another code set (§4.3). This RFC doesn't depend on the answer.
5. **How a code was assigned.** RFC 0009's Open question 4 asks whether providers should disclose how a code was assigned (employer, mapping, automated coder). For ESCO and ISCO-08, where automated coding is common, the answer would also make crosswalked entries visible (see Security). A later RFC could answer it for every code set at once.

## Interests

ReLoop.me, operated by ZORRI S.R.L., the author's company, reads job ads in several EU countries and uses ESCO in its products. Its Role Quick Check is listed in ADOPTERS.md as Evaluating. Since 22 December 2026 it returns ISCO-08 codes in the shape proposed here, for a short list of job titles a person has reviewed, and gives the reason when it returns no code. ESCO codes on postings would make that kind of reading easier. The example in the Motivation comes from ReLoop.me's reads. The author's company also publishes free tools (Apache-2.0) that apply or test these rules; they are not part of this proposal, and the RFC doesn't depend on them. The author doesn't hold a steering committee seat. The author invites co-sponsors, particularly from EU job boards, public employment services and candidate-side seats.

## Revision history

- **Draft 4 (2026-12-22).** Changes after further internal review: RFC 0008 amended in full (new credential type `standing-mandate/v2`, `taxonomy`, `taxonomy_release` and `job_families` rows, consent screen, manifest), not only `job_families`; the ESCO release of a mandate named in the mandate itself (§1, §6); one primary occupation across code sets, and an ISCO-08 entry must match ESCO's assignment (§3.1, §3.3); O\*NET-SOC entries listed first for RFC 0009 consumers (§3.1); twelve-month overlap between ESCO major versions; ISCO-08 parts marked at risk until the ILO answers; schema enforces per-code-set patterns and entry limits; `name` display only; filter results are not scope; Summary aligned with §4; amendments to RFC 0009 §1.1 stated; fixtures revised; fingerprint note added; the informative evidence reduced to one example; Open question 4 made generic.
- **Draft 3 (2026-12-17, not published).** Informative evidence section and Open questions 4 and 5 added.
- **Draft 2 (2026-12-17, not published).** Changes after review by @fraywing: core placement for the two identifiers, with §5 hierarchy matching OPTIONAL; ESCO identifier names the major version, using ESCO's own version page, with minor releases as one code set (closes draft 1 Open questions 1, 2 and 6); §4.2 limited to scope checks and authorizations, and filtering stated as discovery; the "under" relation named per code set; ESCO's own ISCO-08 assignment allowed as the one derivation (§3.3); code-set-qualified filter values; entry limit of three occupations and six entries; ISCO-08 residual groups; RFC 0008 `job_families` row written out in full (§6); fixtures extended to match.
- **Draft 1 (2026-12-12).** Initial proposal.

## For maintainers: comment period and resolution

Per CONTRIBUTING.md: open for community review for 30 days from the date the pull request is opened, then resolved by the steering committee.

<!-- RFC 0016 draft 4, 2026-12-22 -->

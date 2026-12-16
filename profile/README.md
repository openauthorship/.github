## Open Authorship Initiative

An open format for writing certificates and the tools to check them offline.

Journal editors can check whether a manuscript matches a signed export receipt. Authors can share the receipt without handing over their drafts.

| Repository | What it is | License |
| --- | --- | --- |
| [provenance-spec](https://github.com/openauthorship/provenance-spec) | Open Writing Provenance Protocol: specification, JSON Schemas, test vectors and conformance cases | CC BY 4.0, check scripts Apache-2.0 |
| [verify](https://github.com/openauthorship/verify) | Node.js library and CLI for offline verification | Apache-2.0 |
| [verify-python](https://github.com/openauthorship/verify-python) | Python implementation of the same checks | Apache-2.0 |

**Try it:** the [interactive example](https://openauthorship.org/) compares two synthetic files with one receipt. The [editorial exercise](https://github.com/openauthorship/provenance-spec/releases/download/v1.1.0/editorial-exercise.zip) contains the complete files.

**What a match leaves open:** a valid check cannot establish who wrote the work, whether AI was used or whether the research is sound. An offline reader cannot learn whether a certificate was revoked later.

**Governance:** [Writence](https://writence.com) started and maintains the initiative. We build Diglot and Copyeditor and have a commercial interest in adoption. This is an issuer-led proposal. It has no independent governing board yet. Propose changes in [provenance-spec issues](https://github.com/openauthorship/provenance-spec/issues). Use synthetic records only.

**Security:** see the [security policy](https://github.com/openauthorship/.github/blob/main/SECURITY.md).

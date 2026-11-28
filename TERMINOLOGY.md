# Terminology

| Term | Meaning |
|---|---|
| Evidence | Inspectable artifact offered in support of a claim; relevance is a separate question. |
| Citation / reference | Locator and quoted content tied to a source/version; in Lite, path, inclusive lines and exact text at the selected commit. |
| Source / version | Identified artifact and immutable revision; Lite uses a full lowercase SHA-1 commit. |
| Verification | Checking a stated property by a stated method against a stated reference; specify scope. |
| Semantic sufficiency | Whether evidence justifies the specific conclusion given assumptions and missing evidence. |
| Silent false-accept | In fa-patchward, an applicable shipped patch treated as done but unresolved by the benchmark reference-test proxy. Rate is wrong shipped divided by correct plus wrong shipped; abstains and apply failures are separate. Historical studies retain their own denominators. |
| Trust | Bounded, justified confidence for a specified decision. |
| Control | Policy and authority governing delivery decisions. |
| Research | Documented investigation with question, method, observations and limitations. |
| Conformance | Agreement with finite declared requirements or expected outcomes on specified cases. |
| Benchmark | Defined task population and evaluation protocol with a declared outcome measure; reference tests provide a benchmark-specific proxy, not universal ground truth. |

## Status vocabulary
OBSERVED: recorded in an identified source, not necessarily independently reproduced. VERIFIED: a specified check actually executed on a stated input in a stated environment; identify who checked and limits. PROPOSED: option awaiting decision. PLANNED: direction subject to unmet gates. PRIVATE: access/distribution classification, not a quality judgment.

A reference match is not semantic sufficiency or approval. Historical capitalized Verified, Needs review and Blocked are study-specific decision labels, not Lite receipt statuses. In Lite, NO_REFERENCES is not success, and a match does not establish sufficient references; see [Boundaries](BOUNDARIES.md).

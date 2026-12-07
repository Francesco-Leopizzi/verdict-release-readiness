# Portfolio preparation notes

This copy retains the original application layout and core algorithms. It is for local review, not cleared for public distribution.

## Withheld material

- Original GitHub Actions workflows and external-repository setup script.
- Company VDD template and all APCS-style bundles (including scenarios whose provenance needs confirmation).
- Original release bundle, infrastructure guide, integration draft, worklog and report excerpt.
- Full final presentation, which contains team photographs, repository references, a QR code and a company document preview.

The live-monitoring image is slide 15 of the supplied presentation; its redistribution also needs confirmation. It depicts demonstration scenarios, not measured industrial benchmarks.

## Configuration changes

- Frontend subject repository is configurable via VITE_SUBJECT_REPO; default is an illustrative placeholder.
- Original repository-specific examples replaced with placeholders; LLM client referer updated to proposed portfolio URL.
- Self-merge bypass defaults to false. Helm uses a local example image, no default subject repository, ClusterIP and disabled polling. These are illustrative values, not a working deployment.
- Added empty environment templates. No credentials should be supplied until an isolated, authorized test environment exists.
- Existing synthetic log fixtures are retained; other logs are ignored.

## Limitations

The DOCX VDD exporter needs the withheld template; its original missing-template path returns None. Some tests and scripts refer to excluded APCS data or original workflows. Technical documents and code can still contain references to the original challenge; these are not proof of permission to redistribute. No license was provided. The source code, fixtures, and image require authorization before publishing.

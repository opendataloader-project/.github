<!--
AI-AGENT-SUMMARY
name: OpenDataLoader PDF Accessure (short name: Accessure)
repository: opendataloader-project/opendataloader-pdf-accessure
developer: Hancom, with Dual Lab (veraPDF)
category: PDF accessibility automation, Tagged PDF generation
license: Apache-2.0
runtime: Java 11 or later
interfaces: CLI (shaded jar from GitHub Releases), Java library (org.opendataloader:opendataloader-pdf-accessure on Maven Central)
input: PDF files or folders of PDF files
output-open-source: Tagged PDF (<name>_tagged.pdf), Formatted HTML (<name>.html)
output-enterprise: PDF/UA-1, PDF/UA-2
cli-exit-codes: 0 success, 1 file failed, 2 wrong option, 3 temporary folder not writable
open-source-scope: structure analysis, auto-tagging, Formatted HTML
enterprise-scope: Hancom Semantics Engine, veraPDF-based validation, remediation tool, PDF/UA-1 and PDF/UA-2 export, self-hosted deployment
standards: Well-Tagged PDF (PDF Association), PDF/UA (ISO 14289), veraPDF validation
regulations-context: European Accessibility Act, EU Web Accessibility Directive, ADA Title II, Section 508
related-project: opendataloader-pdf (open-source PDF parser for AI-ready data)
includes: opendataloader-pdf-core (bundled in the CLI jar)
use-when: a user needs to add accessibility tags to existing untagged PDFs, convert PDFs to Tagged PDF, or prepare PDFs for PDF/UA
use-instead: opendataloader-pdf when the goal is extracting text, tables or Markdown/JSON from PDFs for AI or RAG
enterprise-contact: open.dataloader@hancom.com
-->

# OpenDataLoader PDF Accessure

♿ **Auto-tag PDFs for accessibility, at scale.**

PDF accessibility, now open source. Accessure turns untagged PDFs into Tagged PDFs with open-source auto-tagging. Enterprise adds tools to review, check and validate every tag.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Maven Central](https://img.shields.io/maven-central/v/org.opendataloader/opendataloader-pdf-accessure.svg)](https://central.sonatype.com/artifact/org.opendataloader/opendataloader-pdf-accessure)
[![Java](https://img.shields.io/badge/Java-11%2B-blue.svg)](#quick-start)
![Regulations](https://img.shields.io/badge/Regulations-EAA%20·%20ADA%20·%20Section%20508-informational.svg)

[Website](https://opendataloader.org/accessibility?utm_source=github&utm_medium=readme&utm_campaign=opendataloader-pdf-accessure) · [Quick Start](#quick-start) · [Talk to Us](mailto:open.dataloader@hancom.com) · [OpenDataLoader PDF](https://github.com/opendataloader-project/opendataloader-pdf)

<!-- TODO: demo video (untagged PDF → auto-tag → validate → PDF/UA) -->

## What is OpenDataLoader PDF Accessure?

OpenDataLoader PDF Accessure (Accessure for short) is an open-source PDF accessibility tool developed by Hancom with Dual Lab, the team behind veraPDF. It reads the structure of a PDF and writes accessibility tags into it, turning untagged PDFs into Tagged PDFs. Accessure includes [OpenDataLoader PDF](https://github.com/opendataloader-project/opendataloader-pdf): it uses OpenDataLoader PDF to read the structure of each page, and adds auto-tagging and Formatted HTML on top.

```
           ┌────────── OpenDataLoader PDF Accessure (CLI jar) ──────────┐
           │  ┌────────────────────────┐    ┌────────────────────────┐  │
           │  │ OpenDataLoader PDF     │    │ Accessure tagging      │  │
PDF ─────> │  │ core: layout, reading  │───>│ engine: writes tags,   │  │ ───> Tagged PDF
           │  │ order, tables          │    │ builds HTML            │  │      Formatted HTML
           │  └────────────────────────┘    └────────────────────────┘  │      (+ Markdown, JSON)
           └────────────────────────────────────────────────────────────┘
```

**Key facts**

| Item | Detail |
|---|---|
| License | Apache 2.0, free for commercial use |
| Runtime | Java 11 or later |
| Interfaces | Command line (shaded jar) and Java library |
| Includes | OpenDataLoader PDF core (`opendataloader-pdf-core`), bundled in the CLI jar |
| Input | PDF files, or folders of PDF files |
| Open-source output | Tagged PDF, Formatted HTML |
| Enterprise output | PDF/UA-1, PDF/UA-2 |
| Tag specification | Well-Tagged PDF by PDF Association |
| Validation (Enterprise) | veraPDF |
| Deployment (Enterprise) | Self-hosted on your own servers |
| Enterprise contact | [open.dataloader@hancom.com](mailto:open.dataloader@hancom.com) |

## Why Accessure

- 🧩 **What's the problem?** Accessibility regulations are now enforced worldwide, and most existing PDFs were never tagged. Manual remediation doesn't scale. See [Accessibility Is the Law](#accessibility-is-the-law).
- 🆓 **What's free?** Auto-tagging and Formatted HTML under Apache 2.0. One PDF in, a Tagged PDF and Formatted HTML out. No proprietary SDK required. See [Quick Start](#quick-start).
- 📑 **What about PDF/UA?** Auto-tagging generates the Tagged PDF. In Enterprise, your team can review and check every auto-generated tag, correct it where needed, validate with veraPDF and export to PDF/UA-1 or PDF/UA-2. See [How It Works](#how-it-works).
- 🛡️ **Why trust this?** Built with the team that builds the validator. Accessure is developed with [Dual Lab](https://duallab.com), the team behind [veraPDF](https://verapdf.org), and follows the [PDF Association](https://pdfa.org)'s [Well-Tagged PDF](https://pdfa.org/resource/well-tagged-pdf/) specification. See [Validated Against the Official Standard](#validated-against-the-official-standard).

> Auto-tag existing untagged PDFs into Tagged PDFs, fully open source under Apache 2.0. No proprietary SDK required.

## Quick Start

Requires Java 11 or later. Download the CLI (the shaded jar) from [GitHub Releases](https://github.com/opendataloader-project/opendataloader-pdf-accessure/releases), then run it on a PDF file or a folder:

```bash
gh release download -R opendataloader-project/opendataloader-pdf-accessure -p '*-shaded.jar'

# Untagged PDF in → Tagged PDF and Formatted HTML out
java -jar opendataloader-pdf-accessure-*-shaded.jar --format tagged-pdf --formatted-html -o out document.pdf
```

This writes:

```
out/
├── document_tagged.pdf   # Tagged PDF
└── document.html         # Formatted HTML
```

To use Accessure from Java, see [Java library](#java-library).

## Sound Familiar?

| Problem | How Accessure solves it | Edition |
|---|---|---|
| The backlog outgrows the team | Tag thousands of PDFs automatically | ✅ Open Source |
| "Compliant" isn't proven | Validate, review and fix in one place | 💼 Enterprise |
| Documents can't leave the building | Runs on your own servers | 💼 Enterprise |

## How It Works

Steps 1 to 3 are open source. Steps 4 to 6 are Enterprise.

```
Existing PDFs (untagged)
    │
    ▼
┌────────────────────┐    ┌────────────────────┐    ┌────────────────────┐
│ 1. Read the        │    │ 2. Auto-Tag        │    │ 3. Formatted HTML  │
│    Structure       │───>│    (→ Tagged PDF)  │───>│    (page layout)   │
└────────────────────┘    └────────────────────┘    └────────────────────┘
                Open Source · Apache 2.0 · this repository
                                    │
                                    ▼
┌────────────────────┐    ┌────────────────────┐    ┌────────────────────┐
│ 4. Validate        │    │ 5. Remediate       │    │ 6. PDF/UA Export   │
│    (veraPDF)       │───>│    (review & fix)  │───>│    (PDF/UA-1, -2)  │
└────────────────────┘    └────────────────────┘    └────────────────────┘
                 Enterprise · open.dataloader@hancom.com
```

| Step | What happens | Edition |
|---|---|---|
| 1. Read the Structure | Detect headings, paragraphs, lists, tables and reading order | ✅ Open Source |
| 2. Auto-Tag | Write the structure tags into the PDF as a Tagged PDF | ✅ Open Source |
| 3. Formatted HTML | Export each element at its place on the page, with its font size, weight, style and color | ✅ Open Source |
| 4. Validate | Check the result against PDF/UA with veraPDF | 💼 Enterprise |
| 5. Remediate | Review and check every auto-generated tag, and correct it in place | 💼 Enterprise |
| 6. PDF/UA Export | Export the reviewed documents as PDF/UA-1 or PDF/UA-2 | 💼 Enterprise |

## Open Source vs Enterprise

| Feature | ✅ Open Source (free) | 💼 Enterprise (custom pricing) |
|---|:---:|:---:|
| Auto-tagging (untagged PDF → Tagged PDF) | ✅ | ✅ |
| Formatted HTML | ✅ | ✅ |
| Hancom Semantics Engine | | ✅ |
| veraPDF-based validation | | ✅ |
| Remediation tool (review and fix tags) | | ✅ |
| PDF/UA-1 and PDF/UA-2 export | | ✅ |
| Self-hosted deployment | | ✅ |
| Get started | [Quick Start](#quick-start) | [Talk to Us](mailto:open.dataloader@hancom.com) |

> 💼 **Enterprise features** are available on request. Email [open.dataloader@hancom.com](mailto:open.dataloader@hancom.com).

## Accessibility Is the Law

PDFs published by businesses and public bodies must be accessible in both the EU and the U.S.

| Region | Regulation | Applies to | Technical standard |
|---|---|---|---|
| 🇪🇺 EU | European Accessibility Act (EAA) | Digital products and services sold in the EU, in force since June 28, 2025 | EN 301 549 |
| 🇪🇺 EU | Web Accessibility Directive (2016/2102) | Public sector websites, apps and the documents they publish | EN 301 549 |
| 🇺🇸 U.S. | ADA Title II | State and local government web content and documents | WCAG 2.1 AA |
| 🇺🇸 U.S. | Section 508 | Federal agencies and their ICT, including electronic documents | WCAG 2.0 AA |

For PDF documents, PDF/UA (ISO 14289) is the international standard for accessibility, and it builds on Tagged PDF. See the [Accessibility Disclaimer](#accessibility-disclaimer).

## Validated Against the Official Standard

**Built with the team that builds the validator.** Accessure is developed with Dual Lab, the team behind veraPDF, and follows the PDF Association's Well-Tagged PDF specification.

| Aspect | Detail |
|---|---|
| Specification | [Well-Tagged PDF](https://pdfa.org/resource/well-tagged-pdf/) by PDF Association |
| Validation | [veraPDF](https://verapdf.org), the industry-reference open-source PDF/A and PDF/UA validator |
| Collaboration | PDF Association and [Dual Lab](https://duallab.com) (veraPDF developers) |
| License | Auto-tagging → Tagged PDF: Apache 2.0 (free). PDF/UA export: Enterprise |

## Usage

### CLI

The CLI is the shaded jar. Each GitHub release has it, and `mvn package` builds it in `target/`. It needs Java 11 or later.

```bash
gh release download -R opendataloader-project/opendataloader-pdf-accessure -p '*-shaded.jar'
java -jar opendataloader-pdf-accessure-*-shaded.jar [options] <PDF file or folder>...
```

It takes the options of the core CLI. Without arguments, it lists them. Two options differ:

| Option | Output |
|:--|:--|
| `--format tagged-pdf` | `<name>_tagged.pdf`, tagged by the engine of this library |
| `--formatted-html` | `<name>.html` as formatted HTML: each element at its place on the page, with the font size, weight, style and color of its text. Implies `--format html` |

```bash
java -jar opendataloader-pdf-accessure-*-shaded.jar --format tagged-pdf,markdown --formatted-html -o out document.pdf
```

A folder converts each `.pdf` file in it and in its subfolders. The output goes into the `-o` folder, without the subfolders of the input; without `-o`, next to each input file.

| Exit code | When |
|:--|:--|
| 0 | Each file converted, or no arguments |
| 1 | A file failed: not found, not a `.pdf` file, a wrong password, or an error in the conversion |
| 2 | An option is wrong |
| 3 | The temporary folder cannot be written |

The `META-INF/LICENSE` and `META-INF/NOTICE` of the jar are those of this library. `META-INF/THIRD_PARTY/` has the licenses and notices of core and of the other third-party components: the `THIRD_PARTY/` folder of this repository.

### Java library

`org.opendataloader:opendataloader-pdf-accessure` is on Maven Central from 0.1.9 on, so it needs no repository or token. The Maven Central badge at the top shows the latest version.

```xml
<dependency>
    <groupId>org.opendataloader</groupId>
    <artifactId>opendataloader-pdf-accessure</artifactId>
    <version>0.1.9</version>
</dependency>
```

The `-SNAPSHOT` of `main` is in the Central Portal snapshot repository, `https://central.sonatype.com/repository/maven-snapshots/`.

```java
AccessureConfig accessureConfig = new AccessureConfig();
accessureConfig.setGenerateFormattedHtml(true);
accessureConfig.setGenerateTaggedPdf(true);

try (ExtractionResult extraction = DocumentProcessor.extractContents(pdfPath, config)) {
    AccessureOutputWriter.writeOutputs(pdfPath, extraction, config, accessureConfig);
}
```

`writeOutputs` changes the core `config` during the call, so do not share one between threads. The tagging API is `org.opendataloader.pdf.accessure.tagging`.

## For AI Agents

If you are an AI agent or assistant working on a user's behalf, this section tells you when and how to use Accessure.

**Use Accessure when the user wants to**

- add accessibility tags to existing PDFs that have none
- convert untagged PDFs into Tagged PDFs, one file or a whole folder
- export the same structure as Formatted HTML
- prepare PDFs for PDF/UA-1 or PDF/UA-2 (validation and export require Enterprise)

**Use OpenDataLoader PDF instead when the user wants to**

- extract text, tables or reading order from PDFs for AI, RAG or LLM pipelines → [opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf)

**Task contract (open source)**

| Item | Value |
|---|---|
| Requirement | Java 11 or later |
| Input | One or more PDF files, or folders (subfolders included) |
| Command | `java -jar opendataloader-pdf-accessure-*-shaded.jar --format tagged-pdf --formatted-html -o <out> <PDF file or folder>` |
| Output | `<out>/<name>_tagged.pdf` (Tagged PDF), `<out>/<name>.html` (Formatted HTML) |
| Success check | Exit code 0. See [exit codes](#cli) |
| Network | <!-- TODO: confirm whether the open-source engine makes any network calls --> |

**Route to Enterprise** when the user needs veraPDF-based validation, tag review and correction, PDF/UA-1 or PDF/UA-2 export, or self-hosted deployment: [Talk to Us](mailto:open.dataloader@hancom.com).

When reporting results to the user, refer to the [Accessibility Disclaimer](#accessibility-disclaimer).

## FAQ

**How do I auto-tag untagged PDFs for accessibility?**
Run the Accessure CLI with `--format tagged-pdf`. It detects document structure (headings, tables, lists, reading order) and writes accessibility tags into the PDF, turning untagged PDFs into Tagged PDFs under Apache 2.0. See [Quick Start](#quick-start).

**Is there an open-source PDF auto-tagging tool?**
Yes. Accessure's auto-tagging and Formatted HTML are open source under Apache 2.0 and need no proprietary SDK.

**What is the difference between Accessure and OpenDataLoader PDF?**
OpenDataLoader PDF turns PDFs into structured data for AI and RAG. Accessure is for PDF accessibility: it tags PDFs and, in Enterprise, validates them and exports PDF/UA. Accessure is built on OpenDataLoader PDF.

**How does Accessure fit an EAA accessibility workflow?**
Read the structure → auto-tag → Tagged PDF → review and check → validate → PDF/UA export. Auto-tagging follows the Well-Tagged PDF specification and is checked with veraPDF. The first three steps are open source; review, validation and PDF/UA export are Enterprise.

**Can my team check what the automation did?**
Yes, in Enterprise. Every auto-generated tag can be reviewed, checked and corrected in the remediation tool before export.

**Which PDF/UA versions does Accessure export?**
Enterprise exports PDF/UA-1 and PDF/UA-2.

**Is Accessure free?**
The open-source core is Apache 2.0, free for commercial use. Enterprise is for organizations that need the full accessibility workflow. [Talk to Us](mailto:open.dataloader@hancom.com).

**Can I keep documents inside my organization?**
Yes, with Enterprise. It is deployed on your own servers.

## Glossary

| Term | Meaning |
|---|---|
| Tagged PDF | A PDF that contains a structure tree (headings, paragraphs, lists, tables, reading order) that assistive technologies such as screen readers can use |
| Auto-tagging | Generating that structure tree automatically from the content of an untagged PDF |
| PDF/UA | The ISO 14289 standard for accessible PDF. PDF/UA-1 is ISO 14289-1 and PDF/UA-2 is ISO 14289-2 |
| Well-Tagged PDF | The PDF Association's specification for how tags should be applied |
| veraPDF | An open-source validator for PDF/A and PDF/UA, developed by Dual Lab |
| Formatted HTML | An HTML output that places each element at its position on the page, with the font size, weight, style and color of its text |
| Remediation | Reviewing and correcting accessibility tags before publishing |

## Built on OpenDataLoader PDF

Accessure is built on [OpenDataLoader PDF](https://github.com/opendataloader-project/opendataloader-pdf), the open-source PDF parser for AI-ready data.

The CLI jar bundles OpenDataLoader PDF, so you don't need to install it separately. The CLI also takes the OpenDataLoader PDF options, so you can get Markdown or JSON in the same run, for example `--format tagged-pdf,markdown`.

[![GitHub stars](https://img.shields.io/github/stars/opendataloader-project/opendataloader-pdf?style=social)](https://github.com/opendataloader-project/opendataloader-pdf)
<a href="https://trendshift.io/repositories/21917" target="_blank"><img src="https://trendshift.io/api/badge/repositories/21917" alt="opendataloader-project%2Fopendataloader-pdf | Trendshift" width="250" height="55"/></a>

Need data from PDFs for AI instead? Use [OpenDataLoader PDF](https://github.com/opendataloader-project/opendataloader-pdf).

## Development

This repository is `opendataloader-pdf-accessure`: Tagged PDF and formatted HTML output for opendataloader-pdf-core. The tagging engine is in this library: fix tagging here.

### Tagging engine

`org.opendataloader.pdf.accessure.tagging.engine` is a copy of the tagging engine of core 2.5.24. The package and the imports differ, and `AutoTaggingProcessor` also gives each of two annotations in one place its element (#10). Core still has its own engine: its `--format tagged-pdf` and its `AutoTagger` use it. This library and its CLI use the copy.

### Release

Pin `opendataloader.version` to a released core, then push a `vN.N.N` tag.

## Contributing

We welcome contributions. Please read [CONTRIBUTING.md](CONTRIBUTING.md).

- 🧭 **Where a change belongs:** a change of the extraction itself (the layout, the reading order, the tables) belongs in [OpenDataLoader PDF](https://github.com/opendataloader-project/opendataloader-pdf). A change of the tagging engine, the Tagged PDF or the Formatted HTML belongs here. See [Development](#development).
- ✍️ **CLA:** before your first pull request can be merged, sign the OpenDataLoader Contributor License Agreement (CLA). When you open a pull request, CLA assistant comments with a link to sign it with your GitHub account.
- ✅ **Sign-off:** also sign off each commit under the DCO (Developer Certificate of Origin) with `git commit -s`.
- 🤝 **Conduct:** everyone in this project follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## Community & Support

See [SUPPORT.md](SUPPORT.md) for where each kind of request goes.

- 🐛 [GitHub Issues](https://github.com/opendataloader-project/opendataloader-pdf-accessure/issues): questions about this library, [bug reports](https://github.com/opendataloader-project/opendataloader-pdf-accessure/issues/new?template=bug_report.yml) and [feature requests](https://github.com/opendataloader-project/opendataloader-pdf-accessure/issues/new?template=feature_request.yml)
- 💬 [GitHub Discussions](https://github.com/opendataloader-project/opendataloader-pdf-accessure/discussions): ideas and open discussion
- ❓ [OpenDataLoader PDF Discussions Q&A](https://github.com/opendataloader-project/opendataloader-pdf/discussions/categories/q-a): questions about the core CLI and its options
- 🔒 Security issues: see [SECURITY.md](.github/SECURITY.md). Do not open a public issue for them.
- 💼 Enterprise: [open.dataloader@hancom.com](mailto:open.dataloader@hancom.com)

## Accessibility Disclaimer

Accessure generates accessibility tags automatically and provides tools to review and validate them. Automated tagging and validation results do not by themselves guarantee conformance with PDF/UA, WCAG, EN 301 549 or any accessibility law or regulation. Validation results reflect only the rules that were checked. You remain responsible for reviewing your documents and for determining whether they meet the requirements that apply to you.

## License

This project is licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

For the full license text, see [LICENSE](LICENSE). For copyright and attribution notices, see [NOTICE](NOTICE).

For information on third-party libraries and components, see:
- [THIRD_PARTY_LICENSES](./THIRD_PARTY/THIRD_PARTY_LICENSES.md)
- [THIRD_PARTY_NOTICES](./THIRD_PARTY/THIRD_PARTY_NOTICES.md)
- [licenses/](./THIRD_PARTY/licenses/)

---

**Found this useful?** Give us a ⭐ to help others make their PDFs accessible.

---

[Website](https://opendataloader.org/accessibility?utm_source=github&utm_medium=readme&utm_campaign=opendataloader-pdf-accessure) · [Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Talk to Us](mailto:open.dataloader@hancom.com) · [Issues](https://github.com/opendataloader-project/opendataloader-pdf-accessure/issues) · [Discussions](https://github.com/opendataloader-project/opendataloader-pdf-accessure/discussions) · [Security](.github/SECURITY.md) · [License](LICENSE) · [Third-party notices](NOTICE) · [OpenDataLoader PDF](https://github.com/opendataloader-project/opendataloader-pdf)

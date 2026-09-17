# DISCLAIMER

This extension is delivered as-is and is published under the GNU LGPL v3 open source license.

# 1. Description

This extension should be used when analyzing Erlang custom code with CAST AIP and you want to extend Universal Analyzer coverage with Erlang-specific artifacts, links, and quality rules.

The extension extends technology coverage for:
- Erlang source files: `*.erl`, `*.hrl`

The extension adds:
- Extra artifacts (functions, anonymous functions, variables, modules, macros, web services, web service handlers)
- Extra links (calls/uses between local and external objects)
- Extra quality rules and metrics

## 1.1 Version

The table below indicates the current version of the extension.

- Version: `1.0.2-funcrel`
- Date: `06/03/2026`
- Key Notes: Erlang Universal Analyzer with application-level link computation and post-analysis content enrichment.

- Version: `1.0.3`
- Date: `17/09/2026`
- Key Notes: Debug for install/uninstall.

## 1.2 Use Cases

The extension covers the following use cases:

Extension of quality rules
- Technology: Erlang
- Quality: Erlang coding best-practice checks (for example avoid `if`, avoid `export_all`, avoid custom macros, detect hardcoded IPs)

Extension of artifacts:
- Types:
  - ERLANG Function
  - ERLANG Anonymous Function
  - ERLANG Variable
  - ERLANG Module
  - ERLANG Macro
  - ERLANG Web Service
  - ERLANG Web Service handler

# 2. Compatibility

## 2.1 CAST AIP Compatibility

The extension package declares dependency on:

| CAST AIP Release | Compatibility |
|:-----------------|:-------------:|
| 8.1.0 and above  | ✅ |

> Note: the nuspec dependency is `CAIP 8.1.0`.

## 2.2 Other Technology Compatibility

No additional technology compatibility constraints are declared.

# 3. Prerequisites & Installation

## 3.1 Prerequisites

The following prerequisites must be met before installing the extension:
- A compatible CAST AIP installation (see compatibility section)
- Erlang sources delivered in UTF-8 encoding (`*.erl`, `*.hrl`)

## 3.2 Installation Instructions

- Download/install the extension from CAST Extension Downloader or AIP Console.
- Install with CAST Server Manager or AIP Console following standard CAST extension installation steps.
- Ensure extension schemas are installed on all schemas used by the target application.

WARNING: Source files should be encoded in UTF-8 to avoid missed detections.

# 4. How to Use

## 4.1 Features and Environment

- Analyzes Erlang source code and creates Erlang artifacts in the Knowledge Base.
- Computes custom links, including:
  - Local function calls
  - External function calls
  - Local/external variable usages
  - Macro usages
  - Web service to handler links
- Performs post-analysis enrichment, including links from functions to embedded anonymous functions.
- Cleans up unwanted objects with forbidden names before enrichment.

## 4.2 Analysis Strategy

- Configure a Universal Analyzer analysis unit for Erlang code.
- Include full application sources (`*.erl`, `*.hrl`) in analysis scope.
- Run analysis normally; application-level extension logic executes at end of analysis.

## 4.3 Extension of Technology Coverage, with UA/UI

In a UA/UI scenario, this extension extends CAST operations by adding Erlang object model and relationships.

### Packaging and delivering source code of specific technology

Provide the complete Erlang customization/project sources with at least:

| Source type | Required Extension |
|-------------|--------------------|
| Erlang source module | `*.erl` |
| Erlang include/macro headers | `*.hrl` |

### Configure analysis

- Create or update an analysis unit that includes Erlang source folders.
- Ensure files are not excluded by delivery filters.

### Analyzing source code

Proceed with standard CAST analysis execution.

### Configuring TCC

No extension-specific TCC configuration is mandatory. Standard calibration can be applied based on onboarding goals.

## 4.4 Documentation History

- 2026-03-04: Initial GitHub documentation generated from extension template structure.

# 5. What Results Can be Expected

After analysis/snapshot generation, the following objects and links are available in CAST Enlighten/TCC.

## 5.1 Outputs

- New Erlang artifacts:
  - ERLANG Function
  - ERLANG Anonymous Function
  - ERLANG Variable
  - ERLANG Module
  - ERLANG Macro
  - ERLANG Web Service
  - ERLANG Web Service handler
- Enriched knowledge base links (including function ↔ anonymous function relationships).
- Additional metric findings/violations from regex and custom metrics.

## 5.2 Links

Expected link categories produced by extension logic include:
- `callLink` for function calls
- `useLink` for variable and macro usage
- Web service to web service handler links

## 5.3 Quality Rules

The extension includes quality-related metrics, including:
- Cyclomatic Complexity
- `CUSTOM_ERLANG_AvoidUsingIf`
- `CUSTOM_ERLANG_AvoidUsingMacro`
- `CUSTOM_ERLANG_AvoidUsingExportAll`
- `CUSTOM_ERLANG_AvoidUsingHardcodedIP`

# 7. Components Present in the Package

Analysis is implemented through:

- Language configuration files:
  - `Configuration/Languages/ERLANG/ERLANGMetaModel.xml`
  - `Configuration/Languages/ERLANG/ERLANGCastMetrics.xml`
  - `Configuration/Languages/ERLANG/ERLANGInformationTracking.xml`
  - `Configuration/Languages/ERLANG/ERLANGLanguagePattern.xml`
- Python extension logic:
  - `application_extension.py` (application-level orchestration)
  - `application_custom_links.py` (custom link detection and creation)
  - `content_enrichment.py` (post-analysis SQL enrichment)
  - `utility.py`, `buffer_parser.py` (helpers/parsing)
- Installation scripts under `InstallScripts/`.

# 8. Version of Documentation Used

Version 2.1 of "Extension - Template description page" is used as base structure for this document.

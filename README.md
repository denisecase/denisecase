# Welcome

After years of thinking about how foundational concepts fit together, 
I'm building open-source research tools to investigate the
structures, relationships, and patterns underlying what we know
and how we know it.

The work is focused on structural explainability, and
It brings together mathematics, computer science, engineering,
and a lifelong fascination with how things work.

Imagine excavating humanity's accumulated mathematical knowledge,
discovering recurring patterns, and exploring what might happen
when those patterns are combined in new ways.

That's the idea behind Math Ops.

Already, we have an interactive research tool exploring
more than 48,000 mathematical theorems and 1.5 million connections
between mathematical statements.
The idea is a bit like mathematical archaeology: 
excavating humanity's accumulated mathematical knowledge, 
discovering recurring patterns, and 
exploring what might happen when those patterns are combined in new ways.

- [⭐ Explore Math Ops](https://structural-explainability.github.io/se-math-ops/en/)

we highlight applications of this kind of thinking with questions:

- Is a jigsaw puzzle complete? Explore the options with [Jigsaw Puzzle Explorer](https://structural-explainability.github.io/se-explore-jigsaw/en/)
- Is a software component still the same component? Explore the evidence at [ChainSEC: Software Supply Chain Security](https://chain-sec.github.io/)

Sometimes, remarkably simple questions lead to very
interesting mathematics.

## My Work

My work involves making complex systems understandable
by making their structure, assumptions, and tradeoffs explicit:
whether that's how a language model predicts the next token,
how an agent discovers what tools it has, or
how a community weighs competing options in high-stakes decisions.

I like taking systems that are opaque, implicit, or fragmented
and making them inspectable, structured, and decision-capable.

I sometimes work from my [baby animal ♪ stress sanctuary](https://denisecase.github.io/bachill/) - click in lower right to start ♪ or from my granddaughter's [peaceful puppy ♪ paradise](https://denisecase.github.io/peaceful-puppy-paradise/) - click in lower right to start ♪ or play with [ArcDoodle](https://denisecase.github.io/ArcDoodle/),
imagined by our inventor engineer dad and implemented by ChatGPT.

Fascinating. The new **intellectual velocity** is stunning. 
On October 6, OpenAI publicly released [hundreds of mathematical results](https://github.com/openai/math). 
Within about a day, two independent efforts had 
extended one of those results (Problem 107) from complex numbers to every field, 
with formally verified proofs in Lean.
Consider the timestamps.

- [OpenAI Math Problem 107](https://github.com/openai/math/blob/main/lean/docs/107.md) - Released October 6, 2026.
  Established the matrix multiplication exponent bound ω(ℂ) ≤ 9/4 over complex numbers.
- [Extending the Matrix Multiplication Result over Arbitrary Fields](https://github.com/selanavot/matrix-multiplication-all-fields) -
  Generalized the result to every field using AI agents, with a Lean-verified proof documented October 6.
- [ω(F) ≤ 9/4 over Every Field, in Lean](https://github.com/jzuiddam/omega-nine-quarters-all-fields) -
  Independently generalized the result using a different approach, with Lean verification documented October 7.

AI-Assisted progress isn't that different: 

> Imperfect, high velocity, impressive, and still not-quite-as-smart-as-we-would-like

## Security in the Age of AI

- [⭐ PQC Organization Triage](https://pypi.org/project/pqc-org-triage/) -
  Scan GitHub repositories in parallel to support
  **post-quantum cryptography readiness** and migration planning.

## Structural Explainability

- [structural-explainability](https://github.com/structural-explainability) - designing information structures
  that remain reliable over time, even when interpretations differ.
  Explores ideas applicable to science, policy, law, civic infrastructure, digital twins, and AI explainability.
- [⭐ SE Bibliography: Math Ops](https://structural-explainability.github.io/se-bibliography-math-ops/) -
  Explore human- and AI-assisted mathematical knowledge, reasoning, decomposition,
  composition, and cross-domain reuse through an interactive curated bibliography (in progress).
- [⭐ SE Bibliography Toolkit](https://pypi.org/project/se-bibliography/) -
  Transform a BibTeX bibliography into interactive timelines,
  relationship networks, multidimensional heatmaps,
  and explorable scholarly knowledge collections (in-progress).
- [⭐ SE SBOM Pilot](https://github.com/structural-explainability/se-pilot-identity-preservation-supply-chain-software) -
  Investigate identity preservation across software supply chain
  representations, measuring what survives, changes, or becomes
  unanchorable during SBOM transformations.
<!-- - [⭐ SE Cryptographic Migration Pilot](https://github.com/structural-explainability/se-pilot-identity-preservation-cryptographic-migration) -
  Investigate the preservation of cryptographic use identity
  as algorithms, implementations, and systems evolve. -->
  
### Structural Explainability Paper Series

- [Paper 1 SE 100: Neutral Substrates](https://arxiv.org/abs/2601.14271)
- [Paper 2 SE 200: Referential Regimes](https://arxiv.org/abs/2601.16152)
- [Paper 3 SE 210: Operational Identity](https://arxiv.org/abs/2607.20729) with [verification](https://zenodo.org/records/21499599)

| Repository                                                                                                                | Focus                | Description                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| [paper-100-neutral-substrate](https://github.com/structural-explainability/paper-100-neutral-substrate)                   | Neutral substrates   | Neutral-substrate design constraint for shared records under persistent interpretive disagreement                          |
| [paper-200-identity-regimes](https://github.com/structural-explainability/paper-200-identity-regimes)                     | Referential regimes  | Referential-regime structure required by neutral substrates, deriving six coarse families and nine refined profiles        |
| [paper-210-operational-identity](https://github.com/structural-explainability/paper-210-operational-identity)             | Operational identity | Finite audit comparing declared identity regimes with operational identity partitions induced by implementation mechanisms |
| [se-verification-operational-identity](https://github.com/structural-explainability/se-verification-operational-identity) | Operational identity | Reference-implementation check for finite mathematical core of SE-210, Operational Identity                                |
| [se-pilot-identity-preservation-supply-chain-software](https://github.com/structural-explainability/se-pilot-identity-preservation-supply-chain-software) | SBOM identity preservation | Source-grounded PURL preservation across SPDX and CycloneDX transformations |
| [se-verification-vulnerability-matching](https://github.com/structural-explainability/se-verification-vulnerability-matching) | SBOM/VEX vulnerability matching | Exploratory evaluation of operational identity and applicability commitments in security tools |

## Structural Assurability

Structural Assurability is a claim-relative approach to understanding
what an evaluator can establish from the evidence available under
specified conditions.

The research examines evidentiary capability, structural differences,
observational indistinguishability, and the limits of claim resolution.
Its formal results provide explicit proof obligations without treating
additional evidence or structural capabilities as automatic guarantees
of claim resolution.

In progress:

- [Lean Formal Theory](https://github.com/structural-explainability/se-theory-structural-assurability)
- [Theory Documentation](https://structural-explainability.github.io/se-theory-structural-assurability/)
- [Paper 320: Structural Assurability](https://github.com/structural-explainability/paper-320-structural-assurability)
- [Structural Assurability Pilot](https://github.com/structural-explainability/se-pilot-structural-assurability)

## Connected Analytics

A small ecosystem to build professional, inspectable, decision-explicit, and interoperable analytical projects.
It includes:

- a grammar to express what and why
- reusable tools to do and see the work
- reproducible experiments to compare choices and evidence
- models demonstrating work on real data

The three organizations:

- [composable-data](https://github.com/composable-data) - small, composable vocabularies
  and protocols for declaring analytical structure, decisions, rationale, experiments, evaluation, and assessment.
  The decision grammar:
  grain, target, problem type, selected features and why, split plan, model plan, comparison basis, evaluation, and experiment assessment.
- [analytics-toolworks](https://github.com/analytics-toolworks) - small, reusable,
  open-source Python tools for applied analytics:
  visualization, privacy-preserving evidence logging, and other
  utilities that automate mechanics without reducing agency.
- [applied-models](https://github.com/applied-models) - reproducible machine-learning
  applications on accessible datasets, organized by question (penguin species, customer
  churn, housing prices), each with a Data Card and Model Card.
  A home for contributed, comparable model experiments.

## Selected Curriculum, Software, and Course-Architecture Work

I design and maintain **project-centered courses** for applied computing,
data analytics, streaming data, continuous intelligence,
web mining, and natural language processing using professional Python workflows.
The courses reflect the practices and tooling of leading data science and AI programs:
GitHub-based projects,
real-world datasets,
reproducible workflows,
marimo notebooks,
public documentation sites, and modern professional tooling.
Course repositories use repeatable module patterns designed to support
independent progress, encourage reusable workflows, and
build transferable technical skills.

## Professional Python Project Tooling

<img
src="https://raw.githubusercontent.com/denisecase/pup-clean/main/docs/images/pup.png"
alt="pup logo"
width="110">

Developed the **PUP** tool family to keep a series of academic, instructional,
research, and applied Python repositories on a consistent professional baseline.
The tools synchronize shared infrastructure while leaving project-specific content untouched.

- [pup-up](https://github.com/pup-pack/pup-up) - [PyPI](https://pypi.org/project/pup-up/) - synchronizes professional repository infrastructure with maintained project templates
- [pup-check](https://github.com/pup-pack/pup-check) - [PyPI](https://pypi.org/project/pup-check/) - checks repository structure and configuration for deterministic internal consistency
- [pup-clean](https://github.com/pup-pack/pup-clean) - [PyPI](https://pypi.org/project/pup-clean/) - prepares instructor repositories for release by identifying and removing generated evidence and artifacts

Supporting infrastructure:

- [pup-core](https://github.com/pup-pack/pup-core) - [PyPI](https://pypi.org/project/pup-core/) - shared repository inspection, metadata, path-safety, and project-structure primitives
- [templates](https://github.com/pup-pack/templates) - opinionated template files for various project types

`pup-check` provides deterministic conformance checking for
individual repositories, including structure, configuration, and policy.

## Repository Fleet Management

- [repo-census](https://github.com/denisecase/repo-census) - collects and
  preserves repository activity and GitHub traffic data across a fleet
  of repositories to identify maintenance activity and continuing use.
  A worked example of delegating software-engineering work
  to an AI coding agent, then moving stable recurring execution
  to deterministic Python and GitHub Actions.

`repo-census` complements per-repository tooling with fleet-level information about:

- maintenance activity
- continuing use
- maintenance backlog
- operational health
- historical change over time

## Professional Python Tools

Python packages and project file templates:

- [datafun-toolkit](https://github.com/denisecase/datafun-toolkit) - [PyPI package](https://pypi.org/project/datafun-toolkit/) - privacy-aware logging and diagnostics
- [datafun-streaming](https://github.com/denisecase/datafun-streaming) - [PyPI package](https://pypi.org/project/datafun-streaming/) - streaming data analytics utilities
- [templates](https://github.com/denisecase/templates) - template files for repository infrastructure (with [dc-up](https://github.com/denisecase/dc-up))

## VS Code Extension to View the Outline of File Comments

Many repository infrastructure files do not have native outlining capabilities,
even though they are often organized into sections.
This extension recognizes comment headers such as: `# === Setup ===` and
will show sections in the VS Code **Outline** view.

- [Install from Marketplace](https://marketplace.visualstudio.com/items?itemName=DeniseCase.comment-section-outline)
- [View Source code](https://github.com/denisecase/section-comment-outline)

## Applied Python

Designed and developed [Applied Python](https://github.com/applied-python),
an open-source educational ecosystem for professional Python projects.
Designed for reuse.

- [Setup](https://applied-python.github.io/setup/) -
  cross-platform machine preparation using Git, GitHub, VS Code, and uv
- [EPIC Workflows](https://applied-python.github.io/epic/) -
  reusable workflows for professional Python projects
- [Professional Python Project Explainer](https://pup-pack.github.io/professional-python-project-explainer/) -
  interactive reference for professional project organization and tooling

## Data Analytics Fundamentals

Designed and maintained a seven-module curriculum for professional Python fundamentals in data analytics.
The curriculum progresses from project setup and Python foundations through automation,
structured data processing, notebooks, SQL, applied analytics, and regression.

- [IntroToPython](https://github.com/denisecase/IntroToPython) - professional project setup for the [textbook examples](https://github.com/pdeitel/IntroToPython)
- [datafun-01-foundations](https://github.com/denisecase/datafun-01-foundations) - professional Python foundations
- [datafun-02-automation](https://github.com/denisecase/datafun-02-automation) - automation with repetition, ranges, list comprehensions, delays
- [datafun-03-analytics](https://github.com/denisecase/datafun-03-analytics) - read, process, write text and structured data
- [datafun-04-eda](https://github.com/denisecase/datafun-04-eda) - explore/present EDA insights using Python and Markdown in notebooks
- [datafun-05-sql](https://github.com/denisecase/datafun-05-sql) - Python and SQL
- [datafun-06-ml](https://github.com/denisecase/datafun-06-ml) - explore ML and predictive analytics

## Databases for Analytics

- [databases-for-analytics](https://github.com/denisecase/databases-for-analytics)
- [databases-for-analytics-app](https://github.com/denisecase/databases-for-analytics-app)

## Natural Language Processing and LLM/GPT Exploration

Developed hands-on examples showing how GPT-style language models repeatedly predict the next token
using training text, context windows, and learned patterns.
Materials include an interactive text-prediction app and progressive examples
comparing pre-trained models with different context-window sizes and
different training-text structures.
Used to explore how context, training data, and model design shape
next-token predictions in language-model behavior.

Artifacts include:

- Interactive GPT-style next-token prediction app and source repo
- Progressive examples using 0, 1, 2, and 3-word context windows
- Comparisons using neutral and structured training text
- `toy-gpt` exploration materials
- [App (Text Prediction)](https://toy-gpt.github.io/toy-gpt-chat/) - interactive next-token prediction in GPT-style language models
- [App (Text Prediction) Source Repo](https://github.com/toy-gpt/toy-gpt-chat)
- [Introduction and Pre-Trained Models](https://github.com/toy-gpt/) - progressive example training repos

## Adaptive Interfaces

Developed tools and conventions that help AI agents understand, navigate, and
work reliably with external systems.
The work uses explicit project conventions, including SKILL.md-based guidance,
to support agent conformance, tool discovery, and project onboarding.

Artifacts include:

- [Adaptive Conformance Specification (ACS)](https://github.com/adaptive-interfaces/adaptive-conformance-specification) -
  behavioral protocol for observing, inferring, and conforming before generating artifacts
- [Adaptive Tool Discovery (ATD)](https://github.com/adaptive-interfaces/adaptive-tool-discovery) -
  capability mapping for external tool sets
- [Adaptive Onboarding (AO)](https://github.com/adaptive-interfaces/adaptive-onboarding) -
  context-building for team/project conventions, ownership, and norms
- [Example repo](https://github.com/denisecase/.adaptive)

## Syllabus Generator

Developed a syllabus-generation workflow that builds syllabi from structured TOML data and a
reusable template, supporting consistency, maintainability, and efficient updates.

- [Syllabus Generator](https://github.com/denisecase/syllabus-generator) - build from TOML and a template

## Streaming Data

Designed and maintained a seven-module curriculum for professional streaming data pipelines in Python.
The curriculum moves from simulated streams to Kafka producers and consumers,
derived fields, validation, visualization, storage, and applied streaming scenarios.

- [streaming-01-foundations](https://github.com/denisecase/streaming-01-foundations) - Python generator and simulated data streams
- [streaming-02-kafka](https://github.com/denisecase/streaming-02-kafka) - Kafka producers and consumers
- [streaming-03-analytics](https://github.com/denisecase/streaming-03-analytics) - adding derived fields and validation
- [streaming-04-visualization](https://github.com/denisecase/streaming-04-visualization) - live charts and real-time updates
- [streaming-05-storage](https://github.com/denisecase/streaming-05-storage) - streaming data and databases
- [streaming-06-scenarios](https://github.com/denisecase/streaming-06-scenarios) - streaming scenarios
- [kafka-producer-earthquake](https://github.com/denisecase/kafka-producer-earthquake) - Kafka producer for streaming earthquake data from USGS API
- [dc-mailer](https://github.com/denisecase/dc-mailer)
- [dc-texter](https://github.com/denisecase/dc-texter)

## Applied Machine Learning

Designed a seven-module curriculum for building, visualizing, and evaluating
machine learning models in Python.
The curriculum emphasizes characterization, feature engineering, classification,
regression, ensemble methods, model serving, and professional ML projects.

- [ml-01-intro](https://github.com/denisecase/ml-01-intro) - characterizing ml problems and datasets
- [ml-02-features](https://github.com/denisecase/ml-02-features) - feature engineering and data preparation
- [ml-03-classification](https://github.com/denisecase/ml-03-classification) - classification models and evaluation
- [ml-04-regression](https://github.com/denisecase/ml-04-regression) - regression models and prediction
- [ml-05-ensembles](https://github.com/denisecase/ml-05-ensembles) - ensemble methods and model comparison
- [ml-06-serving](https://github.com/denisecase/ml-06-serving) - serving models
- [ml-07-applied](https://github.com/denisecase/ml-07-applied) - employing a deployed model

Apps

- [ml-penguin-predictor](https://github.com/denisecase/ml-penguin-predictor) - deployed on Render and HF
- [confusion-matrix-explorer (app)](https://denisecase.github.io/confusion-matrix-explorer/app/)
  PyShiny app
- [confusion-matrix-explorer (repo)](https://github.com/denisecase/confusion-matrix-explorer)
- [Why Do We Square Residuals in Linear Regression?](https://github.com/denisecase/python-ml-linear-regression/)

## Applied Business Intelligence

Designed a seven-module curriculum for building, analyzing, and communicating
business intelligence insights using Python, Apache Spark, and PowerBI.
The curriculum emphasizes data exploration, preparation, warehousing, OLAP reporting,
storytelling, and an end-to-end BI pipeline with smart sales data.

- [bintel-01-intro](https://github.com/denisecase/bintel-01-intro) - introducing BI and smart sales data
- [bintel-02-mining](https://github.com/denisecase/bintel-02-mining) - mining and exploring raw data
- [bintel-03-cleaning](https://github.com/denisecase/bintel-03-cleaning) - cleaning and preparing data for the warehouse
- [bintel-04-warehouse](https://github.com/denisecase/bintel-04-warehouse) - building and populating a DuckDB data warehouse
- [bintel-05-reporting](https://github.com/denisecase/bintel-05-reporting) - OLAP reporting with slice, dice, and drilldown
- [bintel-06-storytelling](https://github.com/denisecase/bintel-06-storytelling) - BI storytelling
- [bintel-07-applied](https://github.com/denisecase/bintel-07-applied)

## Continuous Intelligence

Designed a seven-module curriculum for building real-time anomaly detection, signal monitoring, and drift-detection systems in Python.
The curriculum emphasizes applied monitoring workflows, signal design, rolling analysis, drift detection,
and continuous intelligence systems.

- [cintel-01-getting-started](https://github.com/denisecase/cintel-01-getting-started)
- [cintel-02-static-anomalies](https://github.com/denisecase/cintel-02-static-anomalies)
- [cintel-03-signal-design](https://github.com/denisecase/cintel-03-signal-design)
- [cintel-04-rolling-monitoring](https://github.com/denisecase/cintel-04-rolling-monitoring)
- [cintel-05-drift-detection](https://github.com/denisecase/cintel-05-drift-detection)
- [cintel-06-continuous-intelligence](https://github.com/denisecase/cintel-06-continuous-intelligence)
- [cintel-stock-response](https://github.com/denisecase/cintel-stock-response)
- [fetch-data-weather](https://github.com/denisecase/fetch-data-weather)

## Web Mining and Applied Natural Language Processing (NLP)

Designed and maintained a seven-module curriculum covering text preprocessing, text exploration,
API-based data collection, web document acquisition, and NLP pipelines.

- [nlp-01-getting-started](https://github.com/denisecase/nlp-01-getting-started)
- [nlp-02-text-preprocessing](https://github.com/denisecase/nlp-02-text-preprocessing)
- [nlp-03-text-exploration](https://github.com/denisecase/nlp-03-text-exploration)
- [nlp-04-api-text-data](https://github.com/denisecase/nlp-04-api-text-data)
- [nlp-05-web-documents](https://github.com/denisecase/nlp-05-web-documents)
- [nlp-06-nlp-pipeline](https://github.com/denisecase/nlp-06-nlp-pipeline)
- [toy-gpt exploration](https://github.com/toy-gpt)

![Happy Winter](./images/2026-02-23-moon-halo.png)

## Genealogy

GEDCOM-based family genealogy archives, with private builder repositories
for source data processing and public redacted tree sites for family history access.

- [genealogy-clusiau (org)](https://github.com/genealogy-clusiau) & [public tree](https://genealogy-clusiau.github.io/genealogy-tree/viewer/gedcom-viewer.html)
- [genealogy-johnson (org)](https://github.com/genealogy-johnson) & [public tree](https://genealogy-johnson.github.io/genealogy-tree/viewer/gedcom-viewer.html)

<!--
- [genealogy-hall](https://github.com/genealogy-hall) & [public tree](https://genealogy-hall.github.io/genealogy-tree/)
- [genealogy-kokkinen](https://github.com/genealogy-kokkinen) & [public tree](https://genealogy-kokkinen.github.io/genealogy-tree/)
-->

## Additional Educational Resources

- [Harvard CS109](https://harvard-iacs.github.io/2021-CS109A/)
- [Aurélien Géron's "Hands-On Machine Learning" notebooks](https://github.com/ageron/data) - example code for O'Reilly 3rd ed.
- See Fig 2-14 from 02_end_to_end_machine_learning_project.ipynb for scatter_matrix / train_test_split / StratifiedShuffleSplit
- [UC Berkeley Data 100](https://github.com/DS-100)
- [Berkeley ds-modules](https://github.com/ds-modules)
- [Berkeley Data 8](https://data8.org/)

## Diversify

- [Quad9 DNS Resolver](https://quad9.net/) - free service
  - Firefox / Settings / Privacy & Security:
    DNS over HTTPS, enable Max and set to <https://dns.quad9.net/dns-query> OR add Mullvad VPN and set to Default.
  - Chrome / Settings / Privacy & Security / Security / Use secure DNS:
    toggle on, select Custom, enter <https://dns.quad9.net/dns-query>
  - Android / Settings / Network & Internet / Private DNS: Set Private DNS provider hostname to <dns.quad9.net> OR add Mullvad VPN and set to Automatic.
  - Starlink App / Settings / Router tab / Custom DNS: Toggle on, enter Primary: 9.9.9.9 and Secondary: 149.112.112.112 (allow 10 min to apply)
  - Windows / Settings / Network & internet / WiFi / Choose the network name / DNS server assignment: click Edit / Toggle on IPV4 / Preferred DNS: 9.9.9.9 DNS over HTTPS: On (automatic template) /
    Alternate DNS: 149.112.112.112 DNS over HTTPS: On (automatic template) / click Save.
  - Verify: <https://on.quad9.net>
- [Proton Mail Plus](https://proton.me/mail) - email provider, $48/yr
- [Proton Pass](https://proton.me/pass) - password storage (if using Proton Mail)
- [BitWarden](https://bitwarden.com/) - password storage
- [Firefox Browser](https://www.firefox.com/) with
  - [Containers](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/)
  - [uBlock Origin](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/)
  - Settings / Privacy & Security: Standard or Strict Tracking Protection
  - Settings / Privacy & Security: UNCHECK Ask to save passwords
  - Settings / Privacy & Security: DNS over HTTPS, enable Max and set to <https://dns.quad9.net/dns-query>
- [FUTO Keyboard](https://keyboard.futo.org/) - mobile keyboard with swipe and voice that sends nothing (still in alpha)
- [Mullvad VPN](https://mullvad.net/) - VPN for 5 devices, $78/yr, Windows 11, Mac, Android
  - Verify at <https://mullvad.net/en/check>
  - Settings / Local network sharing / Allow LAN traffic ON for WiFi Printer (or use split tunneling)

## Sign-in Sheet Builder

- [signin-sheet-builder](https://github.com/denisecase/signin-sheet-builder) - when you have too many columns to fit on a landscape page and you want 2 rows per member

## Generate QR Code (web app)

- [Web App](https://denisecase.github.io/qr-gen/) - generate a QR code from a web link or text
- [App Repo](https://github.com/denisecase/qr-gen)

## Templates

- [templates](https://github.com/denisecase/templates) - favorite CI/CD GitHub actions, config files, MkDocs, etc.
- [chrome_new_tab_ext](https://github.com/denisecase/chrome_new_tab_ext)

## Professional Python for Analytics (Earlier Version 01)

- [datakit-lite](https://github.com/denisecase/datakit-lite)

Uses `pip` and `venv` with `requirements.txt`:

- [pro-analytics-01](https://github.com/denisecase/pro-analytics-01)
- [pro-analytics-01-audio-guides](https://github.com/denisecase/pro-analytics-01-audio-guides) - repo used to generate podcasts with AI (crazy!)
- [Listen](https://denisecase.github.io/pro-analytics-01-audio-guides/) <-- try the podcasts here

## Applied Guides: Getting Started with Computer Basics

- [applied-computer-organization](https://github.com/denisecase/applied-computer-organization/)

## Fun, Free Games

![rock games icon](./images/RockGamesIcon.png)

- [RockSwap](https://denisecase.github.io/rockswap/) - match-3 game
  - [(repo)](https://github.com/denisecase/rockswap) - source code
- [RockSwap-Vivid](https://denisecase.github.io/rockswap-vivid/) - match-3 game (red-green colorblind safe)
  - [(repo)](https://github.com/denisecase/rockswap-vivid) - source code
- [RockFit](https://denisecase.github.io/rockfit/) - falling blocks game
  - [(repo)](https://github.com/denisecase/rockfit) - source code

## Civic

- [Life Expectancy at Birth (1960–2022)](https://mybinder.org/v2/gh/denisecase/progress-atlas/HEAD?urlpath=voila%2Frender%2Fnotebooks%2Flife_expectancy_compare.ipynb) - interactive chart to compare
  life expectancy at birth by country, region, or economic classification.
- [Life Expectancy By Location (Bar Chart Race)](https://youtu.be/Kn0M-vOGjjI) - YouTube video of the top 30 from 1960-2022
  - [Progress Atlas: Source](https://github.com/denisecase/progress-atlas)
- [Minnesota GIS: Viewer](https://mybinder.org/v2/gh/denisecase/gis-mn-civic/HEAD?urlpath=voila/render/main.ipynb)
  - [Minnesota GIS: Source](https://github.com/denisecase/gis-mn-civic)
- [Civic Interconnect (organization](https://github.com/civic-interconnect)

## Civic Interconnect

Structured tools for making competing values and policy assumptions
visible in high-stakes civic decisions.
Multidimensional evaluation projects include:

### Interactive Explorer: Data Centers

- [**Interactive Explorer**](https://civic-interconnect.github.io/decision_explorer_data_centers/explorer/)
- [Repository](https://github.com/civic-interconnect/decision_explorer_data_centers)

### Interactive Explorer: Age Verification

- [**Interactive Explorer**](https://civic-interconnect.github.io/explorer-age-verification/explorer/)
- [Repository](https://github.com/civic-interconnect/explorer-age-verification)

### Multidimensional Evaluation Engine

Explorers are based on the Multidimensional Evaluation Engine:
A domain-neutral engine for multidimensional evaluation
under explicit policy assumptions.

- [multidimensional-evaluation-engine](https://github.com/civic-interconnect/multidimensional-evaluation-engine)
- [On PyPI](https://pypi.org/project/multidimensional-evaluation-engine/)

## Built with Zig (Super Fast, Super Fun, Easy Executables)

- ☆[Zig Bill Utils](https://github.com/denisecase/zig-bill-utils) - high-performance toolkit for analyzing U.S.
  legislative bills.![United States](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/us.png "United States")
- ☆[Py Bill Utils](https://github.com/denisecase/py-bill-utils) - Python project for analyzing U.S.
  legislative bills.![United States](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/us.png "United States") - uses [Zig Bill Utils](https://github.com/denisecase/zig-bill-utils)

## Just for Fun

- [Zipline Estimator Visualizer](https://denisecase.github.io/zipline-estimator/)
- [Zipline Estimator: Source on GitHub](https://github.com/denisecase/zipline-estimator)

## Interesting and/or Fun Tech

- [Google NotebookLM](https://notebooklm.google.com/) -
  AI-generated summaries, Q&A, and podcasts from your own documents and sources.
- [Meta Quest Virtual Reality](https://www.meta.com/quest/) -
  immersive games, learning, productivity, and creativity in mixed reality.
- [Google Apps Script](https://developers.google.com/apps-script) -
  automate workflows in Google Drive, Docs, Sheets, Gmail, and more using JavaScript-like scripting.
- [Microsoft Quantum Simulator](https://quantum.microsoft.com/) -
  Try quantum computing in your browser-no special hardware required.
- [Learn with Quantum Katas](https://quantum.microsoft.com/en-us/tools/quantum-katas) -
  interactive notebook tutorials for quantum logic and computation.
- [Viola the Bird](https://artsandculture.google.com/experiment/viola-the-bird/nAEJVwNkp-FnrQ?hl=en) -
  interactive experiment blending machine learning with cello-inspired play.
- [BirdNET – Identify Bird Sounds with ML](https://birdnet.cornell.edu/) - Upload audio or
  use field device to identify birds by sound with bioacoustics AI.
- [GitHub Copilot Workspace](https://githubnext.com/projects/copilot-workspace/) -
  AI-powered IDE that understands your repo, suggests tasks,
  writes code, and walks through implementation plans.
- [GitHub Copilot Voice](https://githubnext.com/projects/copilot-voice/) -
  use your voice to code (without spelling things out)
- [More GitHub Next Projects](https://githubnext.com/) -
  cutting-edge developer tools being prototyped by GitHub.

## Playing with Virtual Reality

- 🆕[Visit VR Forest](https://denisecase.github.io/vr-forest/)
- 🆕[See the code](https://github.com/denisecase/vr-forest)

## Example of Building an LLM AI System to Help with Pro-Analytics-01

- [pro-analytics-ai](https://github.com/denisecase/pro-analytics-ai) -
  illustrates how LLMs like ChatGPT work
  by creating an AI assistant trained on [pro-analytics-01](https://github.com/denisecase/pro-analytics-01).
  It uses APIs (OpenAI/OpenRouter) to process user prompts and generate natural language responses,
  but all retrieval and context selection is performed locally based on the source repository text.
- The AI assistant runs locally on a 2 TB SSD machine with 12/24 cores,
  using API calls (via a free OpenRouter API key).
- The frontend is lightweight, but the backend uses a local retrieval
  pipeline (ChromaDB + sentence-transformers) that depends on large Python ML libraries,
  making it too heavy for serverless platforms
  like AWS Lambda and significant even for AWS EC2.
- Even when calling external APIs (and not hosting full LLM models)
  generating embeddings and performing document retrieval requires a
  significant machine learning environment.
- When we **build a brain** by indexing our own documents,
  the storage, memory, and processing requirements expand dramatically.

Early reference work:

- 2020 May Research Paper introducing GPT-3: ["Language Models are Few-Shot Learners"](https://arxiv.org/abs/2005.14165)
- 2022 Nov OpenAI ChatGPT "research preview. [Current link](https://openai.com/chatgpt/overview/)
- 2023 Nov: OpenAI [DevDay](https://openai.com/devday/2024/) - first
  developer conference (GPT-4 Turbo, and more).
- Conferences:
  - [NeurIPS](https://neurips.cc/) - Neural Information Processing Systems
  - [ICML](https://icml.cc/) - International Conference on Machine Learning

## A public-health data microservice deployed to GKE Autopilot using FastAPI, Docker, and Kubernetes

- 🆕[k8s-api-mosquito](https://github.com/denisecase/k8s-api-mosquito)

## Interactive Dashboard (In Progress)

- [open-climate-disaster-dashboard](https://github.com/denisecase/open-climate-disaster-dashboard)

## MandArt Web (powered by wasm)

- [App mandart-web](https://denisecase.github.io/mandart-web/)
- [Repo mandart-web](https://github.com/denisecase/mandart-web/)

<div align="center">
  <img src="https://github.com/denisecase/mandart-web/blob/main/examples/bright.jpg?raw=true" alt="MandArt bright example image" width="200" height="200">
  <img src="https://github.com/denisecase/mandart-web/blob/main/examples/navy.jpg?raw=true" alt="MandArt navy example image" width="200" height="200">
</div>

## Mandart Engine (Rust)

- [test page](https://denisecase.github.io/mandart-engine-rust/)
- [mandart-engine-rust](https://github.com/denisecase/mandart-engine-rust/)
- Comparing [input](https://github.com/denisecase/mandart-engine-rust/tree/main/input) to [output](https://github.com/denisecase/mandart-engine-rust/tree/main/output)
- Example
  [input Frame25](https://github.com/denisecase/mandart-engine-rust/blob/main/output/Frame25.png) and
  [output Frame25](https://github.com/denisecase/mandart-engine-rust/blob/51267a422943c80b571ed16095b2644963d1a143/output/Frame25.png)

<div align="center">
  <img src="https://github.com/denisecase/MandArt-Discoveries/blob/main/brucehjohnson/frame_pix/Frame25.png?raw=true" alt="MandArt Frame25 example image" width="200" height="200">
  <img src="https://github.com/denisecase/mandart-engine-rust/blob/51267a422943c80b571ed16095b2644963d1a143/output/Frame25.png?raw=true" alt="MandArt output Frame25 example image" width="200" height="200">
</div>

## Smart Sales

- [smart-sales-analysis-goals](https://github.com/denisecase/smart-sales-analysis-goals)
- [smart-sales-raw-data](https://github.com/denisecase/smart-sales-raw-data)
- [smart-sales-example](https://github.com/denisecase/smart-sales-example)
- [smart-sales-starter-files](https://github.com/denisecase/smart-sales-starter-files)
- [smart-sales-docs](https://github.com/denisecase/smart-sales-docs)
- [smart-sales-olap](https://github.com/denisecase/smart-sales-olap)
- [smart-sales-spark](https://github.com/denisecase/smart-sales-spark)
- [smart-sales-duckdb-sql](https://github.com/denisecase/smart-sales-duckdb-sql)
- [smart-sales-duckdb-sql-python](https://github.com/denisecase/smart-sales-duckdb-sql-python)

## World Diabetes Day - November 14

[World Diabetes Day (WDD)](https://worlddiabetesday.org/) is the world’s largest diabetes awareness campaign reaching a global audience of over 1 billion people in over 160 countries.
It is marked every year on 14 November, the birthday of Sir Frederick Banting, who co-discovered insulin along with Charles Best in 1922.

WDD was created in 1991 by International Diabetes Federation (IDF) and the World Health Organization and became an official United Nations Day in 2006 with the passage of United Nations Resolution 61/225.

- [Insulin Affordability](https://diabetes.org/tools-resources/affordable-insulin)

## Local

- [BWCA Entry Points](https://www.the-driveby-tourist.com/boundary-waters-canoe-area-outfitters/)
- [Trygg History & Maps](https://trygghistoricalmaps.com/)
- [St Louis MN Homeowner Guide and Links](https://github.com/denisecase/stlouis-mn-homeowner-guide)

## MandArt

- [MandArt (App Store)](https://apps.apple.com/us/app/mandart/id6445924588?mt=12) - runs on MacOS (v12+) - _Released!_
- [MandArt-Docs](https://denisecase.github.io/MandArt-Docs/documentation/mandart/)
- [MandArt-Discoveries](https://github.com/denisecase/MandArt-Discoveries)
- [Color Cube](https://denisecase.github.io/color-cube/)
- [MandArt-Web](https://github.com/denisecase/mandart-web)

## MandArt Supporting

A SwiftUI app for creating custom art with the Mandelbrot set.

- [MandArt: source repo](https://github.com/brucehjohnson/MandArt)
- [MandArt: my fork](https://github.com/denisecase/MandArt)
- [MandArt deploy](https://github.com/bruceranger/MandArt/)
- [MandArt-Docs: source repo](https://github.com/denisecase/MandArt-Docs)
- [MandMath (w/Julia)](https://github.com/denisecase/MandMath.jl) - Julia enables 150 - 1500+ decimal places
- [Color Cube: source repo](https://github.com/denisecase/color-cube)
- [GrandArt: source repo](https://github.com/denisecase/GrandArt) - explore exponents beyond 2
- [MandArt3: source repo](https://github.com/denisecase/MandArt3) - explore MandArt with exponent 3

![MandArt](https://raw.githubusercontent.com/brucehjohnson/MandArt/main/Resources/MandelbrotFigure1024x1024.png)

## Digital Forensics

- [digital-forensics-resources](https://github.com/denisecase/digital-forensics-resources)
- [386-site](https://github.com/denisecase/386-site)
- [dfir-hash-1](https://github.com/denisecase/dfir-hash-1)
- [dfir-hash-2](https://github.com/denisecase/dfir-hash-2)
- [dfir-pwsh-forensic-copy](https://github.com/denisecase/dfir-pwsh-forensic-copy)
- [dfir-pwsh-file-recovery](https://github.com/denisecase/dfir-pwsh-file-recovery)
- [df-mod6-mobile](https://github.com/denisecase/df-mod6-mobile)

## Local Life

![bear](images/bear.png)

## GitHub Repo Links and Resources

- [lkif-core](https://github.com/RinkeHoekstra/lkif-core) -The LKIF Core Ontology of Basic Legal Concepts
- [data-science-on-gcp](https://github.com/GoogleCloudPlatform/data-science-on-gcp)
- [Git-quick-reference-for-beginners](https://github.com/jojo1317/Git-quick-reference-for-beginners)
- [Mojo 🔥](https://github.com/modular/modular)
- [oregon-trail](https://github.com/clintmoyer/oregon-trail)

## Other/Dormant

- awesome-for-beginners
- kafka-app
- big-data-dev-about-me
- big-data
- big-data-developer-1
- cp-client-hunt
- modules
- ZooGameApp
- ZooGroup10
- personal-website
- skill-bearcat-buddy
- sphero-edu-getting-started
- ape-1
- op-aml-csis44670
- cisagov-development-guide

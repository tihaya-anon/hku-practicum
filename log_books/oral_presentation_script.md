# Oral Presentation Script

## Verifiable Blockchain Data Pipelines

Good morning. This presentation is based on my practicum logbooks, but I will not present them as a weekly task list. The logbooks show a clearer story: my work moved from preparing a development environment to proving that blockchain data kept the same meaning across offline, online, and deployed systems. That shift is the main lesson of the practicum. I learned that pipeline correctness is not a single code result. It is something that has to be made visible through alignment, testing, deployment checks, and reusable procedures.

## The practicum followed a four-part engineering progression.

The structure of the talk follows four questions. First, I had to understand the system I was entering. Second, I had to align online behavior with offline meaning, especially in EGLD and AXL. Third, I had to handle ambiguity when upstream data, contract metadata, or precision rules were not fully settled. Finally, I had to turn repeated debugging into a more repeatable workflow. These four questions connect the individual tasks into one argument about engineering growth.

## The logbooks show a shift from access setup to platform responsibility.

The first pattern in the logbooks is a movement from access to responsibility. At the beginning, my work was mostly about becoming able to contribute: completing courses, setting up JDK and Git, and configuring access. Once that foundation was in place, the work moved into pipeline comprehension through EGLD and the OneStop, Flink, and BNQuery flow. After that, the central issue became consistency: primary IDs, token mapping, and offline-online alignment. By the later stages, aggregation, CDC, tag propagation, and new chain onboarding pushed the work beyond a single job. This sequence matters because it explains why the practicum became less about isolated tasks and more about platform reasoning.

## Chain-specific data had to satisfy shared platform expectations.

Across the practicum, the recurring technical problem was the boundary between chain-specific data and shared platform expectations. Each chain had its own structure, API behavior, and field-level details. The platform, however, still needed stable identifiers, consistent schemas, aligned offline and online outputs, and trustworthy aggregate tables. That boundary explains why small differences were important. A primary ID mismatch, a token mapping error, or a precision assumption could break the meaning that downstream systems expected. My role was therefore not only to implement chain logic, but to connect that logic to the platform's correctness requirements.

## EGLD exposed identifiers and token fields as correctness rules.

EGLD was the first case where I saw that correctness could depend on very small fields. The primary ID issue was not just a naming problem. If online and offline processing generate different identifiers, downstream records can no longer be joined or compared reliably. The contract token mismatch had a similar effect, because token interpretation affects downstream tables and analysis. These EGLD issues changed how I understood schema work. Identifiers and token fields are not passive data columns. In this pipeline, they are correctness rules that preserve business meaning across processing paths.

## AXL forced the expected SQL result to survive a streaming implementation.

AXL deepened the alignment problem. The offline SQL was useful because it expressed the expected business result. The online Flink code then had to preserve that same result under streaming conditions. This was not a direct syntax translation. A batch query and a streaming job organize computation differently, so the main question was whether the business meaning survived the change in execution model. Local Kafka testing helped answer that question because it gave the Flink job realistic input and made the output observable before deployment.

## Local integration testing turned hidden assumptions into observable checks.

The local testing setup changed the kind of confidence I could have. Before local end-to-end checks, I could inspect the code and reason about whether it should work. That kind of reasoning was useful, but it was incomplete for streaming systems. After deploying Kafka locally, I could observe the data entering Flink and compare the resulting behavior with offline expectations. This shift moved confidence from inspection to evidence. It also prepared the later procedure improvement, where offline and realtime comparison became part of the local development workflow.

## Aggregation and CDC work expanded correctness beyond one transformation job.

As the work expanded, correctness also expanded. Early tasks focused on ingestion and transformation, where the question was whether chain data was interpreted correctly. Aggregation added another layer, because derived tables had to preserve the meaning of the transformed data. Tag propagation introduced metadata as part of correctness: labels and context also had to move through the system. Kafka-to-Hudi CDC extended the same concern into storage and downstream flow. These tasks showed me that a pipeline is not correct only at one job boundary. Correctness has to remain stable as data moves through layers.

## The hardest failures were unproven assumptions, not syntax errors.

The later logbooks show a different kind of difficulty. The hardest problems were not syntax errors. They were unproven assumptions. DGB depended on an upstream API that had not fully settled, so I could not treat the input as stable. The DGB precision mismatch showed that numeric interpretation needed confirmation. RON contract issues showed that metadata could be missing or wrong. ORDI and DYM showed that a code fix does not automatically repair historical data. These examples made debugging more systematic for me. Instead of asking only where the code is wrong, I learned to ask which assumption the failure is exposing.

## Multi-chain work separated reusable pipeline patterns from chain-specific risks.

Working across multiple chains helped me separate what could be reused from what had to be checked carefully each time. Some parts were reusable: identifier expectations, schema handling, aggregate table patterns, offline-online comparison, DQC, and deployment checks. Other parts remained chain-specific: block structure, contract fields, precision rules, API maturity, and historical data correction. This distinction was important because reuse without checking would be risky, but treating every chain as completely new would be inefficient. The better approach was to reuse the pipeline pattern while making chain-specific assumptions explicit.

## Process work converted repeated debugging into repeatable checks.

The process work mattered because repeated bugs should not remain isolated experiences. When the same kinds of checks appeared across chains, I began collecting and improving the development and deployment procedure. Offline and realtime comparison support made consistency problems easier to catch before deployment. Procedure notes made future chain onboarding clearer. Block tracer auto-development skills reduced routine implementation effort, while Codemax prompt and rule learning helped me think about tool assistance more carefully. The important point is that process improvement was not separate from technical work. It made technical correctness more repeatable.

## A four-step engineering loop emerged from the practicum.

The main learning outcome can be summarized as a four-step habit. First, understand the system before changing it. That habit came from tracing pipeline flow, APIs, services, and metadata. Second, align meaning across environments, especially between offline SQL and online Flink. Third, test assumptions with observable evidence through Kafka, local end-to-end checks, DQC, and backfill validation. Fourth, improve the workflow when the same work repeats. This loop is now the clearest way I describe my growth during the practicum.

## By the end, "finished" meant validated behavior, not local completion.

By the end of the practicum, my definition of finished had changed. Earlier, I often thought of completion in local terms: the code compiles, the obvious bug is fixed, or the deployment command has run. The practicum made that definition too narrow. A task is finished only when the output matches the expected pipeline meaning, online and offline behavior are aligned, deployed data can be trusted, and historical correction has been considered when necessary. This new definition also changed how I treat notes. In a complex pipeline, notes about assumptions, tests, and fixes are not just personal memory aids. They can become reusable engineering knowledge.

## The practicum linked technical growth with engineering judgment.

My final takeaway is that the practicum prepared me for data engineering work where correctness depends on systems rather than single files. Technically, I gained practical experience with Flink, SQL, Kafka, CDC, aggregation, and DQC. More importantly, I learned how to reason about assumptions, upstream uncertainty, validation, and backfill. Professionally, I became more confident in independent investigation, but also more aware of when collaboration is necessary. When a problem depends on upstream data or missing metadata, asking for help is most effective after collecting evidence and narrowing the uncertainty. That is the engineering habit I will carry forward from this practicum. Thank you.

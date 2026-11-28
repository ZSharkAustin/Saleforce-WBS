# A Reference Work Breakdown Structure for Salesforce Revenue Cloud Advanced Implementations

*An overlay module on the shared delivery core, with a CPQ migration overlay, sourced to Salesforce documentation*

Version 1.0 · November 2026 · checked against the Winter '27 release
Companions: *Reference WBS for Sales Cloud Implementations* v1.0, *Reference WBS for Service Cloud Implementations* v1.0, *Reference WBS for Manufacturing Cloud Implementations* final draft

---

## Why this document is built differently

Revenue Cloud Advanced (RCA) is the successor to Salesforce CPQ, and it is not CPQ rebuilt. It is a set of separately configured components (catalog, configurator, pricing, transactions, assets, usage, fulfillment, contracts, and billing), and several of them are licensed separately. The product changes with every seasonal release. A reference structure for it has to be exact about what the product does, because a guessed feature becomes a wrong line in a statement of work.

This document follows the same rule as the Manufacturing Cloud document: every statement about the product is traced to a source, and anything that is not is labelled. It adds one code. Some of the newest release detail is available only through practitioner write-ups, and those are marked apart from Salesforce's own statements.

| Code | Meaning |
|---|---|
| **D** | Documented in a Salesforce-published source. Numbers in brackets identify the source. |
| **R** | Reported by a third party. Sources prefixed R. |
| **J** | Implementation judgment: work that follows from how projects are delivered, not from a product document. |
| **V** | To be verified. Listed in the verification register. |

As in the Manufacturing Cloud document, this one gives no sizing tiers, effort shares, or failure modes. None has a sourced basis. They should come from delivery history.

**Naming.** Salesforce's own properties currently disagree. The pricing page sells "Revenue Cloud Growth" and "Revenue Cloud Advanced" [3]. The CPQ end-of-sale page calls the suite Agentforce Revenue Management and RCA the CPQ successor within it [1]. The developer guide says Revenue Cloud is now Revenue Management [5], and Trailhead still says Agentforce Revenue Management [7]. This document uses "Revenue Cloud Advanced" because it is the edition name and the name clients ask for, and it names capabilities by function. **(D/J)**

---

## Two structural findings

### 1. This module is an overlay

RCA requires a Sales Cloud, Service Cloud, or CRM license and is sold as an add-on [3]. Its product catalog serves direct, partner, and self-service channels [19], and other clouds use it through APIs [4]. Like Manufacturing Cloud, it is assembled on top of the core and other modules, not alongside them:

```
Core (sections 1–9 of the companion documents)
  + selected Sales Cloud capabilities (S)   accounts, opportunities, forecasting, analytics
  − S.4 Products, pricing, and quoting       replaced entirely by this module
  + Revenue Cloud capabilities (RV)          this document
  + CPQ migration overlay (M)                when moving from Salesforce CPQ or Salesforce Billing
```

**(D** for the license and channel facts, **J** for the structure.)

### 2. Configuration is data

In Sales and Service Cloud, almost everything a project builds is metadata. In RCA, much of what is configured is records: products, catalogs, attributes, classifications, bundles, selling models, price book entries, and rate card entries [15]. These are tied to metadata such as context definitions, pricing and qualification procedures, and decision tables [6][7]. Salesforce publishes a full deployment guide for moving both between orgs and states that there is no RCA-specific deployment tool [13]. After a deployment, decision tables must be refreshed, pricing data synced, and the product index rebuilt [14]. **(D)**

This is the main reason this module changes the core more than Service or Manufacturing did. Section 3.3 gains two packages, and 4 and 8 are widened. **(J)**

---

## How to read it

Structure, the four-package capability pattern, the `Type` and `Side` conventions, role codes, and gates are as defined in the companion documents. IDs in Part 1 continue the core numbering and are unique across the series. No ID here reuses one added by the Service or Manufacturing modules. Where a companion module already defines a package, it is widened, not duplicated. Work packages are named for what exists when the work is complete.

Like the Service module, some capabilities carry a fifth package (RV.n.5) for work that is not configuration, usually content or provisioning that the client owns.

---

# Part 1 — Changes to the core

| ID | Work package | Deliverable | Side | Basis |
|---|---|---|---|---|
| 2.1.6 | Revenue model baseline | How the client sells and charges: one-time, recurring, and usage revenue; ramps and renewals; direct, partner, and self-service channels | J | J. The product supports subscription, consumption, and hybrid models [22] and direct, partner, and self-service channels [19]. The baseline itself is delivery practice. |
| 2.2.6 | Pricing, approval, and finance policy requirements | Discount authority, approval thresholds, currencies, tax jurisdictions, legal entities, billing timing, and accounting treatment, stated as policy before design | J | J. Each of these is a configured object or setting in the product [6][9], so the policy must exist before configuration can start. |
| 3.1.2 | License and feature validation (widened) | Confirmation of edition (Growth or Advanced) and of each separately purchased component the client's contract includes | J | D/V. The editions differ in scope. Contract Lifecycle Management, Dynamic Revenue Orchestration, Invoice Management, and external user support are listed as available for purchase [3]. Revenue Cloud Billing is positioned as a separate product [1]. What billing capability Advanced includes on its own is V. |
| 3.1.6 | Revenue feature enablement plan | Which Revenue Settings are turned on, in what order, including the configurator engine, default pricing procedure and recipe, and discovery settings | P | D. The constraint engine is enabled in Revenue Settings [12]. The default pricing recipe and procedure are set in org settings [6]. The discovery context is selected in Product Discovery Settings [7]. RevenueManagementSettings is a metadata type [5]. |
| 3.2.2 | Persona-to-permission matrix (widened) | Includes the predefined billing roles and their permission sets, cloned where needed | P | D. Billing has nine predefined roles with prebuilt permission sets that can be cloned and customized [9]. Permission set licenses for other components are V. |
| 3.3.4 | Seed data process (widened) | Seeding that includes catalog, pricing, and rate data, run after every sandbox refresh | P | J/R. Catalog and pricing are records [15]. Practitioners report that Developer sandbox refreshes do not carry them [R8]. |
| 3.3.5 | Release calendar (widened) | Includes a review of each seasonal release against the configured solution | J | J. Winter '27 alone changed quoting limits, asset lifecycle behavior, and approvals [R1]. |
| 3.3.7 | Configuration-data deployment design | Global unique ID strategy, object deployment sequence, component activation and versioning approach, and choice of deployment tooling | P | D. Salesforce recommends a global unique ID on all objects from day one, publishes object deployment sequences, and states that there is no RCA-specific deployment tool [13]. |
| 3.3.8 | Post-deployment runbook | Repeatable steps after every deployment: refresh decision tables, sync pricing data, rebuild the product index, create elements the API cannot deploy, activate test users, then validate | P | D. Steps from [14]. Validation per scenario from [15]. |
| 4.1.7 | Catalog and pricing data load plan | Products, classifications, attributes, bundles, selling models, price book entries, and rate card entries loaded in dependency order | J | D. These are the data components of a catalog deployment [15]. |
| 4.1.8 | Asset and subscription creation strategy | Decision on how the installed base enters the system: generated from historical orders, or created directly | J | D. Both methods are documented [16]. |
| 5.1.6 | Finance and fulfillment system boundary | System of record for invoices, payments, the general ledger, tax, and fulfillment status | J | D/J. Billing data can be synchronized to an ERP, or Salesforce can act as the sub-ledger [22]. Tax can come from an external engine [9]. DRO calls external systems [8]. Choosing the boundary is J. |
| 5.2.x | Revenue interfaces (repeat per interface) | Typical instances: ERP (orders, invoices, journals), tax engine, payment gateway, fulfillment systems, usage data source | J | D/J. Each endpoint is documented [8][9][10][22]. The interface list per client is J. |
| 6.2.3 | Performance test results (widened) | Includes the largest expected quote and order, measured against the platform's large-transaction limit | P | R. Up to 15,000 lines per quote or order as of Winter '27 [R1]. |
| 6.2.7 | Price reconciliation | Price waterfall results matched against the legacy system or price list for a sample of real deals | J | D/J. Pricing procedures produce a price waterfall and can be simulated [6]. Reconciliation is how finance comes to trust them (J). |
| 6.2.8 | Lifecycle scenario results | Amendment, renewal, cancellation, and backdated change scenarios tested across contract terms | J | D/R. Lifecycle transactions are documented [4][5]. Backdating and time zone handling arrived in Winter '27 [R1]. |
| 8.1.3 | Rehearsed deployment package (widened) | Includes the configuration-data load and the 3.3.8 runbook, rehearsed against staging | P | D. From [13][14]. |
| 8.1.7 | In-flight transaction cutover rules | Rules for open quotes, unsubmitted orders, and orders mid-fulfillment at cutover | J | J. |
| 9.1.7 | First billing cycle validation | The first invoice run after go-live previewed and reconciled before invoices are sent | J | D/J. Invoice previews exist [9]. Holding the first run for reconciliation is J. |

## Adjustments to the Sales Cloud module

| Sales capability | Treatment | Basis |
|---|---|---|
| S.2 Account and contact management | Carries over. Billing profiles and legal entities attach to the account model, so design it once | D/J. Billing profiles hold customer billing details [9]. |
| S.3 Opportunity and pipeline | Carries over. The boundary with RV.5 is the quote-to-opportunity sync | R. A Flow-controlled sync of quote lines to the opportunity was added in Winter '27 [R1]. |
| S.4 Products, pricing, and quoting | **Removed.** Replaced by RV.1 to RV.6 | J. The Sales Cloud document already lists CPQ or Revenue Cloud as separate scope. |
| S.5 Forecasting | Carries over unchanged | J. |
| S.8 Analytics | Carries over. One KPI catalog (core 2.2.1) shared with RV.15 | J. |
| S.9 AI and agents | Merged with RV.16 under one non-human identity standard (core 3.2.5) | J. |

---

# Part 2 — Revenue Cloud module

## RV. Revenue Cloud capabilities

Each capability RV.n decomposes into Discover (RV.n.1), Design (RV.n.2), Build (RV.n.3), and Verify (RV.n.4), as in the companion documents. Build packages here include the configuration data the capability needs, loaded through the 3.3.7 design, not keyed by hand into each environment. **(J)**

Five capabilities carry a fifth package, because they depend on work that is not configuration:

| ID | Work package | Deliverable | Owner | Type | Side | Basis |
|---|---|---|---|---|---|---|
| RV.1.5 | Product and price data | Product master and price data supplied in the agreed load format, owned and approved by the client | SME | D | **C** | J |
| RV.7.5 | Clause and template content | Clauses, alternate clauses, and document templates approved by legal | SME | D | **C** | D/J. The clause library holds main and alternate clauses [11]; approval of content is J. |
| RV.10.5 | Usage data feed | A dependable source of usage records, in the agreed format and frequency | client IT | D | **C** | J |
| RV.12.5 | Tax engine provisioning | Tax engine account, configuration, and credentials ready for integration | client IT, SA | D | J | D/J. External tax engines are supported [9][22]. |
| RV.13.5 | Payment gateway provisioning | Gateway account, merchant configuration, and credentials ready for integration | client IT | D | **C** | D/J. Payment gateways are configured by the Payments Admin [9]. |

### Catalog and configuration

| ID | Capability | What the product provides | Design decisions | Documented cautions |
|---|---|---|---|---|
| RV.1 | Product catalog and product model | A shared catalog that every other component uses as its source of product data [7]. Catalogs containing categories; simple and bundled products; attributes; product classifications as templates for product variations. Setup runs in four stages: products and attributes, categories, bundles and offerings, then visibility and configuration rules [7]. Business APIs and metadata types for product specifications [5]. Selling models are part of catalog data [15][16]. Salesforce positions the attribute-based catalog as a way to reduce SKU proliferation [23]. Winter '27 adds custom attribute and category ordering and conversion of a simple product to a bundle (**R**) [R1]. **Basis: D** | Catalog and category structure by channel; classification and attribute strategy versus separate SKUs; bundle structure; selling models; ownership of catalog data. **Basis: J** | The catalog is data and is deployed by data load after its metadata [13][15]. The product index must be rebuilt after changes [14]. The list of selling model types is **V**. |
| RV.2 | Product discovery and qualification | Qualification and disqualification at product and category level, through four standard objects, decision tables built from predefined templates, and qualification rule procedures that are simulated, then activated [7]. A context definition, ProductDiscoveryContext, separates procedures from source objects and is also used by pricing procedures [7]. Composite Product Discovery APIs [5]. An indexed product feature with searchable, filterable, and language settings [15]. **Basis: D** | Which audiences and channels see which products; qualification criteria; index fields and languages. **Basis: J** | The product index is rebuilt after deployment [14]. Settings must point to the correct discovery context [7]. |
| RV.3 | Product configuration | Two engines: one based on the Business Rules Engine, and one constraint-based, where rules are written in Constraint Modeling Language (CML) or in a no-code Visual Builder that generates CML [12]. The constraint engine is enabled through a Revenue Settings option [12]. Third-party configurators are supported [12]. Configurator APIs serve any front end [5]. **Basis: D** | Which engine per product line; rule ownership and authoring standards; whether a third-party configurator is used. **Basis: J** | Both interfaces support the same rule types, but the CML editor allows more complex logic [12]. CML authoring is a staffing consideration (**J**). |

### Price and quote

| ID | Capability | What the product provides | Design decisions | Documented cautions |
|---|---|---|---|---|
| RV.4 | Pricing | Price books, price adjustments, pricing procedures, and pricing recipes [6]. Procedures run pricing elements in sequence, each passing its output to the next, for example list price, volume discount, attribute discount, manual discount, and aggregate price [6]. Pricing data is read through decision tables that map to the stored data [6]. The SalesTransactionContext context definition links pricing to quotes, orders, and assets and can be extended [6]. Simulation in a simplified or JSON mode produces a price waterfall [6]. Pricing APIs and invocable actions [5]. Compound uplifts for ramp deals in Winter '27 (**R**) [R1]. **Basis: D** | Price book strategy; adjustment types and their order; procedure design; context definition extensions; ramp deal handling. **Basis: J** | Pricing changes take effect after the pricing data sync, which populates the decision tables [6]. Sync and decision table refresh are required after every deployment [14]. |
| RV.5 | Quoting | Quote line editing with grouping, filtering, and sorting [4]. Business APIs to place, clone, or supplement a transaction, and a platform event after a quote save [5]. In Winter '27: up to 15,000 lines per transaction with heavy work in the background, line editor refresh after automation, and Flow-controlled quote-to-opportunity sync (**R**) [R1]. **Basis: D** except where marked | Quote structure and grouping; opportunity sync rules; large-deal handling; quote-to-order conversion; self-service and partner quoting in scope or not. **Basis: J** | None found. |
| RV.6 | Deal approvals | Advanced Approvals is listed in the developer guide and on the pricing page [3][5]. Winter '27 adds Slack notifications to groups and queues and approval delegation (**R**) [R1]. **Basis: D** for existence only | Approval matrix from core 2.2.6; delegation; notification channels. **Basis: J** | Delegation is reported to require Advanced Approvals and Agentforce, to turn off delegations set on user records, and to fail without an error if prerequisites are missing (**R**) [R3]. Packaging and setup are **V**. |

### Contract and order

| ID | Capability | What the product provides | Design decisions | Documented cautions |
|---|---|---|---|---|
| RV.7 | Contracts and document generation | Salesforce Contracts: contract types with their own lifecycles; a document template designer; a clause library with main and alternate clauses; version management; Microsoft 365 editing; contracts created from quotes, orders, or any object; AI generation of clauses and extraction of entities [4][11]. Winter '27 adds library clauses on quotes and clause merge tokens in templates (**R**) [R1]. **Basis: D** | Contract types and lifecycles; template set; clause library structure and ownership; Microsoft 365 in or out; licensed scope. **Basis: J** | Contract Lifecycle Management is listed as available for purchase [3]. Confirm under core 3.1.2. |
| RV.8 | Orders and fulfillment orchestration | Invocable actions to create and activate orders from quotes [5]. Dynamic Revenue Orchestrator decomposes commercial products into technical products and runs orchestration plans built from fulfillment step definitions, each with a step type, scope, and run-as user [8]. Step types include automated tasks through Flow, callouts to external systems, manual tasks, and pauses. Steps carry estimated durations and jeopardy thresholds [8]. Simple orders can skip decomposition [8]. **Basis: D** | Whether DRO is needed at all; technical product model; decomposition relationships; orchestration plans; external fulfillment systems; run-as users. **Basis: J** for the need, **D** for the elements | A step that needs permissions runs as a named user with sufficient permissions [8], which falls under core 3.2.5. DRO is listed as available for purchase, with freemium access [3]. |
| RV.9 | Asset lifecycle | A view of the installed base and recurring revenue, with amendments, renewals, and cancellations [4]. APIs and invocable actions to start each one [5]. Winter '27 adds backdated changes, asset time zones carried through lifecycle transactions, and price-only amendments (**R**) [R1]. **Basis: D** except where marked | Asset granularity; amendment, renewal, and cancellation policy; co-terming; backdating rules. **Basis: J** | Assets enter the system by one of two documented methods (core 4.1.8) [16]. |

### Usage and billing

| ID | Capability | What the product provides | Design decisions | Documented cautions |
|---|---|---|---|---|
| RV.10 | Usage and rating | Usage Management: anchor and pack products; usage resources, units of measure, and product usage resources as a junction; product usage grants with binding policies; wallets per account and resource; transaction journals for raw usage; usage summaries by methods such as sum or peak; ratable summaries that convert usage to charges [10]. Rate Management: rates, tier and volume discounts, rating procedures, and a rating waterfall [4][5]. Usage integrates with quoting, assets, and billing [10]. **Basis: D** | Anchor and pack design; resources and units; grants and binding targets; summary methods; rate cards; overage handling; usage data source. **Basis: D** for the elements, **J** for the source | Usage records arrive from outside the platform, which makes the feed (RV.10.5) and its interface (core 5.2.x) prerequisites (**J**). |
| RV.11 | Billing and invoicing | Billing policies set per product, in advance or in arrears; billing treatments and treatment items, including milestone billing; billing schedules and schedule groups; billing profiles; invoice previews; suspend and resume; invoice runs; credit memos for cancelled or amended invoices [9]. An order triggers a billing schedule [4]. Billing forecast in Winter '27 (**R**) [R1]. **Basis: D** | Advance or arrears by product; milestone billing; invoice run schedule; invoice templates; credit memo policy. **Basis: J** | Which of these come with Advanced on its own and which need Revenue Cloud Billing or Invoice Management is **V** [1][3]. |
| RV.12 | Tax | Tax policies assigned to order products and carried into billing schedules; tax treatments with fixed rates or rates from an external tax engine; legal entities defining tax registration, currencies, and reporting [9]. **Basis: D** | Engine or fixed rates; jurisdictions; legal entity structure. **Basis: J** | Each tax policy needs at least one tax treatment [9]. |
| RV.13 | Payments and collections | Payment methods and gateways; payment application, refunds, and adjustments; collection plans for overdue invoices; payment terms [9]. Automated payments across methods and gateways [22]. **Basis: D** | Gateways and methods; payment terms; collection plans and follow-up. **Basis: J** | None found. |
| RV.14 | Financial accounting | Accounting periods; chart of accounts; transaction journals in double entry; accounts receivable sub-ledger with the Financial Accounting feature; corporate currency equivalents and FX gain or loss with Advanced Currency Management [9]. Journal sync to an ERP, or Salesforce as the sub-ledger [22]. **Basis: D** | Sub-ledger or ERP sync (core 5.1.6); chart of accounts mapping; period close ownership. **Basis: J** | The sub-ledger needs the Financial Accounting feature [9]. Its licensing is **V**. |

### Cross-cutting

| ID | Capability | What the product provides | Design decisions | Documented cautions |
|---|---|---|---|---|
| RV.15 | Revenue analytics | Salesforce describes pricing analytics (discounts, price waterfall, margin), subscription analytics (ARR, MRR, churn, renewal rates), order analytics, and billing analytics, built on Tableau Next [19]. The pricing page lists Revenue Management Intelligence [3]. **Basis: D** | Packaged analytics or standard reports; KPI traceability per core 2.2.1. **Basis: J** | Licensing and data requirements are **V**. In a CPQ migration, CPQ reports must be rebuilt (M.7) [16]. |
| RV.16 | AI and agents | Natural-language quote creation with Agentforce for Revenue [17]. A Quote Management subagent configured in Agentforce Builder, with actions built on flows [18]. The API-first architecture lets customers build agents across quote-to-cash, including billing [24]. Winter '27 announcements extend quoting agents to buyer self-service, partner quoting, and renewal package assembly (**R**) [R7]. **Basis: D** except where marked | Agent use cases; grounding data; running-user permissions per core 3.2.5; guardrails; monitoring. **Basis: J**, unchanged from the companion documents | Agent prerequisites and licensing ("Agentforce Templates" on the pricing page [3]) are **V**. |

---

# Part 3 — CPQ migration overlay

Applies when the client runs Salesforce CPQ, Salesforce Billing, or both. It adds packages, and it removes none from the core or the module.

Context, all **D**: Salesforce CPQ is end of sale, not end of life. Existing customers can renew, add users, and keep support, and there is no forced migration. CPQ is in a maintenance phase without new features [1]. About 15% of RCA customers came from CPQ, and a typical migration runs three to six months from discovery to go-live [1]. Salesforce describes the move as a change to the system architecture, because the data models differ significantly [16].

| ID | Work package | Deliverable | Adds to | Side | Basis |
|---|---|---|---|---|---|
| M.1 | CPQ org assessment | Inventory and complexity rating of the CPQ and Billing configuration: products, bundles, rules, price logic, templates, custom code, integrations | 2.1 | P | D. Readiness assessment, including CPQ org complexity, is the first phase in Salesforce's guidance [16]. |
| M.2 | Migration path decision | Decision record choosing lift and shift, selective transformation, full rationalization, or a new business unit with CPQ kept as history | 2.3 | J | D. The four paths [2]. |
| M.3 | Rollout strategy (widened) | Decision record choosing big bang, pilot-first, bridge, or cohort-based rollout | 8.1.5 | J | D. The four strategies [2]. 8.1.5 is defined in the Service Cloud core; it is added here if Service is not in scope. |
| M.4 | Catalog and pricing rationalization backlog | Products, bundles, and price rules to simplify, merge, or retire before migration | 2.3.2 | J | D. Salesforce recommends simplifying catalogs and pricing logic as part of assessment [1]. |
| M.5 | CPQ-to-RCA mapping workbook | Object and field mapping from CPQ and Billing to Revenue Cloud, with transformation rules | 4.1.3 | J | D. Migration areas include products and attributes, bundles, selling models, price book entries, and billing data [16]. |
| M.6 | Custom logic disposition | A decision per custom rule, script, or integration: replaced by standard capability, rebuilt, or retired | Every RV.n.2 | P | D. Salesforce notes that tools do not replace design decisions on custom logic and integration remapping [16]. |
| M.7 | Report rebuild inventory | Reports and dashboards on CPQ objects, each with a Revenue Cloud replacement or a decision to retire | RV.15 | J | D. These must be recreated on Revenue Cloud objects [16]. |
| M.8 | Coexistence design | How CPQ and RCA run side by side during transition: which deals, contracts, and renewals live where | 8.1 | J | D/V. Coexistence is a topic in Salesforce's guidance [16], and the bridge strategy implies it [2]. Content is V. |
| M.9 | Open contract transition plan | Active CPQ contracts and subscriptions: migrated as assets, or left to renew into RCA | 4.1.8 | J | D/J. Bridge routes new business to RCA while CPQ contracts run to renewal [2]. |
| M.10 | Billing migration track | Open invoices, billing schedules, and payment history moved from Salesforce Billing, with reconciliation | 4 | J | D/J. The guidance covers Salesforce Billing users [16]. Scope per client is J. |
| M.11 | Migration tool evaluation (widened) | Assessment of migration accelerators against the M.5 workbook | 3.1.4 | J | D. Salesforce names Forsys RevRamp, IdeaHelix, and Prodly as evaluated tools [1]. |
| M.12 | CPQ license decision | Decision on keeping CPQ licenses during and after transition, with dates | 9.2.5 | **C** | D/V. Retaining the CPQ license is a planning topic in Salesforce's guidance [16]. Content is V. |

A Salesforce-built CPQ migration assistant has been reported as announced at Dreamforce 2026, targeted for December 2026 (**R**) [R4]. It was not found on any Salesforce page retrieved for this document. If it ships, it belongs in M.11. **(V)**

---

# Part 4 — Using the module

## Dependencies stated by the product

Read from product documentation, so all **D**:

- Every component uses the shared catalog (RV.1) [7], which makes catalog design the first design gate.
- Pricing (RV.4) depends on a context definition, decision tables, and a pricing data sync [6]. Discovery (RV.2) depends on a context definition and decision tables [7].
- Billing policies are set per product in the catalog [9], so RV.11 design reaches back into RV.1.
- A tax policy assigned to an order product carries into the billing schedule [9], so RV.12 depends on RV.8 order design.
- An order triggers a billing schedule [4], so RV.8 and RV.11 meet at order activation.
- Usage Management integrates with quoting, assets, and billing [10], so RV.10 touches RV.5, RV.9, and RV.11.
- Contracts can be created from quotes or orders [4][11].
- Fulfillment steps that need permissions run as named users [8], which brings RV.8 under core 3.2.5.

From these, a minimum coherent scope is RV.1, RV.4, RV.5, and order creation within RV.8, with the 3.3.7 and 3.3.8 deployment packages. Every other capability is separable. **(J)**

## Edition and capability map

| Edition or purchase | Headline scope [3] | Capabilities | Basis |
|---|---|---|---|
| Revenue Cloud Growth | Quoting and configurator, order capture, subscriptions | RV.1–RV.5, RV.8 (orders), RV.9 | D for scope, J for mapping |
| Revenue Cloud Advanced | Everything in Growth, plus contracts and orders, consumption and invoicing, AI and analytics | Adds RV.7, RV.10, RV.11, RV.15, RV.16 | D for scope, J for mapping; billing depth V |
| Purchased separately | Contract Lifecycle Management; Dynamic Revenue Orchestration; Invoice Management; External User Support | RV.7 (full), RV.8 (fulfillment), RV.11–RV.14, partner and self-service access | D for the list, J for mapping |
| Revenue Cloud Billing | Usage rating, invoicing, payments, collections [1] | RV.10–RV.14 | D for scope, V for overlap with the rows above |

Where RV.6 Deal approvals sits in this map is **V**. Use the client's order form, not this table, to fix scope under core 3.1.2.

## Gates

The gates are unchanged from the companion documents. The evidence for each widens:

| Gate | Added evidence |
|---|---|
| 2 Design sign-off | 2.2.6 policy requirements, 3.3.7 deployment design, RV.1.2 catalog design |
| 3 User acceptance | 6.2.7 price reconciliation, 6.2.8 lifecycle scenarios |
| 4 Go or no-go | 3.3.8 runbook rehearsed in 8.1.3, 8.1.7 in-flight rules, RV.1.5 data loaded and approved, M.8 coexistence design where migrating |
| 5 Hypercare exit | 9.1.7 first billing cycle validated |

Price reconciliation belongs at Gate 3 for the same reason knowledge content belongs at Gate 4 in the Service module. A pricing engine that finance does not trust has not been accepted, however many test scripts passed. **(J)**

## The client-side view

Client-owned work added by this module, for the assumptions section of a statement of work:

| ID | Client-owned package | Basis |
|---|---|---|
| RV.1.5 | Product and price data, owned and approved | J |
| RV.7.5 | Clause and template content approved by legal | J |
| RV.10.5 | Usage data feed | J |
| RV.13.5 | Payment gateway provisioning | J |
| 3.1.2 | Confirmation from the client's contract of edition and add-ons | D [3] |
| 6.2.7 | Sample of real deals and their legacy prices, for reconciliation | J |
| 9.1.7 | Finance sign-off on the first invoice run | J |
| M.12 | CPQ license decision, where migrating | D/V [16] |

## Verification register

Open items, in the order I would close them.

| # | Item | Affects | Where to check |
|---|---|---|---|
| 1 | Billing capability in Advanced alone versus Revenue Cloud Billing and Invoice Management | RV.11–RV.14, 3.1.2, edition map | Client order form, Salesforce account team |
| 2 | Licensing for non-quoting users such as finance, fulfillment, and approvers | 3.1.2, 3.2.2 | Account team |
| 3 | Permission set licenses by component, beyond billing | 3.2.2 | Help |
| 4 | Advanced Approvals packaging, and delegation prerequisites | RV.6 | Pricing detail, Winter '27 release notes |
| 5 | Winter '27 details marked R | RV.1, RV.5, RV.6, RV.9, RV.11, 6.2.3 | Winter '27 release notes |
| 6 | Selling model types | RV.1 | Help: Product Catalog Management |
| 7 | Financial Accounting feature licensing | RV.14 | Help, account team |
| 8 | Analytics licensing and data requirements | RV.15 | Help, account team |
| 9 | Agent prerequisites and licensing | RV.16 | Help, Agentforce documentation |
| 10 | Content of "Coexistence During Transition" and "Retain CPQ License" | M.8, M.12 | Help: Migrate to Revenue Cloud |
| 11 | Salesforce-built CPQ migration assistant | M.11 | Account team, release notes |
| 12 | Whether any component depends on OmniStudio | 3.1.2, staffing | Help |

## What remains for the author

Sizing tiers, effort shares, effort drivers, and failure modes are absent by design, as in the Manufacturing Cloud document. The **J** entries are where delivery experience should confirm, replace, or sharpen what is written here. The three most worth testing against real engagements are the minimum coherent scope, the placement of price reconciliation at Gate 3, and whether RV.11 to RV.14 stay four capabilities or collapse into fewer.

---

## Sources

### Salesforce-published

1. *Navigating the Future of Salesforce CPQ: Product End of Sale (Not End of Life)*. https://www.salesforce.com/sales/cpq/end-of-life/
2. *Go Beyond CPQ: CPQ migrations*. https://www.salesforce.com/sales/cpq/migrations/
3. *Revenue Cloud Pricing*. https://www.salesforce.com/sales/revenue-lifecycle-management/pricing/
4. Trailhead, *Revenue Lifecycle Management Foundations: Explore Revenue Lifecycle Management*. https://trailhead.salesforce.com/content/learn/modules/revenue-lifecycle-management-foundations/explore-revenue-lifecycle-management
5. *Revenue Management Developer Guide: Get Started with Revenue Management Developer Resources*. https://developer.salesforce.com/docs/atlas.en-us.revenue_lifecycle_management_dev_guide.meta/revenue_lifecycle_management_dev_guide/rlm_get_started.htm
6. Trailhead, *Revenue Cloud Design: Configure Pricing for Products*. https://trailhead.salesforce.com/content/learn/modules/revenue-cloud-design/configure-pricing-for-products
7. Trailhead, *Revenue Cloud Design: Set Up Your Product Offerings*. https://trailhead.salesforce.com/content/learn/modules/revenue-cloud-design/set-up-your-product-offerings
8. Trailhead, *Revenue Cloud Design: Manage Orders*, and *Dynamic Revenue Orchestrator Foundations*. https://trailhead.salesforce.com/content/learn/modules/revenue-cloud-design/manage-orders · https://trailhead.salesforce.com/content/learn/modules/dynamic-revenue-orchestrator-foundations/explore-order-orchestration
9. Trailhead, *Billing Basics in Revenue Cloud: Explore Billing Features and Roles*. https://trailhead.salesforce.com/content/learn/modules/billing-basics-in-revenue-cloud/explore-billing-features-and-roles
10. Trailhead, *Usage Management Foundations*. https://trailhead.salesforce.com/content/learn/modules/usage-management-foundations/explore-components-and-personas · https://trailhead.salesforce.com/content/learn/modules/usage-management-foundations/set-up-and-sell-products
11. Trailhead, *Salesforce Contracts Foundations: Dive into Salesforce Contracts Capabilities*. https://trailhead.salesforce.com/content/learn/modules/salesforce-contracts-foundations/dive-into-salesforce-contracts-capabilities
12. Trailhead, *Product Configuration with Revenue Cloud*. https://trailhead.salesforce.com/content/learn/modules/product-configuration-with-revenue-cloud/explore-product-configurator-with-constraint-rules-engine · https://trailhead.salesforce.com/content/learn/modules/product-configuration-with-revenue-cloud/use-product-configurator-with-business-rules-engine
13. *Revenue Management Developer Guide: Revenue Management Deployment*. https://developer.salesforce.com/docs/atlas.en-us.revenue_lifecycle_management_dev_guide.meta/revenue_lifecycle_management_dev_guide/deployment_overview.htm
14. *Revenue Management Developer Guide: Post-Deployment Steps*. https://developer.salesforce.com/docs/atlas.en-us.revenue_lifecycle_management_dev_guide.meta/revenue_lifecycle_management_dev_guide/post_deployment_steps.htm
15. *Revenue Management Developer Guide: Deployment Scenarios*. https://developer.salesforce.com/docs/atlas.en-us.revenue_lifecycle_management_dev_guide.meta/revenue_lifecycle_management_dev_guide/deployment_scenarios.htm
16. Salesforce Help, *Migrate to Revenue Cloud*. https://help.salesforce.com/s/articleView?language=en_US&id=ind.rev_data_migration.htm&type=5
17. Salesforce News, *Salesforce Launches Agentforce for Revenue*. https://www.salesforce.com/news/stories/agentforce-for-revenue-announcement/
18. Trailhead, *Quick Start: Build Your First Agentforce Quoting Agent*. https://trailhead.salesforce.com/content/learn/projects/quick-start-build-an-agent-to-create-quotes-fast/build-your-first-agentforce-quoting-agent
19. *Revenue Cloud: A Complete Guide*. https://www.salesforce.com/sales/revenue-lifecycle-management/revenue-cloud/
22. *Revenue Cloud Billing* product pages (US, EU, Canada, and Australia editions of the page). https://www.salesforce.com/sales/revenue-cloud-billing/
23. *Revenue Cloud* product page. https://www.salesforce.com/products/cpq/
24. Salesforce News (UK), Revenue Cloud Summer '25 announcement. https://www.salesforce.com/uk/news/?p=72592

### Third-party (basis R)

- R1. The Cloud Update, *Revenue Cloud Winter '27: Interactive Release Guide* (links each feature to its official release note). https://thecloudupdate.co/winter-27-revenue-cloud/
- R3. Grazitti, *Salesforce Winter '27: The Complete Guide*. https://www.grazitti.com/blog/salesforce-winter-release-27-the-complete-guide/
- R4. Kugamon, *Salesforce CPQ End-of-Sale Timeline (2026)*. https://www.kugamon.com/migrate/reference/salesforce-cpq-end-of-sale-timeline/
- R7. KVP Corp, *Salesforce Winter '27 Release Overview*. https://kvpcorp.com/blog/salesforce-winter-27-release
- R8. Trailblazer Community thread on managing RCA configuration data across sandboxes. https://trailhead.salesforce.com/trailblazer-community/feed/0D5KX00000pQM4G0AW

Source numbers match the companion research brief. Sources 20, 21, R2, R5, and R6 from the brief are not cited here.

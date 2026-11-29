# A Reference Work Breakdown Structure for Salesforce Field Service Implementations

*An overlay module on the shared delivery core, sourced to Salesforce documentation*

Version 1.0 · November 2026 · checked against the Winter '27 release
Companions: *Reference WBS for Sales Cloud Implementations* v1.0, *Reference WBS for Service Cloud Implementations* v1.0, *Reference WBS for Manufacturing Cloud Implementations* final draft, *Reference WBS for Revenue Cloud Advanced Implementations* v1.0, and the *Field Service Data Load Templates* workbook

---

## Why this document is built differently

A service implementation replaces a running contact center. A field service implementation replaces a running dispatch operation, and it adds two things the contact center never had: travel and devices. Every appointment has a location, a duration, a set of skills, often a list of parts, and a technician who may be out of signal when the schedule changes. The scheduling engine decides who goes where, and it can only decide well from accurate reference data: territories, working hours, skills, home bases and job durations. Most of that data belongs to the client.

This document follows the same rule as the Manufacturing Cloud and Revenue Cloud documents: every statement about the product is traced to a source, and anything that is not is labelled.

| Code | Meaning |
|---|---|
| **D** | Documented in a Salesforce-published source. Numbers in brackets identify the source. |
| **R** | Reported by a third party. Sources prefixed R. |
| **J** | Implementation judgment: work that follows from how projects are delivered, not from a product document. |
| **W** | Taken from the companion *Field Service Data Load Templates* workbook, which records a load sequence already worked out for a field inspection use case. |
| **V** | To be verified. Listed in the verification register. |

As in the Manufacturing and Revenue Cloud documents, this one gives no sizing tiers, effort shares or failure modes. None has a sourced basis. They should come from delivery history.

**Naming.** Salesforce currently calls the product "Field Service and Operations" on its pricing page and data model gallery [1][2], and "Agentforce Field Service and Operations" in Trailhead [5]. The mobile app is still the Field Service mobile app [9]. This document uses "Field Service" and names capabilities by function. **(D/J)**

---

## Two structural findings

### 1. This module is an overlay on Service

Field Service requires at least one Service Cloud user license [1]. Its work orders sit beside cases, accounts and assets, and they reuse the customer and asset model. A Field Service implementation is assembled like this:

```
Core (sections 1–9 of the companion documents)
  + selected Service Cloud capabilities (SV)   customer and asset model, case management, knowledge
  + Field Service capabilities (FS)            this document
  + optionally Manufacturing (MF) or Revenue Cloud (RV) capabilities, where warranty, inventory or quoting overlap
```

**(D** for the license prerequisite, **J** for the structure.)

### 2. Field Service has three parts, and one of them keeps its configuration as records

Salesforce describes Field Service as three parts that work together: the core features, scheduling and optimization delivered through a managed package, and the mobile app [5][6]. Core features can be adopted first, with the managed package and mobile app added later [6]. **(D)**

The managed package stores scheduling policies, scheduling policy work rules and service objectives in its own custom objects. The package ships triggers on each of them [11]. **(D)** Practitioners report that this configuration has to be moved between orgs as data, not deployed as metadata, and deployment tool vendors publish data templates for it [R4][R5]. **(R)** This is the same pattern found in Revenue Cloud, and it needs its own core package (3.3.9). **(J)**

---

## How to read it

Structure, the four-package capability pattern, the `Type` and `Side` conventions, role codes and gates are as defined in the companion documents. IDs in Part 1 continue the core numbering and are unique across the series. No ID here reuses one added by the Service, Manufacturing or Revenue Cloud modules. Where a companion module already defines a package, it is widened, not duplicated. Work packages are named for what exists when the work is complete.

Like the Service and Revenue Cloud modules, some capabilities carry a fifth package (FS.n.5) for work that is not configuration, usually reference data or provisioning that the client owns.

**Roles added by this module.** DISP is the dispatcher, client-side. TECH is the mobile worker or technician, client-side. FSA is a Field Service consultant with scheduling and optimization experience, partner-side. **(J)** Salesforce's own role descriptions name the admin, the agent who takes requests, the dispatcher and the mobile worker [6]. **(D)**

---

# Part 1 — Changes to the core

| ID | Work package | Deliverable | Side | Basis |
|---|---|---|---|---|
| 2.1.7 | Field operations baseline | Job volumes by type and region, travel patterns, first-time fix rate, crew and contractor mix, current scheduling method | J | J. The scheduling engine is tuned against KPIs such as travel time and worker utilization [5]; the baseline gives them starting values. |
| 2.2.7 | Scheduling objectives | Business priorities stated in the order they matter, for example same-day response, travel reduction, preferred technician, skill match | J | D/J. Scheduling policies are built from work rules, which decide who can do a job, and weighted service objectives, which rank who should [3][4]. The priorities have to exist before the weights can be set. |
| 3.1.2 | License and feature validation (widened) | Confirmation of the license mix (Dispatcher, Technician, Contractor Plus, or a Field Service+ edition) and of each add-on in scope | J | D/V. At least one Service Cloud license is required; technicians and contractors need at least one Dispatcher to use the scheduling tool; Dispatcher and Technician licenses can't be used for contact center or case management [1]. Scheduling feature availability by edition is V [1]. |
| 3.1.7 | Field Service enablement plan | Field Service turned on, managed package and mobile connected app package installed, package permission sets created, scheduling engine selected | P | D. Field Service is enabled in Setup [7]; the managed package is installed and its permission sets are created from its own settings tab [7]; the connected app package supports the mobile app [8]; Enhanced Scheduling and Optimization is a Field Service setting [12]. |
| 3.2.2 | Persona-to-permission matrix (widened) | Includes Field Service permission set licenses and the package's dispatcher, resource and admin permission sets | P | D. Field Service ships permission set licenses for dispatcher and mobile access [20], and the managed package creates dispatcher, resource and agent permission sets [7]. |
| 3.2.9 | Field workforce access model | Service resource record sharing, dispatcher visibility by territory, and contractor access where in scope | P | D. Mobile workers need access to their own service resource record [8]; dispatchers see only the territories they manage [7]; Contractor Plus includes a contractor portal [1]. |
| 3.3.4 | Seed data process (widened) | Seeding that includes operating hours, territories, skills, work types, resources and scheduling configuration, run after every sandbox refresh | P | W/J. The companion workbook gives the dependency order for this data. |
| 3.3.9 | Scheduling configuration deployment | Method, tooling and sequence for moving scheduling policies, work rules and service objectives between orgs as records | P | D/R. These live in managed package custom objects [11]; practitioners move them as data [R4][R5]. |
| 4.1.9 | Field reference data load plan | Load sequence and owners for users, permission assignments, operating hours, time slots, territories, skills, work types, skill requirements, resources, territory members, resource skills and work plan templates | J | W. Fourteen-step sequence in the companion workbook, reproduced in Part 3. |
| 4.1.10 | Open work transition plan | Rules for work orders and appointments in flight at cutover: complete in legacy, migrate unscheduled, or re-create | J | J. |
| 5.1.8 | Field systems boundary | System of record for parts and stock, asset telemetry, payments taken in the field, and contractor systems | J | D/J. Technician licenses include in-field payments [1]; Connected Assets and Asset Service Lifecycle Management are separate add-ons [1]. The boundary is J. |
| 6.2.9 | Scheduling scenario results | Test work orders scheduled under each policy in scope, with outcomes checked against the 2.2.7 objectives | J | W/J. The workbook's WorkOrder tab is test data for scheduling scenarios and UAT. |
| 6.2.10 | Offline field test results | Mobile scenarios run with no connectivity, including what was and wasn't primed | J | D. Offline priming is best effort, and the app shows a status or an error when something needed wasn't primed [10]. |
| 7.2.6 | Technician mobile enablement | Technicians able to run a day's work on the device, trained on their own routes, not in a classroom only | J | J. |
| 8.1.8 | Device and app readiness | Devices provisioned, app installed and signed in, offline data primed, for every technician before day one | J | J. |
| 9.1.8 | Scheduling tuning | Policy weights and work rules reviewed against the 2.1.7 baseline until KPIs stabilize | LOE · J | J. |

## Adjustments to the Service Cloud module

| Service capability | Treatment | Basis |
|---|---|---|
| SV.1 Customer and asset model | Carries over. Work orders, maintenance plans and inventory all hang off accounts, locations and assets, so design them once | D/J. Inventory locations can be linked to accounts and territories [13]. |
| SV.2 Case management | Carries over. The boundary is when a case becomes a work order | J. |
| SV.6 Routing and workload | Does not apply to field work. Omni-Channel routes cases to agents; the scheduling engine assigns appointments to mobile workers | J. |
| SV.8 Knowledge | Carries over. Technicians read articles in the field | D. The mobile app lets workers view knowledge to complete tasks [6]. |
| SV.12 AI and agents | Merged with FS.15 under one non-human identity standard (core 3.2.5) | J. |

---

# Part 2 — Field Service module

## FS. Field Service capabilities

Each capability FS.n decomposes into Discover (FS.n.1), Design (FS.n.2), Build (FS.n.3) and Verify (FS.n.4), as in the companion documents.

Four capabilities carry a fifth package, because they depend on work that is not configuration:

| ID | Work package | Deliverable | Owner | Type | Side | Basis |
|---|---|---|---|---|---|---|
| FS.2.5 | Workforce reference data | Technicians, home bases, territories, working hours and skills supplied and approved, in the workbook format | SME, DISP | D | **C** | W/J |
| FS.5.5 | Device provisioning | Devices, mobile device management and app distribution ready for every technician | client IT | D | **C** | J |
| FS.6.5 | Checklist content | Work step wording, order and required evidence approved by the operations owner | SME | D | **C** | J |
| FS.7.5 | Stock and location data | Inventory locations, vans and opening stock counts supplied and reconciled | SME | D | **C** | J |

### Work and workforce

| ID | Capability | What the product provides | Design decisions | Documented cautions |
|---|---|---|---|---|
| FS.1 | Work order management | Work orders and work order line items, each able to carry work plans, work steps, service reports and notes [14]. Work types standardize jobs with an estimated duration and an option to create the service appointment automatically [12][W]. Work orders and line items inherit their work type's products required [13]. **Basis: D** | Work type catalog; when a case or an asset becomes a work order; line item use; auto-created appointments or manual. **Basis: J** | When Field Service is on, Work Orders cannot be turned off [12]. |
| FS.2 | Workforce and territory model | Service resources of technician or crew type linked to users; hierarchical service territories with operating hours; territory membership as primary, secondary or relocation, with a home-base address; time slots by day; skills with levels, required by work types and held by resources [W][2]. **Basis: D/W** | Territory hierarchy and boundaries; one operating hours pattern per working pattern and time zone; skill catalog and levels; primary and secondary coverage; crews or individuals. **Basis: J** | Parent territories must be loaded before child territories, and the Skill object is hidden in Data Loader unless all objects are shown [W]. |
| FS.3 | Scheduling and optimization | Scheduling policies built from work rules, which pass or fail candidates, and service objectives, which rank them by weight [3][4]. Three work rules are mandatory: Service Resource Availability, Earliest Start Permitted and Due Date Match Time [3]. Standard policies, such as Customer First, can be cloned and customized [4]. Optimization runs globally, by resource schedule, in-day and through the Reshuffle action [3]. Enhanced Scheduling and Optimization is a separate engine setting [12]. **Basis: D** | Which policies, and when dispatchers switch between them; work rules per policy; objective weights; optimization horizons and timing; engine choice. **Basis: J** | Reported as the default engine for new orgs since Summer '23, with existing orgs moving by territory (**R**) [R2]; confirm for the client's org (**V**). A Scheduling Console with routes and utilization was announced for Winter '27 (**R**) [R3]. |
| FS.4 | Dispatch | A dispatcher console with appointment lists, scheduling actions, a resource availability chart and an interactive map [5]. Dispatchers are assigned to territories and see only those [7]. Rule violations are flagged on the Gantt for the dispatcher to resolve [3]. **Basis: D** | Dispatcher-to-territory assignment; Gantt filters and palettes; manual override policy; emergency dispatch. **Basis: J** | Technicians and contractors need at least one Dispatcher license in the org [1]. |
| FS.10 | Time, shifts and capacity | Data models for resource time management, shift management, and service territory management and resource availability [2]. Frontline Workforce Management is a separately priced product with demand forecasting, capacity planning and a shift scheduling agent [1]. **Basis: D** | Shifts or operating hours as the availability source; absence handling; time sheet use; whether capacity planning is in scope. **Basis: J** | Capacity planning that converts forecast workload into headcount was reported in Winter '27 (**R**) [R6]. |
| FS.12 | Contractors | Contractor Plus licenses with a contractor portal and mobile access [1]. **Basis: D** | Which work goes to contractors; portal or mobile; how contractor capacity is scheduled. **Basis: J** | A full contractor site is an Experience Cloud module (**J**). |

### Execution in the field

| ID | Capability | What the product provides | Design decisions | Documented cautions |
|---|---|---|---|---|
| FS.5 | Mobile worker experience | The Field Service mobile app, built offline first with data priming and offline actions [9]. Workers capture photos and the customer's signature and update van inventory on site [15]. Custom mobile experiences and Lightning Web Components can run offline in the app [1][10]. Data Capture forms launch from work steps [R7]. **Basis: D** | Which objects and records are primed; app branding and actions; custom components; push notifications. **Basis: J** | Priming is best effort [10]. Some objects, such as Task, are not primed for offline use when added to a briefcase [16]. Flows in the mobile app moving to a native architecture was reported in Winter '27 (**R**) [R6]. |
| FS.6 | Work plans and guided execution | Work plan templates made of reusable work step templates in a set order, applied to work orders by work plan selection rules [W][17]. Standard actions add, generate and delete work plans and work steps; by default a work order can carry up to 100 generated work plans [18]. **Basis: D** | Checklist per work type; reusable steps; selection rule criteria; evidence required at each step. **Basis: J** | Selection rules link checklists to work types after the templates are loaded [W]. |
| FS.7 | Inventory and parts | Product items as stock of a product at an inventory location; products required on work types, work orders and line items; products consumed; product requests, transfers and shipments between locations; return orders [13]. Product item quantities update automatically as stock is transferred or consumed [13]. **Basis: D** | Which locations hold stock (warehouses, vans); system of record for stock (core 5.1.8); serialized or not; replenishment and returns. **Basis: J** | Products consumed must reference a product item to decrement stock [13]. The inventory objects are the same ones Manufacturing Cloud's MF.12 uses, so the boundary needs one decision (**J**). |
| FS.8 | Preventive maintenance | Maintenance plans for assets, with calendar-based, usage-based and criteria-based maintenance work rules, that generate work orders and appointments automatically [14][19]. **Basis: D** | Which assets are on plans; rule type per plan; generation horizon. **Basis: J** | Generated work orders inherit the work type's date and duration settings [14]. |
| FS.9 | Service reports and completion | Service report templates [6]; signature capture on site [15]; work completion status values configured in Field Service settings [12]. **Basis: D** | Report templates by work type; signature rules; status model. **Basis: J** | None found. |

### Customer, asset and intelligence

| ID | Capability | What the product provides | Design decisions | Documented cautions |
|---|---|---|---|---|
| FS.11 | Customer appointment experience | Appointment Booking among the scheduling features [1]; Appointment Assistant as an add-on [1]. A Customer Outreach Scheduling agent for rebooking, reminders and confirmations was reported in Winter '27 (**R**) [R6]. **Basis: D** except where marked | Self-booking channels; arrival windows; reminders; rebooking rules. **Basis: J** | Edition mapping for booking features is V [1]. |
| FS.13 | Asset service and warranty | Data models for preventive maintenance, product service campaigns and warranty management sit in the Field Service gallery [2]. Asset Service Lifecycle Management and Connected Assets are add-ons [1]. **Basis: D** | Warranty and campaign ownership; telemetry in or out. **Basis: J** | The same capabilities appear in Manufacturing Cloud (MF.11, MF.13, MF.14). On an engagement with both, decide once which module owns them (**J**). |
| FS.14 | Field analytics | Field Service Intelligence and Operations Home are listed among the scheduling and optimization features [1]. **Basis: D** | KPI traceability per core 2.2.1; travel, utilization and first-time fix reporting. **Basis: J** | Which editions include them is V [1]. |
| FS.15 | AI and agents | Agentforce for Field Service is an add-on, included in Field Service Max [1]. The scheduling agent consumes Flex Credits, included in some editions and purchased in others [1]. **Basis: D** | Agent use cases; running-user permissions per core 3.2.5; guardrails; credit budget. **Basis: J** | Agent prerequisites and credit consumption rates are V. |

---

# Part 3 — Using the module

## Reference data load sequence

Salesforce documents the objects and how they relate [2][13]. The companion workbook turns that into a working load order, with one tab per object and API field names as headers so each tab maps directly in Data Loader. **(W)**

| Step | Object | Depends on | Notes from the workbook |
|---|---|---|---|
| Before | User, PermissionSet | — | Reference only: export Ids for technicians, dispatchers and the Field Service permission sets |
| 1 | PermissionSetAssignment | User, PermissionSet | Gives each user their Field Service license and permissions |
| 2 | OperatingHours | — | One record per working-hours pattern and time zone |
| 3 | TimeSlot | OperatingHours | One row per day per operating hours record |
| 4 | ServiceTerritory | OperatingHours | Parents first, then children; use state and country codes if those picklists are on |
| 5 | Skill | — | Visible in Data Loader only with all objects shown |
| 6 | WorkType | — | Duration and auto-created appointment set here |
| 7 | SkillRequirement | WorkType, Skill | Links required skills to work types |
| 8 | ServiceResource | User | Technician type, optimization-capable flag |
| 9 | ServiceTerritoryMember | ServiceResource, ServiceTerritory | Primary, secondary or relocation; address is the home base |
| 10 | ServiceResourceSkill | ServiceResource, Skill | Skill level and effective dates |
| 11 | WorkPlanTemplate | — | One per checklist |
| 12 | WorkStepTemplate | — | Steps reused across checklists |
| 13 | WorkPlanTemplateEntry | WorkPlanTemplate, WorkStepTemplate | Puts steps in order; selection rules follow |
| 14 | WorkOrder | WorkType, ServiceTerritory, Account, Asset | Test data for scheduling scenarios and UAT |

Each insert's success file supplies the Ids the next tabs need. The workbook fills later Id columns by formula. **(W)** This sequence is the core of packages 4.1.9 and 3.3.4. Scheduling policies, inventory locations and maintenance plans are not in it yet and would extend it (**J**).

## Dependencies stated by the product

- FS.2 must exist before FS.3 can schedule anything: availability comes from operating hours and territory membership, and the Service Resource Availability work rule is mandatory [3][W]. **(D)**
- Work types (FS.1) carry duration, skill requirements and products required, so they feed FS.2, FS.3 and FS.7 at once [13][W]. **(D)**
- Work plans (FS.6) attach to work orders through selection rules, so FS.1 is designed first [17][W]. **(D)**
- Maintenance plans (FS.8) generate work orders from work types [14]. **(D)**
- FS.4 needs at least one Dispatcher license, and FS.5 needs Technician licenses [1][9]. **(D)**

From these, a minimum coherent scope is FS.1, FS.2, FS.3, FS.4 and FS.5, with the 3.1.7, 3.3.9 and 4.1.9 packages. Every other capability is separable. **(J)**

## Edition and capability map

| Edition [1] | Headline scope | Capabilities |
|---|---|---|
| Dispatcher | AI scheduling and route optimization, field visibility, job assignment | FS.3, FS.4 |
| Technician | Offline work order access, quoting and in-field payments, custom mobile experiences | FS.5, FS.6, FS.9 |
| Contractor Plus | Contractor portal and mobile access | FS.12 |
| Field Service+ Core | Dispatcher and Technician, plus selling and service tools | FS.1–FS.9 |
| Field Service+ Advanced | Core, plus Field Service Intelligence | Adds FS.14 |
| Field Service Max | Advanced, plus Agentforce, Visual Remote Assistant, Asset Service Lifecycle Management, Connected Assets | Adds FS.13, FS.15 |
| Frontline Workforce Management | Demand forecasting, capacity planning, shift scheduling agent | FS.10 (capacity) |

**Basis:** D for headline scope, J for the mapping. The pricing page's scheduling feature table does not map cleanly to editions, so confirm with the account team (**V**).

## Gates

The gates are unchanged from the companion documents. The evidence for each widens:

| Gate | Added evidence |
|---|---|
| 2 Design sign-off | 2.2.7 scheduling objectives, FS.3.2 policy design, 3.3.9 deployment method |
| 3 User acceptance | 6.2.9 scheduling scenarios, 6.2.10 offline field tests |
| 4 Go or no-go | FS.2.5 workforce data loaded and approved, FS.5.5 and 8.1.8 devices ready, 4.1.10 open work transition |
| 5 Hypercare exit | 9.1.8 scheduling KPIs stable against the 2.1.7 baseline |

A field go-live fails first at the edges of the schedule: a technician missing from a territory, a home base in the wrong city, a work type with the wrong duration. Each of these comes from reference data, which is why FS.2.5 sits at Gate 4. **(J)**

## The client-side view

| ID | Client-owned package | Basis |
|---|---|---|
| FS.2.5 | Workforce reference data: technicians, home bases, territories, hours, skills | W/J |
| FS.5.5 | Devices, mobile device management and app distribution | J |
| FS.6.5 | Checklist content approved by operations | J |
| FS.7.5 | Inventory locations and opening stock counts | J |
| 2.2.7 | Scheduling objectives in priority order, signed off by the operations owner | J |
| 3.1.2 | Confirmation of the license mix, including at least one Dispatcher | D [1] |
| 7.2.6 | Technicians released from routes for mobile training | J |

## Combining with other modules

| Shared concern | Field Service | Other module | Resolution |
|---|---|---|---|
| Customer and asset model | FS.1, FS.8 | SV.1 | Design once; work orders, plans and inventory all hang off accounts, locations and assets |
| Warranty, campaigns, asset lifecycle | FS.13 | MF.11, MF.13, MF.14 | One owner per capability on a combined engagement |
| Inventory and depot repair | FS.7 | MF.12 | One inventory model; Manufacturing already flags this boundary |
| Quoting and payments in the field | FS.5 | RV.5, RV.13 | Decide whether technician quotes run through Revenue Cloud or stay in Field Service |
| AI and agents | FS.15 | SV.12, RV.16 | One non-human identity standard (core 3.2.5) |

## Verification register

| # | Item | Affects | Where to check |
|---|---|---|---|
| 1 | Edition mapping for Appointment Booking, Field Service Intelligence, Operations Home and Salesforce Maps Advanced | 3.1.2, FS.11, FS.14 | Account team |
| 2 | Whether the client's org runs Enhanced Scheduling and Optimization, and the transition path if not | FS.3 | Org settings, Help |
| 3 | Recommended method for deploying scheduling configuration between orgs | 3.3.9 | Help, partner tooling |
| 4 | Winter '27 details marked R: Scheduling Console, native mobile flows, capacity planning, Customer Outreach Scheduling agent | FS.3, FS.5, FS.10, FS.11 | Winter '27 release notes |
| 5 | Offline priming limits for the client's data volumes | FS.5, 6.2.10 | Help, mobile offline guide |
| 6 | Agentforce for Field Service prerequisites and Flex Credit consumption | FS.15 | Help, account team |
| 7 | Ownership of warranty and inventory when Manufacturing Cloud is also in scope | FS.7, FS.13 | Architecture decision |

## What remains for the author

Sizing tiers, effort shares, effort drivers and failure modes are absent by design. The **J** and **W** entries are where delivery experience should confirm or sharpen what is written here. The workbook is the strongest piece of delivery evidence in this document, and extending it to scheduling policies, inventory and maintenance plans would close package 3.3.9 with the same precision as 4.1.9.

---

## Sources

### Salesforce-published

1. *Field Service and Operations Pricing*. https://www.salesforce.com/service/field-service-management/pricing/
2. *Data Model Gallery: Field Service and Operations*. https://developer.salesforce.com/docs/platform/data-models/guide/field-service-category.html
3. Trailhead, *Field Service Scheduling Basics: Examine Scheduling Policies*. https://trailhead.salesforce.com/content/learn/modules/field-service-lightning-scheduling-basics/examine-scheduling-policies
4. Trailhead, *Field Service Scheduling Basics: Customize a Scheduling Policy*. https://trailhead.salesforce.com/content/learn/modules/field-service-lightning-scheduling-basics/customize-a-scheduling-policy
5. Trailhead, *Field Service Scheduling Basics: Explore Scheduling*. https://trailhead.salesforce.com/content/learn/modules/field-service-lightning-scheduling-basics/explore-scheduling
6. Trailhead, *Field Service Basics: Get Started with Salesforce Field Service*. https://trailhead.salesforce.com/content/learn/modules/field_service_basics/field_service_basics_intro
7. Trailhead, *Install the Field Service Managed Package* (Install the Managed Package; Build Your Team). https://trailhead.salesforce.com/content/learn/projects/install-the-field-service-lightning-managed-package/install-the-field-service-lightning-experience-managed-package · https://trailhead.salesforce.com/content/learn/projects/install-the-field-service-lightning-managed-package/build-your-team
8. Trailhead, *Field Service Mobile: Set Up a Mobile Worker*. https://trailhead.salesforce.com/content/learn/modules/field-service-mobile/set-up-a-mobile-worker
9. *Salesforce Field Service* mobile app listing. https://apps.apple.com/us/app/field-service-lightning/id1163307568
10. *Mobile and Offline Developer Guide: Considerations for Field Service Mobile App*, and *Resources Not Primed*. https://developer.salesforce.com/docs/atlas.en-us.mobile_offline.meta/mobile_offline/considerations_app_sfs.htm
11. *Field Service Developer Guide: Field Service Custom Triggers*. https://developer.salesforce.com/docs/service/field-service-dev/guide/fsl-dev-custom-triggers.html
12. *Metadata API Developer Guide: FieldServiceSettings*. https://developer.salesforce.com/docs/atlas.en-us.264.0.api_meta.meta/api_meta/meta_fieldservicesettings.htm
13. *Field Service Developer Guide: Inventory Management Data Model*. https://developer.salesforce.com/docs/service/field-service-dev/guide/fsl-dev-soap-inventory.html
14. Trailhead, *Field Service Maintenance: Generate Work Orders*. https://trailhead.salesforce.com/content/learn/modules/field_service_maint/field-service-generate-work-orders
15. Trailhead, *Field Service Mobile: Access Your Office on Your Phone*. https://trailhead.salesforce.com/content/learn/modules/field-service-mobile/access-your-office-on-your-phone
16. *Field Service Developer Guide: Considerations for LWC Offline in the Field Service Mobile App*. https://developer.salesforce.com/docs/atlas.en-us.field_service_dev.meta/field_service_dev/sfs_gs_lwc_considerations.htm
17. *Object Reference: WorkPlanSelectionRule*. https://developer.salesforce.com/docs/atlas.en-us.254.0.object_reference.meta/object_reference/sforce_api_objects_workplanselectionrule.htm
18. *Actions Developer Guide: Work Plan and Work Step Actions*. https://developer.salesforce.com/docs/atlas.en-us.264.0.api_action.meta/api_action/actions_obj_workplan.htm
19. Trailhead, *Field Service Maintenance: Create Maintenance Plans*. https://trailhead.salesforce.com/content/learn/modules/field_service_maint/field_service_maint_plan
20. Salesforce Admins blog, *Have Field Operations? Set Up Field Service Lightning* (2017; license names may have changed since, see verification item 1). https://admin.salesforce.com/field-operations-set-field-service-lightning

### Third-party (basis R)

- R2. Field Service capabilities summary (practitioner site). https://fernando-fernandez.github.io/Capabilities/FScapabilities2.html
- R3. Diabsolut, *Salesforce Winter '27 Release: Field Service and Operations Features Demo*. https://vimeo.com/1233591516
- R4. Gearset, *Field Service Lightning (FSL) Templates*. https://docs.gearset.com/en/articles/5321110-field-service-lightning-fsl-templates
- R5. Trailblazer Community threads on moving Field Service settings between orgs. https://trailhead.salesforce.com/trailblazer-community/feed/0D53A00004FNm7NSAT
- R6. Adaptal, *Salesforce Winter '27: Top 10 Features and Rollout FAQ*, and Siriikon, *Salesforce Winter '27: The Release Highlights*. https://adaptal.com.au/article-salesforce-winter-2027.html · https://siriikon.com/2026/10/salesforce-winter-27-the-release-highlights-that-matter-for-your-business/
- R7. *Salesforce Field Service* app release notes, version 256 (Data Capture forms from work steps). https://apps.apple.com/us/app/field-service-lightning/id1163307568

### Companion workbook (basis W)

- W. *Field Service Data Load Templates* (Excel workbook, 17 tabs: load order, reference exports, and one tab per object from PermissionSetAssignment to WorkOrder).

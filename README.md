# ReFeed: design package (DBIZ2 Group D)

> Group D, K63DB, DBIZ2 Digital Business Project II (VJCBI College, Foreign Trade University).
> Design package for ReFeed Vietnam.

**ReFeed** coordinates the collection of used cooking oil (UCO). Suppliers request pickups,
ReFeed Staff dispatch routes, and drivers record what they collect. Suppliers sign the handover
agreement, and warehouse staff verify quantities, flag discrepancies and maintain batch
traceability. The package also covers supplier loyalty and payout-balance visibility, Green
Profile, ESG reports, and operations and compliance reporting.

This repository holds the **DBIZ2 design package** for the DBIZ3 implementation handover. It
includes requirements, analysis, architecture decisions, the release plan, external design and
screen mockups. W4 sets the effective priorities and W5 supplies the costed scope scenarios.

**This README serves two readers.** People can begin with the reading order in section 8.
AI agents should read sections 1–7 before working on the package.

---

## 1. Rules for AI agents

1. **Use the ReFeed files as evidence.** Treat undocumented decisions as open and check the
   relevant design source before implementing an assumption.
2. **Read the owning file first.** Section 3 lists the owner of each fact. When a decision changes,
   update the owning file and trace the change through the documents that depend on it.
3. **Trace by ID.** Cite identifiers such as `FR-02-04`, `BR-04` and `S-F02-02` so readers can
   find the current requirement without maintaining duplicate copies.
4. **Preserve existing IDs.** For new work, use the next available number in the owning file.
   Record retired items with their original IDs where the change history is kept.
5. **Follow the release scope.** Use W1 for the function inventory, W0 Table 3 for the
   Won't-have list and W4 for the effective priority. Use W5 for the DBIZ3 planning baseline.
6. **Record unresolved decisions.** In the relevant Open questions table, use
   `[NEEDS CLARIFICATION: <question>]` and mark whether the answer blocks the work.
7. **Follow the Screen Spec and shared conventions.** Use the spec for elements, states and
   navigation, and section 6 of `ui-conventions.md` for design tokens. Use the element names in section 3
   to identify components and match mockup annotations to its `#` column.
8. **Preserve the decision record.** Supersede an accepted ADR with a new ADR and append
   entries to the change, verification and AI logs.
9. **Use the team's design exports.** When a screen changes, identify the affected files in
   `screens/img/` so the team can re-export those mockups from its design tool.
10. **Close with a file-by-file summary.** Name the changed files, the checks performed and
    any verification still open.

## 2. Repository map

Deliverables are grouped by DBIZ2 lesson.

```text
README.md                    this file
docs/
  project/                   Lessons 1-2   project-brief.md, ai-log.md
  context/                   Lesson 3      cvca.md, context-diagram.md
  use-case/                  Lesson 4      use-case-diagram.md, SD-<UC-ID>.md
  architecture/              Lesson 4      architecture.md, adr/ADR-<nnn>-<title>.md
  function-list/             Lessons 5-6   w0-scope.md, w1-function-list.md, w2-cost.md,
                                           w3-cross-review.md, w4-priorities.md,
                                           w5-handover.md, w6-cash-flow.md
  activity/                  Lesson 7      activity-index.md, AD-<UC-ID>.md
  external-design/           Lesson 8      usage-flow.md, screen-list.md, screen-transition.md,
                                           ui-conventions.md
    screens/                 Lesson 8      screen-spec-<Screen ID>.md
      img/                   Lesson 8      <Screen ID>.png, <Screen ID>-<state>.png,
                                           <Screen ID>-<state>-numbered.png
```

## 3. Which file owns which fact

| Fact | Owning file | Cited by |
|---|---|---|
| Product, client, team, roles and milestones | `docs/project/project-brief.md` | Project and handover documents |
| Stakeholders, value flows and stakeholder requirements `StR-xx` | `docs/context/cvca.md`, section 3 for requirements | Architecture, W1 |
| System boundary and external entities | `docs/context/context-diagram.md` | Use Case Diagram, activity lanes |
| Actors and use-case relationships in the diagram | `docs/use-case/use-case-diagram.md`; W0 supplies the current inventory | Activity diagrams, usage flow |
| System interactions for one use case | `docs/use-case/SD-UC-xx.md` | W1 source trace, activity diagrams |
| System requirements `SyR-xx`, functional and physical design | `docs/architecture/architecture.md` | ADRs, sequence diagrams, W1 |
| Technical decisions `ADR-nnn` | `docs/architecture/adr/` | Architecture, sequence diagrams, W1 |
| Current use case inventory `UC-xx` and feature assignments | `docs/function-list/w0-scope.md`, Table 1 | Activity index, usage flow, screens |
| Features `F-xx` and owners | W0 Table 2 | W1, screen inventory |
| Won't-have scope | W0 Table 3; W4 for individual function deferrals | Release design, DBIZ3 handover |
| Internal and external data groups | W0 Table 4 | Screen Spec data sources, W2 |
| Business rules `BR-xx` | W0, Business rules | W1, diagrams, Screen Specs |
| Functions `FR-xx-yy`, EARS criteria and L3 work items | `docs/function-list/w1-function-list.md` | Activity diagrams, Screen Specs, acceptance tests, estimates |
| Effective MoSCoW priority and rationale | `docs/function-list/w4-priorities.md` | Screen priorities, W5 build scope |
| Cost, review findings, DBIZ3 scope scenarios and appraisal | `w2-cost.md`, `w3-cross-review.md`, `w5-handover.md`, `w6-cash-flow.md` | Project and release decisions |
| Use-case behaviour, branches and object states | `docs/activity/AD-UC-xx.md` | Screen states, acceptance tests |
| Activity diagram inventory and integration findings | `docs/activity/activity-index.md` | Lesson 7 review |
| Order of use cases by actor | `docs/external-design/usage-flow.md` | Screen transitions |
| Active screen IDs `S-Fxx-nn` and modal inventory | `docs/external-design/screen-list.md` | Screen specs and navigation |
| Navigation between screens | `docs/external-design/screen-transition.md` | Screen Spec section 5 |
| Language, formats, components, messages and design tokens | `docs/external-design/ui-conventions.md` | All screens |
| Screen elements, states, interactions and rules `SR-nnn` | `docs/external-design/screens/screen-spec-S-Fxx-nn.md` | Implementation, acceptance tests |
| AI suggestions, corrections and team decisions | `docs/project/ai-log.md` | Project review |

## 4. IDs

| ID | Pattern | Example | Defined in |
|---|---|---|---|
| Stakeholder requirement | `StR-nn` | `StR-02` | CVCA section 3 |
| System requirement | `SyR-nn` | `SyR-04` | Architecture section 1 |
| Decision | `ADR-nnn` | `ADR-002` | `docs/architecture/adr/` |
| Use case | `UC-nn` | `UC-05` | W0 Table 1 |
| Feature | `F-nn` (`F-00` is the shared screen grouping) | `F-02` | W0 Table 2; Screen List for `F-00` |
| Business rule | `BR-nn` | `BR-04` | W0 Business rules |
| Function (L2) | `FR-<feature>-<nn>` | `FR-02-04` | W1; L3 work item example `FR-02-04-BE` |
| Sequence diagram | `SD-<UC-ID>` | `SD-UC-05` | `docs/use-case/` |
| Activity diagram | `AD-<UC-ID>` | `AD-UC-05` | `docs/activity/` |
| Screen | `S-F<feature>-<nn>` (`S-F00-nn` groups shared screens) | `S-F02-02` | Screen List |
| Screen rule | `SR-nnn`, scoped to its Screen Spec | `SR-001` | Screen Spec section 6 |

Each change should preserve the requirement trace.

```text
StR -> SyR -> UC -> F -> FR (EARS) -> AD (system actions cite FR) -> S (cites UC and FR)
```

## 5. How to do common tasks

**Before any task.** Read this README, the project brief and the owning files listed in section 3
for the facts the task touches.

**Change or add a function.** Update its W1 ID, EARS criterion, trace and affected work items.
Review its effective priority in W4 and update W2, W3 and W5 when estimates, findings or release
scenarios change. Follow the FR into its sequence, activity and screen specifications.

**Add a use case.** Update W0 Table 1 and its feature coverage, the Use Case Diagram, and the
functions in W1. Add an entry to `activity-index.md` and place the use case in the relevant
actor's usage flow.

**Add or change a screen.** Update the Screen List, Screen Transition and the matching usage-flow
step. Add the screen to “Screens touched” in the relevant AD. Use
`screen-spec-S-F02-02.md` as the model for the spec and identify affected mockup exports.

**Build a screen (DBIZ3).** Read the Screen Spec, the W1 functions named in section 7, the cited
W0 business rules, the relevant AD and the UI conventions. Implement all declared states. Use
the W1 EARS criteria and the AD's branch scenarios for acceptance checks.

**Check traceability.** Report findings in the five groups below, with the file and ID.
Use “none” for an empty group. Keep this review read-only.

- A. User-visible FRs missing from Screen Spec section 7.
- B. Screens or elements with a missing FR trace.
- C. AD actor actions missing a screen mapping in “Screens touched”.
- D. Screen Spec “Goes to” targets missing from Screen Transition.
- E. Usage-flow steps missing screens, screens missing usage-flow entries, and usage-flow
  connections missing a path in Screen Transition.

## 6. Notation

- Diagrams use Mermaid code blocks in Markdown. Activity diagrams use `swimlane-beta` with
  Mermaid 11.16 or later. Use double quotes for flowchart labels and reserve `end` for
  Mermaid syntax. [Mermaid Live](https://mermaid.live)
- The Use Case Diagram uses a Mermaid flowchart to show actors and use cases.
- The UI defaults to Vietnamese and offers English in settings. The mobile design uses a
  370 px content width in a 390 × 844 px device frame, with 360 px as the minimum supported
  width. [UI conventions](docs/external-design/ui-conventions.md)
- Dates use `dd/MM/yyyy`, times use 24-hour `HH:mm`, and Vietnamese money uses VND with dots
  for thousands, such as `334.750 đ`. Actual UCO quantities show one decimal in kg, such as
  `32,5 kg`. Record examples include `SUP-00125`, `PK-00125`, `COL-00891`, `D018`, `B001`
  and `IMG-001`. Warehouse IDs use `WT-` followed by exactly five digits, as in `WT-01234`.
- W2 and W5 document person-hours, rates and costing assumptions. W6 records the team's
  historical workshop appraisal. Numeric business thresholds follow their owning rules and
  the open questions in the design package.

## 7. State of this package

The DBIZ2 package includes requirements, analysis, architecture and external design for the
DBIZ3 handover. The current scope and the remaining decisions are recorded below.

- **Scope.** W0 lists 16 use cases across six features. W1 defines 86 functions and 125 work
  items. W1 limits payout features to accumulated balance and related history. Actual transfers
  take place outside the app, and W4 defers end-to-end supply-chain trace queries. The reference
  to withdrawal under UC-13 in W0 BR-09 still needs reconciliation with W0 Table 1 and W1.
- **Analysis.** UC-05 covers capacity-constrained dispatch, UC-08 covers electronic signature,
  and UC-10 covers warehouse receiving. The Use Case Diagram and Usage Flow retain older
  numbering in places. Use W0 for the current IDs and the activity index for review findings.
- **External design.** The Screen List identifies 23 active screens and four modal overlays.
  The route review and dispatch spec includes five state mockups, numbered views and a separate
  confirmation overlay.
- **Handover.** W5 records capacity and dependency decisions that remain open. W6 uses an
  earlier cost baseline and remains historical until its cash flows are recalculated.
  Activity diagrams and Screen Specs record pending decisions under Open questions.

## 8. Reading order for people

| Step | Lesson | File | What it shows |
|---|---|---|---|
| 1 | L1-L2 | [project-brief.md](docs/project/project-brief.md) | Client, problem, outcomes, team roles and milestones |
| 2 | L3 | [cvca.md](docs/context/cvca.md) | ReFeed stakeholders, information and value flows, problems and requirements |
| 3 | L3 | [context-diagram.md](docs/context/context-diagram.md) | The ReFeed System boundary and its external actors |
| 4 | L4 | [use-case-diagram.md](docs/use-case/use-case-diagram.md) | Actor goals and diagram relationships; see W0 for current use-case IDs |
| 5 | L4 | [SD-UC-05.md](docs/use-case/SD-UC-05.md), [SD-UC-08.md](docs/use-case/SD-UC-08.md), [SD-UC-10.md](docs/use-case/SD-UC-10.md) | Interactions for dispatch, e-signature and warehouse receiving |
| 6 | L4 | [architecture.md](docs/architecture/architecture.md) and [adr/](docs/architecture/adr/) | System requirements, functional and physical design, and technical decisions |
| 7 | L5 | [w0-scope.md](docs/function-list/w0-scope.md) | Current use cases, features, Won't-have scope, data groups and business rules |
| 8 | L5 | [w1-function-list.md](docs/function-list/w1-function-list.md) | EARS criteria and work items for the current functions |
| 9 | L5 | [w2-cost.md](docs/function-list/w2-cost.md), [w3-cross-review.md](docs/function-list/w3-cross-review.md), [w4-priorities.md](docs/function-list/w4-priorities.md), [w5-handover.md](docs/function-list/w5-handover.md) | Estimates, review findings, effective priorities and three handover scenarios |
| 10 | L6 | [w6-cash-flow.md](docs/function-list/w6-cash-flow.md) | Historical cash flow, NPV, IRR and payback |
| 11 | L7 | [activity-index.md](docs/activity/activity-index.md), [AD-UC-05.md](docs/activity/AD-UC-05.md), [AD-UC-08.md](docs/activity/AD-UC-08.md), [AD-UC-10.md](docs/activity/AD-UC-10.md) | Review findings, swimlanes, branches and linked FRs |
| 12 | L8 | [usage-flow.md](docs/external-design/usage-flow.md) | Usage flows for Supplier, Driver / Collector, Warehouse Staff and ReFeed Staff |
| 13 | L8 | [screen-list.md](docs/external-design/screen-list.md), [screen-transition.md](docs/external-design/screen-transition.md), [ui-conventions.md](docs/external-design/ui-conventions.md) | Screen inventory, navigation and shared design rules |
| 14 | L8 | [screen-spec-S-F02-02.md](docs/external-design/screens/screen-spec-S-F02-02.md) | Route review and dispatch spec with five states, numbered images and the confirmation modal |
| all | all | [ai-log.md](docs/project/ai-log.md) | AI suggestions, corrections and team decisions |

**For the DBIZ3 team.** Use the ReFeed project brief and W5 when taking over the design package.
Follow the linked W0/W1 requirements, effective W4 priorities and open decisions for the work
you take on.

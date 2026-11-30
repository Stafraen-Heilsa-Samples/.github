# 12-Week Training Schedule for Developers New to the Stafræn Heilsa .NET Stack

A plan for developers moving from a JavaScript/React background to the stack described in the Stafræn Heilsa (SH) handbooks and technology policy. The handbooks are authoritative; this schedule only orders the material. Latest editions: <https://island.is/s/stafraen-heilsa/utgefid-efni>

The stack in one paragraph: back ends are ASP.NET services using the REPR pattern with FastEndpoints, Dapper and hand-written SQL scripts (no ORM, no migration frameworks). Front ends are either ASP.NET Razor Pages with HTMX (Leið A) or React hosted inside ASP.NET (Leið B). Authentication comes from the shared SH libraries; projects do not implement their own. Services ship as containers to Kubernetes through Argo CD.

Reference repositories used throughout:

| Repository | Use it for |
|---|---|
| `dotnet-backend-reference` | Weeks 2–5 |
| `dotnet-frontend-reference` | Weeks 6–8 |
| `dotnet-nuget-reference` | Week 9 |
| `gervigreind` | Weeks 10–12 (review criteria) |

---

## Phase 1: C# and the back end (Weeks 1–5)

### Week 1: C# for JavaScript developers
- Types, nullability, records, pattern matching, LINQ, `async`/`await`.
- Solution and project layout; `Directory.Build.props`; analyzers treated as errors.
- Exercise: clone `dotnet-backend-reference`, build it, run the unit tests.

### Week 2: Project structure and dependency injection
- The layered layout used by the templates: `Clients`, `Core`, `Endpoints`, `Managers`, `Repositories`, `DependencyInjection`, `Tests`.
- The service-registry pattern: each project registers its own services.
- Configuration and options classes.
- Exercise: trace one request in the reference from endpoint to repository and back.

### Week 3: Endpoints with FastEndpoints (REPR)
- Request, Endpoint, Response; one class per endpoint.
- Validation, problem-details error responses, OpenAPI documentation.
- The standard version and health-check endpoints.
- Exercise: add a new endpoint with a validator and tests.

### Week 4: Data access with Dapper and SQL
- Hand-written, numbered SQL scripts; roles and grants; no ORM.
- Repositories, parameterised queries, transactions.
- Exercise: add a table script and a repository method that uses it.

### Week 5: Testing and quality gates
- xUnit and Moq with the shared unit-test framework.
- Coverage requirements: at least 80% on changed code and 65% overall.
- StyleCop, the shared ruleset and `.editorconfig`.
- Exercise: bring a new manager class to the coverage requirement.

## Phase 2: The front end (Weeks 6–8)

### Week 6: Razor Pages (Leið A)
- Pages, PageModels, handlers, partials, layouts, tag helpers.
- Razor class libraries per feature area; shared page components.
- Localization with resource files.
- Exercise: add a page with a form and server-side validation to `dotnet-frontend-reference`.

### Week 7: HTMX
- Partial updates with `hx-get`/`hx-post`, targets and swaps, out-of-band swaps.
- Generated constants for partial names and element ids instead of string literals.
- Central error handling, confirmation dialogs, re-authentication.
- Exercise: convert the Week 6 form to update a partial in place.

### Week 8: React inside ASP.NET (Leið B) and accessibility
- When Leið B applies and where the boundary to the ASP.NET host lies.
- The SH UI component libraries.
- Accessibility requirements from the design handbook.
- Exercise: review an existing page against the accessibility checklist.

## Phase 3: Delivery (Weeks 9–10)

### Week 9: Shared libraries and packaging
- The SH NuGet libraries (authentication, logging, health checks, HTTP extensions, FastEndpoints helpers).
- Package versioning and the publish workflow shown in `dotnet-nuget-reference`.
- Authentication and claims-based authorization through the shared libraries.

### Week 10: Pipeline, containers and operations
- Branch and pull-request naming rules.
- The pull-request workflows: automated review, build and test, release.
- Dockerfile conventions; Helm values; how configuration and secrets reach a service.
- Logging with Serilog, metrics with Prometheus, health checks.
- Exercise: read the workflows in a reference repository and list every check a pull request must pass.

## Phase 4: Capstone (Weeks 11–12)

Build a small service and front end from the SH template repositories:
1. Create both repositories from the templates.
2. Implement two endpoints, their SQL scripts and a Razor + HTMX page that uses them.
3. Meet the coverage and analyzer requirements.
4. Self-review the pull request with the published prompt for the stack in `gervigreind` and resolve every Critical and High finding before asking for review.

---

## Mapping for React developers

| You know | Here it is |
|---|---|
| Component | Razor partial or page |
| `fetch` + state update | HTMX request + server-rendered partial |
| Express route handler | FastEndpoints endpoint |
| Prisma / TypeORM | Dapper with hand-written SQL |
| Jest | xUnit + Moq |
| i18n JSON files | `.resx` resource files |
| ESLint | .NET analyzers, StyleCop, `.editorconfig` |

## Tips
- Read the template READMEs first; each folder in a template has one.
- Copy structure from the reference repositories, not code. Reference code must be reviewed before reuse.
- Run the published review prompt against your own change before every submission.

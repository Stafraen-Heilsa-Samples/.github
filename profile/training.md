# Þjálfunaráætlun: 12 vikur í tæknistafla Stafrænnar Heilsu

Áætlun fyrir forritara verksala sem koma úr JavaScript/React umhverfi og eru nýir í þeim tæknistafla sem handbækur og tæknistefna Stafrænnar Heilsu (SH) lýsa. Handbækurnar eru ávallt ráðandi; þessi áætlun raðar aðeins efninu og vísar á dæmi í lausnabankanum.

- Nýjustu útgáfur handbóka og stefna: <https://island.is/s/stafraen-heilsa/stefnur>
- Kaflanúmer hér vísa í **þróunarhandbók, 4. útgáfu (apríl 2026)**, og viðauka hennar. Tilvísanir í hönnunarhandbók eiga við **2. útgáfu (apríl 2026)**. Ef ný útgáfa er komin út gilda kaflar hennar.
- Útgáfunúmer pakka í viðmiðunarsöfnunum eru til viðmiðunar; lausnir sem skilað er til SH skulu nota útgáfur sem innihalda nýjustu öryggisuppfærslur.

## Tæknistaflinn í stuttu máli

- **Bakendi:** C# á nýjustu LTS útgáfu .NET og ASP.NET (kafli 5.1). REPR-högun með FastEndpoints fyrir WebAPI (kafli 6.3). Gagnasókn eingöngu með Dapper og handskrifuðu SQL gegn Microsoft SQL Server; Entity Framework og önnur ORM sem breyta skemum eru óheimil (kafli 13B).
- **Framendi, Leið A (sjálfgefin):** ASP.NET Razor Pages eða MVC með server-side rendering; HTMX heimilt í takmörkuðu hlutverki (kafli 5.2.1).
- **Framendi, Leið B (viðbótarleið):** léttur React framendi í TypeScript sem er smíðaður **eingöngu með gervigreindarverkfærum**, talar við .NET bakenda-API og keyrir án Node.js í rekstri (kafli 5.2.2). Velja þarf leið í arkitektúrákvörðun (ADR) sem verkkaupi samþykkir áður en þróun hefst.
- **Afhending:** Docker einingar sem keyra í Kubernetes með GitOps og Argo CD; leyndarmál eru gefin kerfum þegar þau eru keyrð upp í umhverfum (kaflar 14.3 til 14.5).
- **Sameiginlegt:** stöðluð forritunarsöfn verkkaupa (`Directorate.Health.Library.*`) eru skylda þar sem þau eiga við (kafli 7.5 og 15).

## Viðmiðunarsöfn í lausnabankanum

| Safn | Notað í viku |
|---|---|
| [dotnet-backend-reference](https://github.com/Stafraen-Heilsa-Samples/dotnet-backend-reference) | 1 til 5, 9 |
| [dotnet-frontend-reference](https://github.com/Stafraen-Heilsa-Samples/dotnet-frontend-reference) | 6, 7 |
| [react-frontend-reference](https://github.com/Stafraen-Heilsa-Samples/react-frontend-reference) | 8 |
| [dotnet-nuget-reference](https://github.com/Stafraen-Heilsa-Samples/dotnet-nuget-reference) | 3, 9 |
| [pipeline-reference](https://github.com/Stafraen-Heilsa-Samples/pipeline-reference) | 10 til 12 |
| [gervigreind](https://github.com/Stafraen-Heilsa-Samples/gervigreind) | 10 til 12 (kóðaskil og sjálfsmat) |

Kóði í lausnabankanum er birtur „eins og hann kemur fyrir". Hann má ekki nota óbreyttan eða órýndan í skil (þróunarhandbók, Fyrirvari). Ný verkefni eru stofnuð úr sniðmátum SH, ekki úr viðmiðunarsöfnunum.

Aðgangur að NuGet pakkasafni verkkaupa fæst hjá sérfræðingum eða verkefnastjórum SH (viðauki „Stöðluð forritunarstöfn verkkaupa"). Án hans byggja .NET söfnin ekki.

---

## 1. hluti: C# og bakendi (vikur 1 til 5)

### Vika 1: C# fyrir JavaScript forritara og gæðastillingar
- Týpur, nullability, `record`, pattern matching, LINQ, `async`/`await`.
- Gæðastillingar sem eru prófaðar við hverja breytingabeiðni (viðauki „Kóðastíll og gæðatól"): `TreatWarningsAsErrors`, `CodeAnalysisRuleSet` sem vísar í `global.ruleset`, `GenerateDocumentationFile`, og pakkarnir `StyleCop.Analyzers`, `StyleCop.CSharp.Async.Rules` og `Microsoft.CodeAnalysis.NetAnalyzers`.
- Viðvaranir eru villur í þýðanda, kóðagreiningu og stílreglum (kafli 7.1 og 3.4).
- Athugasemdir í kóða eru á ensku og útskýra *af hverju*, ekki aðeins *hvað* (kafli 7.4).
- **Æfing:** Klónaðu `dotnet-backend-reference`, keyrðu `dotnet build` og `dotnet test`. Opnaðu `Directory.Build.props`, `global.ruleset` og `stylecop.json` og finndu hverja stillingu hér að ofan.

### Vika 2: Lagskipting, möppuskipan og DI
- Rótarmöppur (viðauki „Lagskipting og möppuskipan lausna"): `Clients/`, `Core/`, `DependencyInjection/`, `Endpoints/`, `Managers/`, `Repositories/`, `Services/`, `Infrastructure/`, `SQL/`, `Tests/`, `Docs/`, `.kube/`, `.github/`.
- Hvert lag er sér `.csproj` verkefni; `ProjectReference` vísar aðeins í leyfða átt, svo þýðandinn framfylgir högun (kafli 6.6). `Managers/` og `Core/` eru aldrei háð `Endpoints/`, `Clients/` eða `Repositories/`.
- Namespace endurspegla möppuskipan; IDE0130 er á villustigi (kafli 6.6).
- ServiceRepository högun fyrir DI: hvert verkefni skráir eigin þjónustur (viðauki „Stöðluð forritunarstöfn verkkaupa"; `.agent/standards/dependency-injection/service-registry.md` í `dotnet-backend-reference`).
- Engar smáþjónustur (micro/nano-services) án rökstudds samþykkis (kafli 6.3).
- **Æfing:** Rektu eina beiðni í `dotnet-backend-reference` frá endapunkti í `Endpoints/` gegnum `Managers/` í `Repositories/` og til baka. Lestu prófin í `Tests/UnitTests/Architecture/` og bættu við ólöglegri `ProjectReference` til að sjá hvaða próf fellur. Taktu breytinguna til baka.

### Vika 3: Endapunktar með FastEndpoints (REPR)
- Request, Endpoint, Response; einn klasi per endapunkt; skrár flokkaðar eftir virknisviði (kafli 6.3, viðauki „Lagskipting").
- Staðlaðar FastEndpoints viðbætur úr `Directorate.Health.Library.FastEndpoints`: DI skráning, validators, Swagger/OpenAPI stillingar og leiðahjálpar.
- OpenAPI skilgreining fyrir hvert API (viðauki „Kröfur til OpenAPI skilgreininga").
- Villusvör á ProblemDetails sniði (`.agent/standards/api/error-handling.md`).
- Skyldir endapunktar: `/version` (kafli 15.3), `/system/alive` og `/system/ready` (kafli 14.4 og 15.2), allir úr stöðluðum pökkum.
- Óheimilir pakkar í sniðmátinu, t.d. MediatR og AutoMapper (`.agent/standards/code-quality/prohibited-libraries.md`).
- **Æfing:** Bættu nýjum endapunkti með validator og einingaprófum við `dotnet-backend-reference`. Lestu svo `BindFrom` hjálparann í `dotnet-nuget-reference` og notaðu hann í stað strengs fyrir leiðarbreytu.

### Vika 4: Gögn með Dapper og SQL
- Gagnagrunnurinn geymir, bakendinn hugsar: engin stored procedures með rökfræði, functions með flæði, triggers, flókin views eða scheduled database jobs (kafli 13B.1 og 13B.5).
- Allur gagnagrunnskóði er handskrifað SQL í `/SQL`, númerað eftir keyrsluröð og nægir til að byggja grunninn frá grunni (kafli 13B.12).
- Breytingar eru handskrifaðar migration-skrár í `/SQL/migrations`, nefndar eftir útgáfunúmeri; ORM-migrations eru óheimilar (kafli 13B.11).
- Óheimilar skemabreytingar í rekstri: endurnefning, breyting á gagnatýpum, fjarlæging dálka eða taflna, breyting á lyklum (kafli 13B.10).
- Gagnagrunnsnotandi þjónustu hefur aðeins `SELECT`, `INSERT`, `UPDATE`, `DELETE` (kafli 13B.4).
- Surrogate lyklar; kennitölur eru aldrei primary keys (kafli 13B.9). Gögnum er ekki eytt (hard delete) heldur merkt óvirk, nema lagaheimild liggi fyrir (kafli 13B.5).
- **Æfing:** Bættu töflu og migration-skrá við `SQL/` í `dotnet-backend-reference` og skrifaðu repository-aðferð með færibreytum (parameterised) sem notar hana.

### Vika 5: Prófanir og gæðahlið
- Viðurkennd prófunarframework, t.d. xUnit; heimasmíðuð óheimil (kafli 10.2). Í viðmiðunarsöfnunum er notað xUnit og Moq ásamt prófunarsafni verkkaupa (`Tests/UnitTestFramework`).
- Þekja: **≥ 80% á nýjum kóða** og **≥ 65% heildarþekja sem má ekki lækka milli útgáfa**; annars er PR hafnað (kafli 10.2).
- Meginlínur þjónustufalla hafa a.m.k. eitt próf fyrir eðlilega virkni og eitt fyrir villumeðhöndlun.
- Samþættingarpróf fyrir alla aðgengilega endapunkta, keyranleg sjálfvirkt í CI og óháð handvirkri gagnagrunnsuppsetningu og raunverulegri auðkenningarþjónustu (kafli 10.2).
- `ExcludeFromCodeCoverage` aðeins með `Justification` og samþykki; aldrei til að ná þekjumörkum.
- Prófanir í `Tests/UnitTests/`, `Tests/IntegrationTests/`, `Tests/UITests/` (viðauki „Lagskipting").
- **Æfing:** Komdu nýja manager-klasanum úr viku 3 yfir 80% þekju og bættu við einu samþættingarprófi fyrir endapunktinn (eðlileg virkni og villa).

## 2. hluti: Framendi (vikur 6 til 8)

### Vika 6: Razor Pages (Leið A) og þýðingar
- Server-side rendering; domain flæði, stöðustjórnun og öryggi eru á netþjóni (kafli 5.2.1).
- `Pages/` skipt í ASP.NET Areas og Razor Class Libraries eftir virknisviði (viðauki „Lagskipting"). PageModels, handlers, partials, layouts, tag helpers.
- UI íhlutasafn verkkaupa sem TagHelpers og hönnunarkerfi verkkaupa (kafli 5.3; viðauki „Stöðluð forritunarstöfn").
- Allt viðmót styður a.m.k. íslensku og ensku; stöðugir þýðingarlyklar; dagsetningar og tölur fylgja tungumáli (kafli 7.3). Í Leið A eru notaðar `.resx` skrár með `Directorate.Health.Library.AspRclLocalization` (`.agent/standards/ui/localization.md` í `dotnet-frontend-reference`).
- **Æfing:** Bættu síðu með formi og server-side validation við `dotnet-frontend-reference`, með öllum texta í `.is.resx` og `.en.resx`.

### Vika 7: HTMX, auðkenning og heimildir
- HTMX er hjálpartæki, ekki burðarás: heimilt fyrir hlutaendurnýjun og einfaldar aðgerðir, óheimilt fyrir domain flæði í vafra, flókna stöðu á client eða eftirmynd SPA (kafli 5.2.1.2). JavaScript aðeins sem hjálpartæki (kafli 5.2.1.3).
- Sterktegunduð nöfn mynduð með `Directorate.Health.Library.AspRclSourceGenerators` (t.d. `HxTargets`) í stað strengja, out-of-band swaps í stað JavaScript, endurauðkenning HTMX beiðna (`.agent/standards/ui/htmx-patterns.md`).
- Auðkenning með lausnum verkkaupa, aldrei sérsmíðuð (kafli 9.1 og 9.2): rafræn skilríki gegnum Ísland.is og, þar sem við á, Saga auðkenning, með stöðluðum söfnum (`.agent/standards/authentication/island-is.md`).
- Auðkenningarupplýsingar í httponly session cookie; ekkert í localStorage (kafli 9.4).
- Heimildir eru claims-based á sniðinu `<Scope>-<Operation>`, t.d. `PatientSummary-Read`; engar role-based heimildir og engar heimildaákvarðanir í framenda (kafli 9.3).
- **Æfing:** Breyttu forminu úr viku 6 svo það uppfæri partial á staðnum með HTMX og verndaðu síðuna með heimild á `<Scope>-<Operation>` sniði.

### Vika 8: React í Leið B og aðgengi
- Hvenær Leið B á við og hvenær ekki: einfaldur framendi, aðskilinn frá bakenda, engin flókin stöðustjórnun, enginn BFF (kafli 5.2.2).
- **Smíðaaðferð:** framendakóði er smíðaður eingöngu með gervigreindarverkfærum; handvirkar breytingar aðeins í stillinga- og staðfæringaskrám; verksali staðfestir skriflega (kafli 5.2.2).
- Tæknistafli: TypeScript strict, React, Vite, innbyggð React stöðustjórnun, `fetch` eða OpenAPI-mynduð þjónustulög, Vitest eða Jest með React Testing Library. Óheimilt: Next.js og önnur meta-framework, Redux/Zustand o.þ.h., umfangsmikil UI-söfn, GraphQL, SSR í React, Node.js í rekstri (kafli 5.2.2).
- Gæðatól: ESLint með `eslint-config-airbnb`, `eslint-config-airbnb-typescript`, `eslint-plugin-react`, `eslint-plugin-react-hooks` og `eslint-plugin-jsx-a11y` sem villur, og tsconfig stillingar úr viðauka „Kóðastíll og gæðatól".
- Möppuskipan: `src/components/`, `src/pages/`, `src/services/` (eða `src/api/`), `src/types/`, `src/hooks/`, `src/locales/`, `Tests/`, mest þrjú stig (kafli 6.6 og viðauki „Lagskipting").
- Dreifing sem statískar skrár án Node.js; dreifingarleið er skráð í ADR (kafli 5.2.2).
- Aðgengi í báðum leiðum: WCAG 2.2 A og AA ásamt 15 völdum AAA skilyrðum; WAI-ARIA í lausnum fyrir almenning; sjálfvirkar aðgengisprófanir í CI og prófun með skjálesara fyrir hverja útgáfu (kafli 11). Hönnun fylgir hönnunarkerfi verkkaupa og samþykktum skjámyndum (hönnunarhandbók, „Hönnun og þróun á lausnum").
- **Æfing:** Láttu gervigreindarverkfæri bæta síðu við `react-frontend-reference` út frá skjámynd og OpenAPI skilgreiningu. Berðu möppuskipan og `package.json` saman við kröfur kafla 5.2.2 og viðauka „Lagskipting" og skráðu frávikin. Farðu loks yfir eina síðu með lyklaborði eingöngu og með skjálesara.

## 3. hluti: Afhending (vikur 9 og 10)

### Vika 9: Stöðluð forritunarsöfn, logging og rekstrarkröfur
- Skylt er að nota stöðluð söfn verkkaupa þar sem þau eiga við (kafli 7.5): Dapper hjálparföll, FastEndpoints viðbætur, `/version`, heilsuathuganir, Prometheus mælingar, logging, middleware, auðkenning, DI og UI.
- Logging: structured JSON á ECS sniði í stdout/stderr, aldrei í skrár; WARNING og hærra í rekstri; `trace.id` og `span.id` í öllum færslum; engar kennitölur, heilsufarsupplýsingar eða leyndarmál í loggum (kaflar 15.4 til 15.7). Viðmiðunarsöfnin nota Serilog gegnum staðlaða pakkann (`.agent/standards/logging/serilog.md`).
- Mælingar á Prometheus sniði á `/system/metrics`, aðeins aðgengilegt innan innra nets (kafli 15.1).
- Bakgrunnsvinnslur eru sjálfstæð console forrit sem keyra sem Kubernetes CronJobs; Hangfire, Quartz.NET og bakgrunnsþræðir með stöðu eru óheimil (kafli 6.3).
- Söfn sem bæta sjálfvirkt við endapunktum eru óheimil (kafli 9.6). Throttling og stigvaxandi töf á ógildum auðkenningum (kafli 9.5).
- **Æfing:** Lestu `dotnet-nuget-reference`: hvernig pakkinn er byggður, prófaður og útgáfumerktur (`YYYY.MM.DD.HHMM`, sjá `pipeline-reference`). Finndu svo í `dotnet-backend-reference` hvar logging, mælingar og heilsuathuganir eru skráð í `Program.cs`.

### Vika 10: Kóðagreinar, gæðahlið, gámar, skjölun og gervigreind
- Kóðagreinar `feature/*`, `hotfix/…`, `qa/YYYY.MM.DD-rcNN`, `release/YYYY.MM.DD`; **heiti PR er nákvæmlega það sama og heiti kóðagreinar**; útgáfur eru alltaf byggðar á `main` (kafli 1.6 og 2.2).
- Hver PR fer í gegnum sjálfvirkt gæðamat og er hafnað ef eitthvert skref bregst; síðan kóðarýni með yfirferðarskjali. Athugasemd á Critical stigi stöðvar samþykkt og verksali svarar öllum athugasemdum (kaflar 2.1, 3.3, 3.4).
- PR inniheldur aðeins breytingar sem tengjast verkinu (kafli 7.1).
- Docker: `Dockerfile` í rót, engin þýðing og engar prófanir í Docker, keyrir ekki sem root, engin leyndarmál í einingu (kafli 14.3).
- Kubernetes: innviðakóði í `.kube/` fyrir GitOps og Argo CD, stöðuleysi, stillingar úr umhverfisbreytum, leyndarmál eru gefin kerfum þegar þau eru keyrð upp í umhverfum, engar beinar breytingar í cluster (kaflar 14.2, 14.4, 14.5).
- Skjölun: `README.md` í rót með tengli í `Docs/INDEX.md`; ADR fyrir veigamiklar ákvarðanir; sequence-rit fyrir kjarnaflæði; skjölun uppfærð í sömu PR og breytingin (kafli 12).
- Gervigreind: `.agent/` mappa (Agent OS v3.0) sem er uppfærð jafnóðum; mannleg rýni á öllum gervigreindarkóða; upplýst um verkfæri; aldrei raunveruleg heilbrigðis- eða persónugögn í gervigreindarþjónustur (kafli 8A).
- **Æfing:** Lestu `pipeline-reference/README.md` og `.github/workflows/01-pr-submitted.yml` í einu viðmiðunarsafni og búðu til lista yfir allar athuganir sem PR þarf að standast. Prófaðu þrjú greinanöfn gegn nafnareglunum. Opnaðu svo `gervigreind/README.md` og veldu þá rýniskipun sem á við þinn stafla.

## 4. hluti: Lokaverkefni (vikur 11 og 12)

Smíðaðu litla þjónustu og framenda úr sniðmátum SH (`template-repo-dotnet-backend`, og `template-repo-dotnet-frontend` fyrir Leið A eða `template-repo-react-frontend` fyrir Leið B):

1. Stofnaðu kóðageymslur úr sniðmátunum og skráðu val á framendaleið í ADR.
2. Útfærðu tvo endapunkta með OpenAPI skilgreiningu, SQL skriftum og migration-skrá, á `feature/` grein.
3. Útfærðu síðu sem notar endapunktana: Razor + HTMX (Leið A) eða gervigreindarsmíðaða React síðu (Leið B), á íslensku og ensku, með claims-based heimild.
4. Náðu þekjukröfum (≥ 80% nýr kóði, ≥ 65% heild) og keyrðu staðbundnu athuganirnar í `pipeline-reference`.
5. Uppfærðu `README.md`, `Docs/INDEX.md`, ADR, sequence-rit og `.agent/` möppuna.
6. Keyrðu viðeigandi rýniskipun úr `gervigreind` á greinina, lagaðu öll Critical atriði og svaraðu öllum öðrum athugasemdum áður en þú biður um rýni.

---

## Fyrir React forritara

| Þú þekkir | Hér er það |
|---|---|
| Component | Razor partial eða síða (Leið A); React íhlutur í `src/components/` (Leið B) |
| `fetch` + state update | HTMX beiðni + partial teiknað á netþjóni (Leið A) |
| Express route handler | FastEndpoints endapunktur í `Endpoints/` |
| Next.js API routes / BFF | Óheimilt; allt API er í .NET |
| Redux / Zustand | Innbyggð React stöðustjórnun (Leið B); staða á netþjóni (Leið A) |
| Prisma / TypeORM | Dapper með handskrifuðu SQL |
| Prisma migrations | Handskrifaðar skrár í `/SQL/migrations` |
| Jest | xUnit + Moq (.NET); Vitest eða Jest + React Testing Library (Leið B) |
| i18n JSON skrár | `.resx` skrár (Leið A); `src/locales/` (Leið B) |
| ESLint | Roslyn analyzers, StyleCop og `global.ruleset` (.NET); ESLint airbnb + React viðbætur (Leið B) |
| `.env` með leyndarmálum | Umhverfisbreytur; leyndarmál eru gefin kerfum þegar þau eru keyrð upp í umhverfum, aldrei í kóða |

## Ráð

- Lestu README skrár sniðmátanna fyrst; hver mappa í sniðmáti hefur sína README.
- Afritaðu skipulag úr viðmiðunarsöfnunum, ekki kóða. Kóði þaðan er rýndur eins og annar kóði.
- Ef viðmiðunarsafn og handbók stangast á gildir handbókin.
- Keyrðu viðeigandi rýniskipun úr `gervigreind` á eigin breytingu fyrir hver skil.
- Spurðu tækniteymi SH snemma um útgáfu- og keyrslumál, helst áður en forritun hefst (kafli 14).

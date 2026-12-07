# Þjálfunaráætlun: 12 dagar í tæknistafla Stafrænnar Heilsu

Áætlun fyrir forritara verksala sem koma úr JavaScript/React umhverfi og eru nýir í þeim tæknistafla sem handbækur og tæknistefna Stafrænnar Heilsu (SH) lýsa. Áætlunin gerir ráð fyrir gervigreindarstuddri hugbúnaðarþróun eins og henni er lýst í þróunarhandbók (kafli 11.1): hver dagur er unninn með gervigreindarverkfæri og þú rýnir allt sem það skilar. Handbækurnar eru ávallt ráðandi; þessi áætlun raðar aðeins efninu og vísar á dæmi í lausnabankanum.

- Nýjustu útgáfur handbóka og stefna: <https://island.is/s/stafraen-heilsa/stefnur>
- Kaflanúmer hér vísa í **Þróunarhandbók, 6. útgáfu (janúar 2027)**, og viðauka hennar. Tilvísanir í Handbók um afhendingu hugbúnaðar eiga við **Handbók um afhendingu hugbúnaðar, 1. útgáfu (janúar 2027)**. Tilvísanir í hönnunarhandbók eiga við **Hönnunarhandbók, 3. útgáfu**. Ef ný útgáfa er komin út gilda kaflar hennar.
- Útgáfunúmer pakka í viðmiðunarsöfnunum eru til viðmiðunar; lausnir sem skilað er til SH skulu nota útgáfur sem innihalda nýjustu öryggisuppfærslur.

## Tæknistaflinn í stuttu máli

- **Bakendi:** C# á nýjustu LTS útgáfu .NET og ASP.NET (kafli 8.1). REPR-högun með FastEndpoints fyrir WebAPI (kafli 9.2.2). Gagnasókn eingöngu með Dapper og handskrifuðu SQL gegn Microsoft SQL Server; Entity Framework og önnur ORM sem breyta skemum eru óheimil (kaflar 17.2 og 17.3).
- **Framendi:** alltaf hluti af ASP.NET lausn. Birtingarlag er annaðhvort Razor (MVC eða Razor Pages) með HTMX, eða React sem React-einingar í Razor-síðum eða hýst React-viðmót úr `wwwroot` sömu þjónustu. Val á birtingarlagi er skráð í arkitektúrákvörðun (ADR) (kafli 8.2).
- **Smíðaaðferð:** allur framendakóði, jafnt Razor-sniðmát, HTMX og React, er smíðaður með gervigreindarverkfærum; hvatt er til þess sama í bakenda (kafli 8.2).
- **Afhending:** Docker einingar sem keyra í Kubernetes með GitOps og Argo CD; leyndarmál eru gefin kerfum þegar þau eru keyrð upp í umhverfum (kaflar 18.3 til 18.5).
- **Sameiginlegt:** stöðluð forritunarsöfn verkkaupa (`Directorate.Health.Library.*`) eru skylda þar sem þau eiga við (kaflar 10.5 og 19).

## Viðmiðunarsöfn í lausnabankanum

| Safn | Notað á degi |
|---|---|
| [dotnet-backend-reference](https://github.com/Stafraen-Heilsa-Samples/dotnet-backend-reference) | 1 til 5, 9 |
| [dotnet-frontend-reference](https://github.com/Stafraen-Heilsa-Samples/dotnet-frontend-reference) | 6, 7 |
| [react-frontend-reference](https://github.com/Stafraen-Heilsa-Samples/react-frontend-reference) | 8 |
| [dotnet-nuget-reference](https://github.com/Stafraen-Heilsa-Samples/dotnet-nuget-reference) | 3, 9 |
| [pipeline-reference](https://github.com/Stafraen-Heilsa-Samples/pipeline-reference) | 10 til 12 |
| [gervigreind](https://github.com/Stafraen-Heilsa-Samples/gervigreind) | 10 til 12 (kóðaskil og sjálfsmat) |

Kóði í lausnabankanum er birtur „eins og hann kemur fyrir“. Hann má ekki nota óbreyttan eða órýndan í skil (þróunarhandbók, kafli 1 Fyrirvari). Sérfræðingar SH stofna kóðageymslur verkefna úr sniðmátum SH; viðmiðunarsöfnin eru ekki grunnur nýrra verkefna (kafli 4.2; Handbók um afhendingu hugbúnaðar, kafli 6.1).

Aðgangur að NuGet pakkasafni verkkaupa fæst hjá sérfræðingum eða verkefnastjórum SH (viðauki „Stöðluð forritunarstöfn verkkaupa“). Án hans byggja .NET söfnin ekki.

## Vinnulag alla 12 dagana

- Stilltu gervigreindarverkfærið þannig að það lesi `.agent/` möppu kóðageymslunnar (kafli 11.1.3; viðauki „Skipulag .agent/ möppu“).
- Þú berð ábyrgð á öllum kóða sem verkfærið skrifar: lestu hann, keyrðu prófin og skildu hann áður en þú telur verkhluta lokið (kafli 11.1.6).
- Aldrei raunveruleg heilbrigðisgögn, persónugreinanleg gögn eða viðkvæm rekstrargögn í gervigreindarþjónustur, og ekki kóða verkkaupa í opinber vefviðmót gervigreindar án samnings (kafli 11.1.7).
- Vinndu í stuttum lotum og láttu verkfærið að lokinni hverri lotu leita að göllum í eigin verki (andstæð rýni); skráðu fyrir fram hvenær lotu telst lokið (kafli 11.1.10.6).

---

## 1. hluti: C# og bakendi (dagar 1 til 5)

### Dagur 1: C#, gæðastillingar og kóðageymslur
- Týpur, nullability, `record`, pattern matching, LINQ, `async`/`await`.
- Gæðastillingar sem eru prófaðar við hverja breytingabeiðni (viðauki „Kóðastíll og gæðatól“): `TreatWarningsAsErrors`, `CodeAnalysisRuleSet` sem vísar í `global.ruleset`, `GenerateDocumentationFile`, og pakkarnir `StyleCop.Analyzers`, `StyleCop.CSharp.Async.Rules` og `Microsoft.CodeAnalysis.NetAnalyzers`.
- Viðvaranir eru villur í þýðanda, kóðagreiningu og stílreglum (kafli 10.1; Handbók um afhendingu hugbúnaðar, kafli 7.3).
- Athugasemdir í kóða eru á ensku og útskýra *af hverju*, ekki aðeins *hvað* (kafli 10.4).
- Kóðageymslur: ein kóðageymsla fyrir hverja sjálfstætt útgefna einingu, ekkert mono-repo, ein langlíf grein `main` sem er læst. Verksali má þróa í eigin afriti (fork) en skilar með því að ýta kóðagrein í kóðageymslu verkkaupa og stofna breytingabeiðni (PR) þaðan; breytingabeiðnir úr fork komast ekki í gegnum ákvarðanahlið. Öllum afritum er eytt við verklok (kaflar 4.1 og 4.2; Handbók um afhendingu hugbúnaðar, kaflar 6.1 og 6.2).
- **Æfing:** Klónaðu `dotnet-backend-reference` og keyrðu `dotnet build` og `dotnet test`. Láttu gervigreindarverkfærið útskýra `Directory.Build.props`, `global.ruleset` og `stylecop.json`, og staðfestu sjálfur hverja stillingu hér að ofan í skránum.

### Dagur 2: Lagskipting, möppuskipan og DI
- Rótarmöppur (viðauki „Lagskipting og möppuskipan lausna“): `Clients/`, `Core/`, `DependencyInjection/`, `Endpoints/`, `Managers/`, `Repositories/`, `Services/`, `Infrastructure/`, `SQL/`, `Tests/`, `Docs/`, `.kube/`, `.github/`.
- Hvert lag er sér `.csproj` verkefni; `ProjectReference` vísar aðeins í leyfða átt, svo þýðandinn framfylgir högun. `Core/` er aldrei háð `Endpoints/`, `Clients/` eða `Repositories/`. `Managers/` er aldrei háð `Endpoints/` eða `Clients/`, en sækir gögn í gegnum `Repositories/` (kaflar 9.5.1 og 9.5.6).
- Namespace endurspegla möppuskipan; IDE0130 er á villustigi (kafli 9.5.6). Nöfn byrja á `Digital.Health.`, `Ministry.Health.` eða `Directorate.Health.` og heiti verkefnis (kafli 10.1.2).
- ServiceRepository högun fyrir DI: hvert verkefni skráir eigin þjónustur (viðauki „Stöðluð forritunarstöfn verkkaupa“; `.agent/standards/dependency-injection/service-registry.md` í `dotnet-backend-reference`).
- Engar smáþjónustur (micro/nano-services) án rökstudds samþykkis (kafli 9.2).
- **Æfing:** Láttu verkfærið rekja eina beiðni í `dotnet-backend-reference` frá `Endpoints/` gegnum `Managers/` í `Repositories/` og til baka, og berðu lýsinguna saman við kóðann. Lestu prófin í `Tests/UnitTests/Architecture/`, bættu við ólöglegri `ProjectReference` og sjáðu hvaða próf fellur. Taktu breytinguna til baka.

### Dagur 3: Endapunktar með FastEndpoints (REPR) og stutt áætlun
- Request, Endpoint, Response; einn klasi á hvern endapunkt; skrár flokkaðar eftir virknisviði (kafli 9.2.2, viðauki „Lagskipting“).
- Staðlaðar FastEndpoints viðbætur úr `Directorate.Health.Library.FastEndpoints`: DI skráning, validators, Swagger/OpenAPI stillingar og leiðahjálpar.
- OpenAPI skilgreining fyrir hvert API, þ.m.t. villukóðar og heimildir á hvern endapunkt (kafli 9.3.1, viðauki „Kröfur til OpenAPI skilgreininga“). Villusvör á ProblemDetails sniði (`.agent/standards/api/error-handling.md`).
- Skyldir endapunktar: `/version` (kafli 19.3), `/system/alive` og `/system/ready` (kaflar 18.4 og 19.2), allir úr stöðluðum pökkum.
- Óheimilir pakkar í sniðmátinu, t.d. MediatR og AutoMapper (`.agent/standards/code-quality/prohibited-libraries.md`).
- Áður en smíði nýrrar virkni hefst er stutt áætlun, mest ein síða, vistuð í `.agent/specs/<dagsetning-heiti>/plan.md`: markmið og afmörkun, útfærsla, forsendur og opnar ákvarðanir, viðtökuskilyrði (kafli 11.1.10.1).
- **Æfing:** Skrifaðu `plan.md` fyrir nýjan endapunkt í `dotnet-backend-reference`, láttu verkfærið útfæra hann með validator og einingaprófum, og rýndu breytinguna línu fyrir línu. Lestu svo `BindFrom` hjálparann í `dotnet-nuget-reference` og notaðu hann í stað strengs fyrir leiðarbreytu.

### Dagur 4: Gögn með Dapper og SQL
- Gagnagrunnurinn geymir, bakendinn hugsar: engin stored procedures með rökfræði, functions með flæði, triggers, flókin views eða scheduled database jobs (kaflar 17.1 og 17.5).
- Allur gagnagrunnskóði er handskrifað SQL í `/SQL`, númerað eftir keyrsluröð og nægir til að byggja grunninn frá grunni (kafli 17.12).
- Breytingar eru handskrifaðar migration-skrár í `/SQL/migrations`, nefndar eftir útgáfunúmeri; ORM-migrations eru óheimilar (kafli 17.11).
- Óheimilar skemabreytingar í rekstri: endurnefning, breyting á gagnatýpum, fjarlæging dálka eða taflna, breyting á lyklum (kafli 17.10).
- Gagnagrunnsnotandi þjónustu hefur aðeins `SELECT`, `INSERT`, `UPDATE`, `DELETE` (kafli 17.4).
- Surrogate lyklar; kennitölur eru aldrei primary keys (kafli 17.9). Gögnum er ekki eytt (hard delete) heldur merkt óvirk, nema lagaheimild liggi fyrir, og þá er eyðing rekjanleg (kaflar 17.5 og 17.6).
- Gagnalíkan og migrations eru varanlegir hlutar lausnar: ræddu þá við verkkaupa og skráðu í ADR áður en þeir eru innleiddir (kafli 11.1.10.2).
- **Æfing:** Láttu verkfærið bæta töflu og migration-skrá við `SQL/` í `dotnet-backend-reference` og skrifa repository-aðferð með færibreytum (parameterised) sem notar hana. Notaðu aðeins tilbúin prófunargögn. Skrifaðu stutta ADR fyrir töfluna.

### Dagur 5: Prófanir og gæðahlið
- Viðurkennd prófunarframework, t.d. xUnit; heimasmíðuð óheimil (kafli 13.2; viðauki „Prófunarrammar“). Í viðmiðunarsöfnunum er notað xUnit og Moq ásamt prófunarsafni verkkaupa (`Tests/UnitTestFramework`).
- Þekja: **≥ 80% á nýjum kóða** og **≥ 65% heildarþekja sem má ekki lækka milli útgáfa**; annars er PR hafnað (kafli 13.2.1).
- Meginlínur þjónustufalla hafa a.m.k. eitt próf fyrir eðlilega virkni og eitt fyrir villumeðhöndlun; hver skilgreind krafa á a.m.k. eitt skráð próf (kaflar 13.1.2 og 13.2.1).
- Samþættingarpróf fyrir alla aðgengilega endapunkta, keyranleg sjálfvirkt og samhliða í CI, óháð handvirkri gagnagrunnsuppsetningu og raunverulegri auðkenningarþjónustu (kafli 13.2.3).
- Viðmótspróf í lágmarki, með Playwright eða Cypress gegn hermdum bakenda (kafli 13.2.4).
- Heiti prófa: `Fall_Tilvik_Niðurstaða`, t.d. `Add_SingleNumber_ReturnsSameNumber` (viðauki „Prófunarrammar“).
- `ExcludeFromCodeCoverage` aðeins með `Justification` og samþykki; aldrei til að ná þekjumörkum (kafli 13.2.2).
- Prófanir í `Tests/UnitTests/`, `Tests/IntegrationTests/`, `Tests/UITests/`, prófunargögn í `Tests/UnitTests/TestData/` (viðauki „Lagskipting“).
- **Æfing:** Láttu verkfærið koma manager-klasanum frá degi 3 yfir 80% þekju og bæta við samþættingarprófi fyrir endapunktinn (eðlileg virkni og villa). Athugaðu sjálfur að prófin prófi hegðun, ekki aðeins línur.

## 2. hluti: Framendi (dagar 6 til 8)

### Dagur 6: Razor Pages og þýðingar
- Server-side rendering; domain flæði, stöðustjórnun, heimildir og öryggi eru á netþjóni. Viðmið: sé allur framendakóði fjarlægður glatast engin viðskiptaregla (kaflar 8.2 og 8.2.1).
- Lausnin ræsist að fullu með einni skipun eða Run-hnappi í þróunarumhverfi (kafli 8.2).
- `Pages/` skipt í ASP.NET Areas og Razor Class Libraries eftir virknisviði (viðauki „Lagskipting“). PageModels, handlers, partials, layouts, tag helpers.
- UI íhlutasafn verkkaupa sem TagHelpers og hönnunarkerfi verkkaupa (kafli 8.3; viðauki „Stöðluð forritunarstöfn“).
- Allt viðmót styður a.m.k. íslensku og ensku; stöðugir þýðingarlyklar, t.d. `viewPatient.close`; dagsetningar og tölur fylgja tungumáli (kafli 10.3). Með Razor eru notaðar `.resx` skrár með `Directorate.Health.Library.AspRclLocalization` (`.agent/standards/ui/localization.md` í `dotnet-frontend-reference`).
- **Æfing:** Láttu verkfærið bæta síðu með formi og server-side validation við `dotnet-frontend-reference`, með öllum texta í `.is.resx` og `.en.resx`. Rýndu niðurstöðuna og leiðréttu með nýjum fyrirmælum til verkfærisins, ekki með handvirkri breytingu.

### Dagur 7: HTMX, auðkenning og heimildir
- HTMX er hjálpartæki: heimilt fyrir hlutaendurnýjun og einfaldar aðgerðir, óheimilt fyrir domain flæði í vafra, flókna stöðu á client eða eftirmynd SPA (kafli 8.2.1.2). JavaScript aðeins sem hjálpartæki (kafli 8.2.1.3).
- Sterktegunduð nöfn mynduð með `Directorate.Health.Library.AspRclSourceGenerators` (t.d. `HxTargets`) í stað strengja, out-of-band swaps í stað JavaScript, endurauðkenning HTMX beiðna (`.agent/standards/ui/htmx-patterns.md`).
- Auðkenning með lausnum verkkaupa, aldrei sérsmíðuð: rafræn skilríki gegnum Ísland.is með stöðluðum söfnum, MFA í öllum lausnum með notendaviðmóti, auðkenningarsöfn aðeins í stöðugum útgáfum (kaflar 12.1, 12.2 og 12.4; `.agent/standards/authentication/island-is.md`).
- Auðkenningarupplýsingar í httponly session cookie; ekkert í localStorage (kafli 12.4).
- Heimildir eru claims-based á sniðinu `<Scope>-<Operation>`, t.d. `PatientSummary-Read`; engar role-based heimildir og engar heimildaákvarðanir í framenda (kafli 12.3).
- **Æfing:** Láttu verkfærið breyta forminu frá degi 6 svo það uppfæri partial á staðnum með HTMX, og verndaðu síðuna með heimild á `<Scope>-<Operation>` sniði. Skrifaðu próf sem sýnir að netþjónninn hafni beiðni án heimildar.

### Dagur 8: React og aðgengi
- React á við þegar viðmótið er einfalt, talar við .NET forritunarskil og má endursmíða með gervigreindarverkfærum; ekki þegar þörf er á flókinni stöðu, BFF eða Node.js í rekstri (kaflar 8.2.2.1 og 8.2.2.11).
- Tvær útfærslur, valdar í ADR (kafli 8.2.2.2): **React-einingar** í afmörkuðu svæði Razor-síðu, án eigin leiðarkerfis, án pökkunar, þýddar með TypeScript-þýðanda í smíði .NET lausnarinnar og með söfn vistuð í kóðageymslu og hlaðin með import maps (kaflar 8.2.2.3 og 8.2.2.10); **hýst React-viðmót** afhent úr `wwwroot` sömu ASP.NET þjónustu, þar sem Vite er heimilt ef smíðin er hluti af smíði .NET lausnarinnar. Leiðarkerfi í vafra aðeins í hýstu viðmóti með samþykktri ADR (kafli 8.2.2.4).
- **Smíðaaðferð:** framendakóði eingöngu með gervigreindarverkfærum; handvirkar breytingar aðeins í stillinga- og staðfæringaskrám; verksali staðfestir skriflega (kaflar 8.2.2.7, 8.2.2.12 og 8.2.2.13).
- Tæknistafli: TypeScript strict, React, innbyggð React stöðustjórnun, `fetch` eða OpenAPI-mynduð þjónustulög og týpur, Vitest eða Jest með React Testing Library í CI. Óheimilt: Next.js og önnur meta-framework með þjónakeyrslu, Redux/Zustand o.þ.h., umfangsmikil UI-söfn, GraphQL, SSR í React, ytri efnisveitur (CDN) í keyrslu, Node.js í rekstri. Gagnasóknarsöfn á borð við TanStack Query aðeins rökstudd í ADR (kaflar 8.2.2.5, 8.2.2.8 og 8.2.2.9).
- Staða er sjálfgefið á netþjóni; framendi sýnir ekki breytingu fyrr en netþjónn hefur staðfest hana. Viðmið: endurhlaðin síða glatar engu sem ekki má sækja aftur (kafli 8.2.2.5).
- Gæðatól (viðauki „Kóðastíll og gæðatól“): ESLint með flat config (`eslint.config.js`) byggt á reglusetti verkkaupa úr sniðmátum, `typescript-eslint` (strict-type-checked), `eslint-plugin-import` með `no-restricted-paths`, og `eslint-plugin-react`, `eslint-plugin-react-hooks` og `eslint-plugin-jsx-a11y` sem villur; snið með Prettier. Í `tsconfig.json` m.a. `strict`, `noImplicitReturns`, `noUnusedLocals`, `noUnusedParameters`, `exactOptionalPropertyTypes`.
- Möppuskipan hýsts viðmóts: `src/components/`, `src/pages/`, `src/services/` (eða `src/api/`), `src/types/`, `src/hooks/`, `src/locales/`, `Tests/`, mest þrjú stig, undirmöppur bera sömu heiti og virknisvið í `Endpoints/`. React-einingar: frumkóði í `Frontend/<Heiti>/`, söfn í `wwwroot/js/lib/` (kafli 9.5.5; viðauki „Lagskipting“).
- Aðgengi: WCAG 2.2 A og AA ásamt 15 völdum AAA skilyrðum; WAI-ARIA í lausnum fyrir almenning; sjálfvirkar aðgengisprófanir í CI og prófun með skjálesara fyrir hverja útgáfu (kafli 14). Hönnun fylgir hönnunarkerfi verkkaupa og samþykktum skjámyndum eða frumgerð (kafli 8.3; hönnunarhandbók, „Hönnun og þróun á lausnum“ og „Aðgengileiki og öryggi“).
- **Æfing:** Lestu `react-frontend-reference` og láttu verkfærið bera möppuskipan, `package.json`, smíði og dreifingu saman við kafla 8.2.2 og viðauka „Lagskipting“. Skráðu hvað þyrfti til að uppfylla kröfurnar sem hýst React-viðmót í ASP.NET þjónustu. Farðu loks yfir eina síðu með lyklaborði eingöngu og með skjálesara.

## 3. hluti: Afhending (dagar 9 og 10)

### Dagur 9: Stöðluð forritunarsöfn, rekstrarkröfur og öryggi
- Skylt er að nota stöðluð söfn verkkaupa þar sem þau eiga við (kafli 10.5): Dapper hjálparföll, FastEndpoints viðbætur, `/version`, heilsuathuganir, Prometheus mælingar, logging, middleware, auðkenning, DI og UI.
- Logging: structured JSON á ECS sniði í stdout/stderr, aldrei í skrár; WARNING og hærra í rekstri; `trace.id` og `span.id` í öllum færslum; engar kennitölur, heilsufarsupplýsingar eða leyndarmál í loggum (kaflar 19.4 til 19.7). Viðmiðunarsöfnin nota Serilog gegnum staðlaða pakkann (`.agent/standards/logging/serilog.md`).
- Mælingar á Prometheus sniði á `/system/metrics`, aðeins aðgengilegt innan innra nets (kafli 19.1).
- Bakgrunnsvinnslur eru sjálfstæð console forrit sem keyra sem Kubernetes CronJobs; Hangfire, Quartz.NET og bakgrunnsþræðir með stöðu eru óheimil (kafli 9.2.3).
- Öryggi: söfn sem bæta sjálfvirkt við endapunktum eru óheimil; throttling og stigvaxandi töf á ógildum auðkenningum; öll söfn sem fylgja keyrsluafurð eru í kóðageymslu verkkaupa, og afrituð söfn eru skráð með heiti, útgáfu, upprunaslóð og tætigildi og vöktuð fyrir öryggisveikleikum (kaflar 10.5.2, 12.5 og 12.6).
- Virknisflögg: innbyggð virkni, t.d. `FeatureFilter` í .NET; heiti á sniðinu `<scope>.<feature>.<state>`; ekki til að fela ófullbúna eða óprófaða virkni í rekstri; fjarlægð þegar virkni er komin í notkun (kafli 10.2).
- **Æfing:** Lestu `dotnet-nuget-reference`: hvernig pakkinn er byggður, prófaður og fær útgáfunúmer (sjá `pipeline-reference` og viðauka „Útgáfunúmer og merking“). Láttu svo verkfærið finna í `dotnet-backend-reference` hvar logging, mælingar og heilsuathuganir eru skráð í `Program.cs`, og bæta við virknisflaggi samkvæmt nafnareglunni.

### Dagur 10: Kóðagreinar, rýni, gámar, skjölun og gervigreind
- Kóðagreinar `feature/<lýsing>` og `bug/<lýsing>` fyrir breytingar, `hotfix/YYYY.MM.DD-<lýsing>` eingöngu fyrir neyðarlagfæringar, og tómar útgáfubeiðnir `test/YYYY.MM.DD`, `qa/YYYY.MM.DD-rcNN` og `release/YYYY.MM.DD` (eða `-hotfixN`); **heiti PR er nákvæmlega það sama og heiti kóðagreinar**, í lágstöfum; útgáfur eru alltaf byggðar á `main` og `-rc` útgáfur fara aldrei í raunumhverfi (Handbók um afhendingu hugbúnaðar, kaflar 6.3 og 14).
- Ef þú notar GitHub Actions í eigin fork fá verkflæðisskrár forskeytið `xternal-` (viðauki „Sjálfvirkir útgáfuferlar í Github“).
- Hver PR fer í gegnum sjálfvirkt gæðamat og er hafnað ef eitthvert skref bregst (Handbók um afhendingu hugbúnaðar, kafli 7). Síðan kemur kóðarýni með yfirferðarskjali: athugasemdir flokkaðar sem Org-Policy, Security-Standard eða Best-Practice og metnar Critical, High, Medium eða Low. Critical stöðvar samþykkt; verksali svarar þeim athugasemdum sem hann er ósammála, með rökstuðningi í yfirferðarskjalinu, og lagfærir samþykktar athugasemdir (Handbók um afhendingu hugbúnaðar, kaflar 4, 9 og 11).
- PR inniheldur aðeins breytingar sem tengjast verkinu (kafli 10.1.1).
- Docker: `Dockerfile` í rót, engin þýðing og engar prófanir í Docker, keyrir ekki sem root, engin leyndarmál í einingu; einingar merktar með útgáfunúmeri og commit SHA, aldrei `latest` (kafli 18.3; viðauki „Sjálfvirkir útgáfuferlar í Github“; Handbók um afhendingu hugbúnaðar, kafli 14.6).
- Kubernetes: innviðakóði í `.kube/` fyrir GitOps og Argo CD, stöðuleysi, stillingar úr keyrsluumhverfi, leyndarmál eru gefin kerfum þegar þau eru keyrð upp í umhverfum, engar beinar breytingar í cluster (kaflar 18.2, 18.4 og 18.5).
- Skjölun: `README.md` í rót með tengli í `Docs/INDEX.md`; stutt ADR fyrir veigamiklar ákvarðanir; sequence-rit fyrir kjarnaflæði; skjölun, áætlun og ADR uppfærð í sömu PR og breytingin (kaflar 11.1.10.3 og 15).
- Gervigreind: `.agent/` mappa (Agent OS v3.0) uppfærð jafnóðum; mannleg rýni á öllum gervigreindarkóða; upplýst um verkfæri og aðferð; verkhlutar og staða í GitHub Projects, stofnaðir og uppfærðir af verkfærunum (kaflar 11.1.3, 11.1.6, 11.1.8 og 11.1.11).
- **Æfing:** Láttu verkfærið lesa `pipeline-reference/README.md` og `.github/workflows/01-pr-submitted.yml` í einu viðmiðunarsafni og búa til lista yfir allar athuganir sem PR þarf að standast; staðfestu listann sjálfur. Prófaðu þrjú greinanöfn gegn nafnareglunum. Opnaðu svo `gervigreind/README.md` og veldu þá rýniskipun sem á við þinn stafla.

## 4. hluti: Lokaverkefni (dagar 11 og 12)

Smíðaðu litla þjónustu og framenda úr sniðmátum SH (`template-repo-dotnet-backend` og `template-repo-dotnet-frontend`), með Razor og HTMX eða React innan ASP.NET framendans:

1. Dagur 11: Stofnaðu afrit (fork) af sniðmátunum, skráðu val á birtingarlagi í ADR og stofnaðu verkhluta í GitHub Projects. Láttu beinagrind beggja ræsast (hello world) og standast staðbundnu athuganirnar í `pipeline-reference` (kafli 11.1.10.5).
2. Dagur 11: Skrifaðu `plan.md` í `.agent/specs/` og útfærðu tvo endapunkta með OpenAPI skilgreiningu, SQL skriftum og migration-skrá, á `feature/` grein.
3. Dagur 12: Útfærðu síðu sem notar endapunktana, smíðaða með gervigreindarverkfæri, á íslensku og ensku, með claims-based heimild.
4. Dagur 12: Náðu þekjukröfum (≥ 80% nýr kóði, ≥ 65% heild) og keyrðu andstæða rýnilotu á eigin verk.
5. Dagur 12: Uppfærðu `README.md`, `Docs/INDEX.md`, ADR, sequence-rit, `plan.md` og `.agent/` möppuna.
6. Dagur 12: Keyrðu viðeigandi rýniskipun úr `gervigreind` á greinina, lagaðu öll Critical atriði og svaraðu öllum öðrum athugasemdum áður en þú biður um rýni.

---

## Fyrir React forritara

| Þú þekkir | Hér er það |
|---|---|
| Component | Razor partial eða síða; React íhlutur í `src/components/` eða `Frontend/<Heiti>/Components/` |
| `fetch` + state update | HTMX beiðni + partial teiknað á netþjóni; eða `fetch` í React og svar netþjóns ræður niðurstöðu |
| Express route handler | FastEndpoints endapunktur í `Endpoints/` |
| Next.js API routes / BFF | Óheimilt; allt API er í .NET |
| Vercel / Netlify / nginx fyrir SPA | Statískar skrár úr `wwwroot` ASP.NET þjónustunnar |
| Redux / Zustand | Staða á netþjóni; innbyggð React stöðustjórnun fyrir tímabundna viðmótsstöðu |
| Prisma / TypeORM | Dapper með handskrifuðu SQL |
| Prisma migrations | Handskrifaðar skrár í `/SQL/migrations` |
| Jest | xUnit + Moq (.NET); Vitest eða Jest + React Testing Library (React) |
| i18n JSON skrár | `.resx` skrár (Razor); `src/locales/` (React) |
| ESLint + Prettier | Roslyn analyzers, StyleCop og `global.ruleset` (.NET); ESLint reglusett verkkaupa + Prettier (TypeScript) |
| `.env` með leyndarmálum | Leyndarmál eru gefin kerfum þegar þau eru keyrð upp í umhverfum, aldrei í kóða |
| Feature toggle þjónusta | Virknisflögg með innbyggðri .NET virkni, `<scope>.<feature>.<state>` |

## Ráð

- Lestu README skrár sniðmátanna og `.agent/` möppuna fyrst; hver mappa í sniðmáti hefur sína README.
- Afritaðu skipulag úr viðmiðunarsöfnunum, ekki kóða. Kóði þaðan er rýndur eins og annar kóði.
- Ef viðmiðunarsafn og handbók stangast á gildir handbókin.
- Gefðu gervigreindarverkfærinu lítil, afmörkuð verk með skýrum viðtökuskilyrðum og rýndu hvert skref; samtalssaga verkfærisins kemur ekki í stað áætlunar og ADR í kóðageymslu (kafli 11.1.10.3).
- Keyrðu viðeigandi rýniskipun úr `gervigreind` á eigin breytingu fyrir hver skil.
- Spurðu tækniteymi SH snemma um útgáfu- og keyrslumál, helst áður en forritun hefst (kafli 18).

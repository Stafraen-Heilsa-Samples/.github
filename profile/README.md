# Lausnabanki stafrænnar heilsu
Tækniteymi stafrænnar heilsu (SH) heldur úti þessum lausnarbanka. Þessi banki inniheldur lausnir sem lýsa einni mögulegri útfærslu á þeim reglum og viðmiðum sem handbækur og stefnur stafrænnar heilsu lýsa.
Hægt er að sækja nýjustu útgáfu af handbókum SH hér [https://island.is/s/stafraen-heilsa/stefnur](https://island.is/s/stafraen-heilsa/stefnur)

# Efni lausnabankans
| Safn | Hvað það sýnir | Byggt á sniðmáti |
|---|---|---|
| [dotnet-backend-reference](https://github.com/Stafraen-Heilsa-Samples/dotnet-backend-reference) | Bakendaþjónusta í .NET (FastEndpoints, Dapper, handskrifaðar SQL skriftur) | `template-repo-dotnet-backend` |
| [dotnet-frontend-reference](https://github.com/Stafraen-Heilsa-Samples/dotnet-frontend-reference) | Framendi í ASP.NET Razor Pages með HTMX (þróunarhandbók, kafli 8.2.1) | `template-repo-dotnet-frontend` |
| [dotnet-nuget-reference](https://github.com/Stafraen-Heilsa-Samples/dotnet-nuget-reference) | NuGet pakki, útgáfunúmer og útgáfuferli | `template-repo-dotnet-nugetlibrary` |
| [react-frontend-reference](https://github.com/Stafraen-Heilsa-Samples/react-frontend-reference) | Framendi í React og TypeScript (þróunarhandbók, kafli 8.2.2) | `template-repo-react-frontend` |
| [pipeline-reference](https://github.com/Stafraen-Heilsa-Samples/pipeline-reference) | Hvaða sjálfvirku athuganir kóðaskil (pull request) þurfa að standast: nafnareglur greina, bygging, prófanir, kóðaþekja | |
| [gervigreind](https://github.com/Stafraen-Heilsa-Samples/gervigreind) | Skipanir (prompts) sem notaðar eru við sjálfvirka gæðarýni á kóðaskilum verksala | |

Útgáfunúmer pakka (dependencies) í lausnunum eru til viðmiðunar. Þau sýna hvaða pakkar eru notaðir, ekki hvaða útgáfur á að festa. Lausnir sem skilað er til SH skulu ávallt nota útgáfur sem innihalda nýjustu öryggisuppfærslur.

Sjá einnig [12 daga þjálfunaráætlun fyrir forritara sem eru nýir í tæknistafla SH](training.md).

# Gæðarýni á kóðaskilum
Öll kóðaskil (pull requests) fara í gegnum sjálfvirka byggingu og prófanir og eru að auki rýnd af gervigreind samkvæmt handbókum og tæknistefnu SH.
Skipanirnar sem rýnin notar eru birtar í safninu `gervigreind` svo verksalar geti rýnt eigin kóða á sama hátt áður en honum er skilað.
Handbækur og tæknistefna SH eru ávallt ráðandi ef misræmi er milli þeirra og efnis í lausnabankanum.

# Fyrivari
Lausnir í lausnabanka þessum sem og handbókum auk stefnuskjala er varpað fram eins og þær koma fyrir, án hvers kyns ábyrgðar á hugsanlegum villum sem kunna að leynast í þeim lausnum eða í meðfylgjandi texta sem sett var saman til notkunar fyrir stafræna heilsu. 

Í engu tilfelli er hægt að draga til ábyrgðar stafræna heilsu, heilbrigðisráðuneytið, embætti landlæknis eða höfunda lausnanna/handbóka eða beina til þeirra kröfum, höfða dómsmál eða annars konar ábyrgð enda eru fyrrgreindar lausnir ekki til þess fallnar að notaðar séu óbreyttar í lausnir verksala fyrir stafræna heilsu eða aðra aðila á þeirra vegum. 

Hvers kyns notkun á fyrrgreindum lausnum stafrænnar heilsu og handbókum, eins og þær koma fyrir við afhendingu til verksala, er á ábyrgð verksala sjálfs og stafrænnar heilsu að skaðlausu. 

Hanbækur, tæknistefnur og lausnir í lausnabanka er eign stafrænnar heilsu og er frekari birting óheimil nema með samþykki forstöðumanns.


# Fá aðgang
Lausnabankinn er ekki opinn almenningi heldur er hann ætlaður þeim verksölum sem vinna fyrir hönd stafrænnar heilsu. 
Hægt er að fá aðgang að bankanum með því að óska eftir aðgangi frá tækniteymi SH eða á sh@hrn.is. 

# Réttleiki og ábyrgðir
Athugið að stafræn heilsa tekur enga ábyrgð á mögulegum villum sem kunna að vera í lausnum í lausnarbanka sínum og er ekki ætlast til að kóðinn þar sé notaður óbreyttur eða órýndur í lausnir verksala fyrir SH eða aðra aðila á þeirra vegum.
Verksali tekur fulla ábyrgð á þeim kóða og þeirri ákvörðun að nota kóða sem sýndur er í þessum lausnabanka í lausnir unnar fyrir SH.

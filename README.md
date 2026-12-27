# korkoll-data

Appen **KörKoll** (el eller bensin – vad kostar milen?) och dess öppna datafiler.

## Ladda ner appen

<!-- appen -->
[Ladda ner KörKoll 0.2.1](https://github.com/froddzei/korkoll-data/raw/main/app/korkoll-3.apk)
<!-- /appen -->

För Android 8 och nyare. Gratis, utan reklam och utan konto. Öppna filen när den laddats ner och tillåt
installationen när telefonen frågar. Sedan uppdaterar appen sig själv härifrån.

## Datafilerna

Appen hämtar
`manifest.json` högst en gång per dygn och laddar ner en fil bara när dess kontrollsumma ändrats.
Så når en ny skatteändring eller ett nytt prisunderlag alla användare utan att en ny version av appen
behöver släppas.

Appen kontrollerar varje fil innan den används (giltig JSON, rimliga värden, inte äldre än den som
följer med appen). Annars används filen som följer med appen. En ny version av appen installeras bara om den
har samma signatur som den installerade. Ingenting skickas till repot – GitHub
ser bara telefonens IP-adress, som vid all hämtning på nätet.

## Filer

| Fil | Innehåll | Källa |
|---|---|---|
| `fuel/tax_changes.json` | Beslutade skatteändringar på drivmedel, kr/l inkl. moms, med källa per rad | [Skatteverket – Skatt på bränsle](https://www.skatteverket.se/foretag/skatterochavdrag/punktskatter/energiskatter/skattpabransle.4.15532c7b1442f256bae5e56.html) |
| `fuel/oil_outlook.json` | Brent-prognos per månad, hur mycket oljepriset i kronor brukar svänga, och hur mycket pumppriset följer oljan | [EIA Short-Term Energy Outlook](https://www.eia.gov/outlooks/steo/) och FRED (DCOILBRENTEU, DEXSDUS) – public domain. Genomslaget är skattat på kedjornas listpriser 2023– |
| `electricity/tax_rates.json` | Energiskatt på el per år (öre/kWh exkl. moms) och avdraget i vissa nordliga kommuner, med källa per rad | [Skatteverket – Skatt på el](https://www.skatteverket.se/foretag/skatterochavdrag/punktskatter/energiskatter/skattpael) |
| `electricity/grid_tariffs.json` | Rörlig nätavgift per år för nätägare med förval i appen (öre/kWh inkl. moms) och om helgdagar är övrig tid, med källa per rad | [Vattenfall Eldistribution – Säkringsabonnemang 16–63 A](https://www.vattenfalleldistribution.se/abonnemang-och-avgifter/avtal-och-avgifter/elnatsavgifter/sakringsabonnemang-16-63a/) (prislistor som pdf) |
| `electricity/outlook.json` | Säsongsmönster, elhandlarnas påslag och spann per elområde för elpriset 3–12 månader fram – bara sammanfattande tal, inga prisserier | Skattat på Energimyndighetens/SCB:s statistik [Elpriser och elavtal](https://www.statistikdatabasen.scb.se/pxweb/sv/ssd/START__EN__EN0301__EN0301A/SSDManadElhandelpris/) (CC0) |
| `app/version.json`, `app/korkoll-N.apk` | Senaste versionen av appen, med storlek och SHA-256 | Byggs från appens källkod |
| `manifest.json` | Format, publiceringsdatum och SHA-256 per fil | – |

Bara uppgifter från offentliga källor ligger här. Kedjornas prishistorik och Nord Pool-baserade
elpriser följer bara med appen och sprids inte vidare som egna filer.

## Uppdatering

Filerna skapas av verktygen i appens repo (`tools/update_oil_outlook.py`,
`tools/update_electricity_outlook.py`, `tools/publish_data.py`, `tools/publish_app.py`)
och uppdateras månadsvis via en pull request som granskas innan den mergas. Ändra inte filerna för
hand – en trasig eller orimlig fil ignoreras av appen, men en felaktig skattesats skulle synas för alla.

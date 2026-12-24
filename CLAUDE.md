# korkoll-data

Datafiler och nya versioner som appen KörKoll hämtar från `https://raw.githubusercontent.com/froddzei/korkoll-data/main/`.

- Ändra aldrig filerna för hand. De skapas i appens repo (froddzei/elbens) med `tools/publish_data.py`,
  som kopierar `core/src/main/resources/fuel/{tax_changes,oil_outlook}.json` och
  `core/src/main/resources/electricity/{tax_rates,grid_tariffs,outlook}.json` hit och skriver `manifest.json`.
- `app/` skapas med `tools/publish_app.py` i froddzei/elbens. Lägg aldrig dit en fil på annat sätt: fel signatur
  stoppar alla uppdateringar, och en inbyggd API-nyckel skulle bli synlig för alla.
- Repot är öppet. Inga personuppgifter i filer eller commits – använd en noreply-adress som avsändare.
- Jobba i en egen gren och öppna en pull request – en merge till `main` når alla användare inom ett dygn.
- Bara beslutade skattesatser (Skatteverket), public domain-data (EIA, FRED) och sammanfattande tal skattade på
  öppna data (Energimyndigheten/SCB, CC0). Lägg inte till kedjornas prishistorik eller Nord Pool-elpriser här.
- Ta aldrig bort en period ur `electricity/tax_rates.json` – appen räknar historiken på dem och vägrar en sådan fil.
- Manifestets `format` är 1. Ändras formatet förstår äldre appar det inte – öka bara om appen stöder det nya.

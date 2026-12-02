# Live numbers from the Google Sheet

The website's map and counts can update on their own when the team adds a row to the report log
("Denuncias Alerta Chirimacha", tab `DENUNCIAS`). A small Google Apps Script, attached to the sheet,
counts the reports and hands the website **only district totals by year**. The sheet stays private.

```
Google Sheet (private)  ──►  Apps Script web app  ──►  website (counts, map, table)
names, phones, addresses      totals per district       nothing personal ever leaves the sheet
```

If the script is not set up, or Google is down, the site shows the last snapshot that was built
into the page (`site/data/reports.json`). Nothing breaks.

## Set it up (once, about 5 minutes)

The script has to live in a Google Sheet you can edit. There are two ways:

- **You can edit the team's sheet:** attach the script to it (skip step 3).
- **You can only view the team's sheet:** make a copy (**Archivo → Crear una copia**) or use any sheet you own,
  attach the script there, and do step 3 so it reads the team's sheet. A copy on its own never gets the team's
  new rows; with step 3 the script reads the team's sheet every time, so the copy's own rows don't matter.

1. Open the sheet. Menu **Extensiones → Apps Script** (English: Extensions → Apps Script).
2. Delete the sample code in `Code.gs` and paste in the whole of [`Code.gs`](Code.gs) from this folder
   (on GitHub, the "Copy raw file" button copies it). Save (disk icon). Name the project "Alerta Chirimacha – totales".
3. Only if the script is not in the team's sheet: **Configuración del proyecto** (gear icon, Project Settings) →
   **Propiedades de la secuencia de comandos** (Script properties) → **Agregar** (Add):
   - Propiedad: `SOURCE_SHEET_ID`
   - Valor: the team's sheet ID, the long code between `/d/` and `/edit` in its address.
   Save. Keep the ID there only: never put it in this repository.
4. Back in the editor, pick `previewTotals` in the function menu and press **Ejecutar** (Run). Google asks for
   permission the first time: choose your account, and if it says the app isn't verified, click **Configuración
   avanzada → Ir a Alerta Chirimacha – totales** (Advanced → Go to …), then **Permitir** (Allow). If step 3 is set,
   the permission covers your Google Sheets because the script opens the team's sheet; it only reads six columns.
   Open **Registro de ejecución** (Execution log): you should see the same totals as the website, and no names or phone numbers.
5. **Implementar → Nueva implementación** (Deploy → New deployment). Gear icon → **Aplicación web** (Web app).
   - Descripción: `totales para el sitio web`
   - Ejecutar como: **Yo** (Me)
   - Quién tiene acceso: **Cualquier persona** (Anyone)
   Press **Implementar**.
6. Copy the **URL de la aplicación web**. It looks like `https://script.google.com/macros/s/AKfy…/exec`.
   Open it in a browser: you should see a short block of numbers (JSON), nothing else.
7. Put the URL in `site/data/live.json`:
   ```json
   {"url": "https://script.google.com/macros/s/AKfy…/exec"}
   ```
   then rebuild the page from `site/source`:
   ```
   python3 build.py template.html ../data ../index.html
   ```

From then on, every visit to the site asks the script for the numbers. The script recomputes at most every
10 minutes, so a new row appears on the site within about 10 minutes.

The script runs as the person who deployed it. If that person loses access to the team's sheet, the script stops
answering and the site goes back to its built-in snapshot; deploy it again from someone who has access.

### "Anyone" means the totals are public, not the sheet

"Cualquier persona" lets the website read what the script returns: the same district totals the site already
shows. It does **not** share the sheet. Some university or work Google accounts block "Anyone"; if the option is
missing, deploy from a personal account that has edit access to the sheet, or ask the account's admin.

### When you change the script

Edit `Code.gs` in the Apps Script editor, then **Implementar → Gestionar implementaciones → editar (lápiz) →
Versión: Nueva versión → Implementar**. This keeps the same URL. A *new* deployment would give a new URL, and
then `live.json` has to change too.

## Rules the script follows

The same as [`tools/aggregate_reports.py`](../aggregate_reports.py), which makes the snapshot. If you change one,
change the other.

- Counts rows whose `ACTIVIDAD` is `DENUNCIA` or `REPORTE`.
- "Confirmed" means `TAXO_INSECTO_DENUNCIA` contains *Triatoma infestans*.
- Only districts of Arequipa province go on the map. El Pedregal is in Majes (Caylloma), so it is counted
  outside the province even when `PROVINCIA` says Arequipa.
- Spellings like `CERCADO`, `ASA` or `HUNTER` are matched to the district names on the map.
- Empty cells written as `NA` or `NULL` count as empty.
- Dates can be real dates or text like `25/11/2026` (day/month/year).
- It reads only six columns: `ACTIVIDAD`, `FECHA`, `ANO`, `PROVINCIA`, `DISTRITO`, `TAXO_INSECTO_DENUNCIA`.
  It finds them by their header, so the column order can change, but the headers must keep these names.

## Privacy

- Never change `doGet` to return rows, names, phone numbers, addresses, household codes (`UNICODE`) or photo links.
- Never use **Archivo → Compartir → Publicar en la web** on the sheet, and never make the sheet "anyone with the link".
- If the sheet moves to a new file, attach the script to the new file and redeploy (or change `SOURCE_SHEET_ID`).
- A copy made only to hold the script doesn't need the residents' data: you can clear its tabs, because the script
  reads the team's sheet. Don't delete the file itself, since the script lives in it.

# MuziekGames

Muziekspellen voor de klas, in één bestand (`index.html`):

- **Muziekbingo** met printbare kaarten (2 per A4), gestuurde volgorde zodat de bingo op het gekozen moment valt, en kaartcontrole.
- **Muziekquiz**, **Intro-quiz** en **Raad het jaar**: met teams (de docent geeft punten) of live op de telefoons van leerlingen (QR-code, Kahoot-stijl).
- Lijsten: Kerstmuziek, Hitlijst (ook online op te halen), Mix en de Top 2000 (top 100 van 2026).

Muziekfragmenten en hoezen komen van de iTunes Search API. De live quiz gebruikt Supabase Realtime (broadcast, geen database).

Leerlingen doen mee via `https://<adres>/?join=CODE`.

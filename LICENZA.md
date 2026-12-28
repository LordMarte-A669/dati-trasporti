# Licenza e fonti

Questi file raccolgono orari di treni a scopo informativo.

- **Orari di Ferrotramviaria (FNB), Ferrovie Appulo Lucane (FAL) e Ferrovie del Gargano (FDG)**
  (`treni-FNB.json`, `treni-FAL.json`, `treni-FDG.json`): © Regione Puglia, dataset «RAP Puglia - NeTEx
  Livello 1» del Punto di Accesso Nazionale (NAP) alla mobilità multimodale, licenza
  [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.it) (licenza di default della Regione,
  confermata dal Dipartimento Transizione Digitale il 26/11/2026). Modifiche: convertiti da NeTEx a JSON,
  ritagliati sulle corse e le fermate utili, compressi. In `treni-FAL.json` gli orari superati o mancanti nel dataset
  sono corretti con quelli pubblicati da FAL (PDF dei treni e dei bus su `https://ferrovieappulolucane.it/tratta/orari/`),
  e il servizio dopo il 31/12/2026 è una proroga fatta da Sciamn.
- **Orari di Trenitalia** (`treni-TI.json`): dataset «Trenitalia NeTEx Livello 1» del NAP, pubblicato
  dall'operatore ai sensi del Regolamento delegato (UE) 2017/1926. Restano di Trenitalia; licenza non
  dichiarata nei metadati, in attesa di conferma.
- **Confini delle regioni**: ISTAT, rielaborati dal progetto openpolis/geojson-italy, licenza CC-BY-4.0
  (attribuzione: ISTAT, openpolis).
- **Scioperi**: RSS pubblica del Ministero delle Infrastrutture e dei Trasporti (`https://scioperi.mit.gov.it`),
  riuso con citazione della fonte. Il testo degli avvisi resta del Ministero.
- **Sedi universitarie (coordinate e tempi a piedi)**: © OpenStreetMap contributors, licenza ODbL.
  I centroidi degli edifici vengono da OpenStreetMap (Overpass), i minuti a piedi dal router pedonale
  `routing.openstreetmap.de` (FOSSGIS).
- **Planimetrie dei piani**: Patrimonio immobiliare, Università degli Studi di Bari Aldo Moro, dalle pagine
  "Ubicazione aule" dei dipartimenti; ridisegnate in forma semplificata da Sciamn con autorizzazione
  (prot. 303598 del 29/10/2026).
- **Lavorazione**: ritaglio dell'area e compressione fatti da Sciamn.

Gli orari sono **indicativi**: per viaggiare fanno fede le fonti ufficiali degli operatori. Nessuna garanzia
di completezza o di aggiornamento.

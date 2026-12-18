# Official norm lists

One file per market and official source, read on the date in the file. A prepared CV of a trade may name a law, a regulation or a training that a law makes mandatory only when it is an entry of one of these lists.

Each file holds the market, the list's name, the date it was read and, for each entry, the official identifier, the official title in the market's language, the address of its official page in that language and, where it is given, the short citation a CV shows (`name`, such as "D.Lgs. 81/2008"). A CV can name only an entry that has a short citation. The text of a law is never copied.

These lists hold only the entries the pilot trades use (maintenance technician, cook, administrative clerk). They grow with each trade.

## Format

```json
{
  "market": "it-IT",
  "list": "Normattiva",
  "date": "2026-12-02",
  "entries": [
    { "id": "urn:nir:stato:decreto.legislativo:2008-04-09;81",
      "title": "DECRETO LEGISLATIVO 9 aprile 2008, n. 81",
      "url": "https://www.normattiva.it/uri-res/N2Ls?urn:nir:stato:decreto.legislativo:2008-04-09;81",
      "name": "D.Lgs. 81/2008" }
  ]
}
```

The PrestoCV tool `trade-cv check --norms` refuses a list with an address that is not https, an id repeated inside the list, an empty title, a blank short citation or a date that is not a real day.

The it-IT EUR-Lex titles are the Italian titles of the Publications Office's Cellar notices (`http://publications.europa.eu/resource/celex/<CELEX>` asked in Italian), read on 2026-12-18.

## Sources

| Market | List | Publisher | Terms |
|---|---|---|---|
| all | EUR-Lex | Publications Office of the European Union | Reuse with attribution (Commission Decision 2011/833/EU, CC BY 4.0) |
| it-IT | Normattiva, Gazzetta Ufficiale | Istituto Poligrafico e Zecca dello Stato | Official acts are not protected by copyright (Law 633/1941, art. 5) |
| it-IT | Normelombardia | Consiglio regionale della Lombardia | Official acts (Law 633/1941, art. 5) |
| de-DE | Gesetze im Internet | Bundesministerium der Justiz, Bundesamt für Justiz | Laws and regulations are not protected (UrhG § 5) |
| en-GB | legislation.gov.uk | The National Archives | Open Government Licence v3.0 |
| en-IE | Irish Statute Book | Office of the Attorney General | Oireachtas (Open Data) PSI Licence, incorporating CC BY 4.0 |
| en-IE | SOLAS (Safe Pass) | SOLAS | Name and address of a training required by S.I. 291/2013 |
| es-ES | BOE | Agencia Estatal Boletín Oficial del Estado | Legal provisions are not intellectual property (LPI art. 13); reuse with attribution |
| fr-FR | Code du travail numérique, DRAAF | Ministère du Travail, Ministère de l'Agriculture | Licence Ouverte 2.0 |
| pt-PT | Diário da República | Imprensa Nacional-Casa da Moeda | Only identifiers, titles and addresses are kept |

## Known gaps

- fr-FR: the food hygiene decrees are not listed yet.
- de-DE: no federal law on electrical work was found on the portal.
- pt-PT: no law on food handlers' training was found; the duty comes from Regulation (EC) 852/2004.
- it-IT: both the 2011 and the 2025 State-Regions agreements on safety training are listed; which one applies was not checked.

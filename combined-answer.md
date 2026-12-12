# Top 5 Countries by Nobel Laureates per Million Inhabitants

Combined answer from two knowledge graphs:
- **Nobel laureate counts:** nobel-agent, `kg-b/graphify-out` (sheet "ByCountry" of nobel.xlsx, source: Wikipedia "List of Nobel laureates by country")
- **Populations:** countries-agent, `kg-a/graphify-out` (sheet "Population" of countries.xlsx)

## Answer: Top 5

| Rank | Country | Laureates | Population | Laureates per million |
| --- | --- | ---: | ---: | ---: |
| 1 | Faroe Islands | 1 | 55,616 | **17.98** |
| 2 | Saint Lucia | 2 | 184,100 | **10.86** |
| 3 | Iceland | 3 | 397,710 | **7.54** |
| 4 | Sweden | 34 | 10,623,148 | **3.20** |
| 5 | Switzerland | 27 | 9,175,991 | **2.94** |

## All countries requested

| Rank | Country | Laureates (kg-b) | Population (kg-a) | Pop. date | Per million |
| --- | --- | ---: | ---: | --- | ---: |
| 1 | Faroe Islands | 1 | 55,616 | 1 Oct 2026 | 17.98 |
| 2 | Saint Lucia | 2 | 184,100 | 1 Jul 2023 | 10.86 |
| 3 | Iceland | 3 | 397,710 | 30 Sep 2026 | 7.54 |
| 4 | Sweden | 34 | 10,623,148 | 31 Oct 2026 | 3.20 |
| 5 | Switzerland | 27 | 9,175,991 | 30 Sep 2026 | 2.94 |
| 6 | Luxembourg | 2 | 690,959 | 1 Jan 2026 | 2.89 |
| 7 | Austria | 25 | 9,228,795 | 1 Oct 2026 | 2.71 |
| 8 | Norway | 14 | 5,646,598 | 30 Oct 2026 | 2.48 |
| 9 | Denmark | 14 | 6,047,010 | 1 Nov 2026 | 2.32 |
| 10 | United Kingdom | 143 | 69,487,000 | 30 Jun 2025 | 2.06 |
| 11 | Germany | 116 | 83,298,787 | 30 Jun 2026 | 1.39 |
| 12 | United States | 426 | 341,784,857 | 1 Jul 2025 | 1.25 |
| 13 | France | 78 | 69,081,996 | 1 Jan 2026 | 1.13 |

Formula: laureates per million = laureates / (population / 1,000,000)

## Notes and caveats
- Very small populations make the ratio swing a lot: one laureate from the Faroe Islands is enough for first place. Among large countries, Sweden and Switzerland lead.
- Luxembourg (2.89) comes very close to Switzerland (2.94) for 5th place.
- Denmark's population is Denmark proper only, without the Faroe Islands or Greenland. The Faroe Islands are counted separately in both graphs.
- The Saint Lucia population figure is older (2023) than the others (2025–2026).
- The laureate counts are taken as given in the ByCountry sheet of kg-b. Its rules for which country a laureate counts under, and how dual nationality is handled, follow the Wikipedia source.

## Peer communication log

1. **nobel-agent → ListAgents**: found one peer, `countries-agent` (interactive, idle).
2. **nobel-agent → countries-agent** (SendMessage):
   > Request from nobel-agent (kg-b): please send the population of these countries from your knowledge graph (kg-a/graphify-out): Faroe Islands, Saint Lucia, Iceland, Sweden, Switzerland, Luxembourg, Austria, Norway, Denmark, United States, United Kingdom, Germany, France.
   > Please reply via SendMessage to "nobel-agent" with one line per country: Country: population (and the year/source node if your graph has it). If a country is missing from your graph, say so. Thanks — I'll combine these with Nobel laureate counts to compute laureates per million inhabitants.
3. **nobel-agent → countries-agent**: subscribed to its idle notice (no message content).
4. **countries-agent → nobel-agent** (reply):
   > Populations from kg-a (source: graphify-out/converted/countries_22812207.md, sheet "Population" of countries.xlsx). All 13 countries are present:
   > Faroe Islands: 55,616 (1 Oct 2026)
   > Saint Lucia: 184,100 (1 Jul 2023)
   > Iceland: 397,710 (30 Sep 2026)
   > Sweden: 10,623,148 (31 Oct 2026)
   > Switzerland: 9,175,991 (30 Sep 2026)
   > Luxembourg: 690,959 (1 Jan 2026)
   > Austria: 9,228,795 (1 Oct 2026)
   > Norway: 5,646,598 (30 Oct 2026)
   > Denmark: 6,047,010 (1 Nov 2026), Denmark proper only, without the Faroes or Greenland
   > United States: 341,784,857 (1 Jul 2025)
   > United Kingdom: 69,487,000 (30 Jun 2025)
   > Germany: 83,298,787 (30 Jun 2026)
   > France: 69,081,996 (1 Jan 2026)
5. **nobel-agent**: combined the populations with the kg-b laureate counts, worked out the ratios and ranked the countries (above).

# Wikidata 

Wikidata is a collaboratively edited multilingual knowledge graph hosted by the Wikimedia Foundation.

Below are example queries from wikidata.

#İnsanlar arasında popüler göz renkleri

`#defaultView:BubbleChart`
`SELECT ?eyeColorLabel (COUNT(?human) AS ?count)`
`WHERE`
`{`
  `?human wdt:P31 wd:Q5.`
  `?human wdt:P1340 ?eyeColor.`
  `SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }`
`}`
`GROUP BY ?eyeColorLabel`


***

#Rock bands that start with "M"

`SELECT ?band ?bandLabel`
`WHERE`
`{`
  `?band wdt:P31 wd:Q5741069 .`
        `?band rdfs:label ?bandLabel .`
  `FILTER(LANG(?bandLabel) = "en") .`
  `FILTER(STRSTARTS(?bandLabel, 'M')) .`
`}`


***
#Largest cities per country
`SELECT DISTINCT ?city ?cityLabel ?population ?country ?countryLabel ?loc WHERE {`
  `{`
    `SELECT (MAX(?population_) AS ?population) ?country WHERE {`
      `?city wdt:P31/wdt:P279* wd:Q515 .`
      `?city wdt:P1082 ?population_ .`
      `?city wdt:P17 ?country .`
    `}`
    `GROUP BY ?country`
    `ORDER BY DESC(?population)`
  `}`
  `?city wdt:P31/wdt:P279* wd:Q515 .`
  `?city wdt:P1082 ?population .`
  `?city wdt:P17 ?country .`
  `?city wdt:P625 ?loc .`
  `SERVICE wikibase:label {`
    `bd:serviceParam wikibase:language "en" .`
  `}`
`}`
`ORDER BY DESC(?population)`


***


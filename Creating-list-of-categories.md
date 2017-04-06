```
SELECT ?commons
WHERE {
  ?item wdt:P1435 ?heritage .
  ?item wdt:P17 wd:Q36 .
  ?item wdt:P373 ?commons .
  SERVICE wikibase:label { bd:serviceParam wikibase:language "pl" }
}
```
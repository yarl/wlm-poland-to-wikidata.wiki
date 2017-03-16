```
SELECT ?item ?itemLabel ?adminLabel ?admin2Label
WHERE
{
	{ ?item wdt:P31 wd:Q515 } UNION { ?item wdt:P31 wd:Q3558970 } .
  	?item wdt:P17 wd:Q36 .
  	?item wdt:P131 ?admin . ?admin wdt:P131 ?admin2 . ?admin2 wdt:P131 ?admin3
	SERVICE wikibase:label { bd:serviceParam wikibase:language "pl" }
}
ORDER BY ?itemLabel
```

**wieś**
- `.*(Q[0-9]+)\t(.*)\t(.*)\tpowiat (.*)`
- `"$2@$3@$4": "$1",`

**miasto grodzkie**
- `.*(Q[0-9]+)\t(.*)\tpowiat (.*)\t.*`
- `"$2@$2@$3": "$1",`

**cleanup**
- `.*entity.*\n`
- ` `

```
SELECT ?item ?itemLabel
WHERE
{
	?item wdt:P31 wd:Q515 .
  	?item wdt:P131 ?admin . ?admin wdt:P131 wd:Q36
	SERVICE wikibase:label { bd:serviceParam wikibase:language "pl" }
}
ORDER BY ?itemLabel
```

**miasto**
- `.*(Q[0-9]+)\t(.*)`
- `"$2@$2@$2": "$1",`
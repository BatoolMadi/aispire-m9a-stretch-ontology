# Sample SPARQL Queries

## 1. Subclass-Aware Query

```sparql
PREFIX : <http://example.org/music/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?artist
WHERE {
  ?artist a ?type .
  ?type rdfs:subClassOf* :Artist .
}
```

## 2. SKOS-Disambiguated Query

```sparql
PREFIX : <http://example.org/music/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT ?entity
WHERE {
  ?entity (skos:prefLabel|skos:altLabel) "Queen Band" .
}
```

## 3. Find Songs and Their Albums

```sparql
PREFIX : <http://example.org/music/>

SELECT ?song ?album
WHERE {
  ?song a :Song ;
        :belongsTo ?album .
}
```
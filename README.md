# Music Library Ontology

## Domain

I chose a music library domain because it is simple, familiar, and contains clear relationships between artists, albums, and songs.

## Entity Types and Relationships

Classes:

- Artist
- RockArtist (subclass of Artist)
- Album
- Song

Relationships:

- Album -> createdBy -> Artist
- Song -> belongsTo -> Album

## Non-Obvious Modeling Decision

I modeled RockArtist as a subclass of Artist instead of creating a separate unrelated class. This allows queries to retrieve all artists, including rock artists, through the class hierarchy.

## rdfs:subClassOf Usage

RockArtist is defined as a subclass of Artist:

```ttl
:RockArtist rdfs:subClassOf :Artist .
```

This enables subclass-aware SPARQL queries using `rdfs:subClassOf*`.

## SKOS Usage

Queen includes:

```ttl
skos:prefLabel "Queen"
skos:altLabel "Queen Band"
```

This allows searches using either the preferred label or an alternative label.

## Optional Property

The property `releaseYear` is intentionally present on Album21 but omitted from HybridTheory.

This demonstrates an OPTIONAL-style property because some instances contain it while others do not.
# Music knowledge graph

We'll bring Shaniapedia, the BLACKPINK Wiki and the Aya Nakamura Wiki into one graph. The three wikis use different song templates, but we want one SPARQL query to find songs across all of them. For albums, we'll get the track lists from MusicBrainz.

We'll each lead four of the eight course requirements.

| Muhammad Noor Ul Ain | Nimra Fayaz |
|---|---|
| Write the MediaWiki extractor, starting with Shaniapedia. Give each article its own entity, even if it has no infobox. Turn the infobox fields and links between articles into RDF. | Choose Schema.org terms for songs, albums and artists. Map the BLACKPINK and Aya Nakamura song fields to the same terms Muhammad uses for Shaniapedia. |
| Use the wiki templates to write SHACL shapes for every class we use. Run them on the finished graph and check any values they flag. | Add labels in other languages wherever a source gives us a name or title. Keep its language tag so we can ask for labels in a particular language. |
| Set up the music dataset in Fuseki and document how to load the Turtle file and query it over HTTP. Write the SPARQL query that supplies the triples for Nimra's web pages. | Build the Linked Data interface. Each entity, class and property should open as an HTML page in a browser. A request for Turtle at the same address should return its RDF description. |
| Show how SPARQL can follow the class hierarchy to find an implicit fact, such as a song belonging to the broader class of creative works. | Link entities to their original wiki pages and to verified entries in other knowledge graphs. Use `owl:sameAs` in a query to find incoming and outgoing links recorded under either identifier. |

For each album, Nimra will check which MusicBrainz release matches the wiki entry. Muhammad will use that release ID to import the tracks in disc and track order. We'll record which albums we couldn't match.

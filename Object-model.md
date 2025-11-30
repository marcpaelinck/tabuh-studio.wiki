# JSON representation of the notation files

Note: the current version of the application uses this representation as input. In the final situation the application should be able to convert notation files into this JSON format. Time values are expressed in _BaseNote_ units, i.e. in sixteenth notes.

|Root|| Represents a _score_, i.e. a notation document  |
|------|----|----|
| title | string ||
| composer | string ||
| systems | System[] ||

|System||Typically corresponds with a _gongan_.|
|------|----|----|
| id |   number   | unique id |
| gongan |   number   | id of the gongan. Is not necessarily unique. |
| starttime |   number   | start time of the first section.  |
| duration |   number   | total duration of all sections in the system |
| part | string \| null | start of a new part, e.g. _pengawak_, _pengecet_. |
| sections | Section[] | |

|Section||Typically corresponds with a _kempli beat_.|
|------|----|----|
| id |   number   | unique id within the parent system |
| starttime |   number   | Earliest attack time of the note(s) in the section. |
| duration |   number   | total duration of the section |
| tempo | [number, number] | tempo at the start and at the end of the section |
| staves | {[position: string]: Stave} | information about notes and notation for each instrument position |

|Stave||notation information for a single position |
|------|----|----|
| velocity | [number, number] | velocity (dynamics) at the start and at the end of the section (0.0 - 1.0) |
| notes|  Note[] | source for audio rendering and instrument animation |
| notation | Symbol[] | source for cursor animation |

|Note*|| information about a note and its duration |
|------|----|----|
| s | string | symbol corresponds with a specific note - instrument - stroke combination |
| t | number | attack (start) time of the note. |
| d | number | duration of the note. |

\* Note elements can overlap in time, meaning that a note can be sustained until after the next note is played on the same instrument.

|Symbol* || a note or rest as it appears in the original notation.|
|------|----|----|
| s | string | symbol. |
| t | number | attack (start) time of the note or rest. |
| d | number | duration of the note or rest. |

\* The difference between Note and Symbol is that Symbol elements also contain rests (both note extensions '-' and silences '.'). The duration of a symbol lasts until the start of the next note and is typically equal to the duration of a base note (With a few exceptions rare exceptions).

## Symbol -> sample mapping
### Unique mapping
If the notation refers to a single instrument position, the combination `[symbol, instrument]` should uniquely define a sample.  
In case of 'shorthand' notation, the combination `[symbol, instrument, position]` should uniquely define a (mp3) sample.  
Shorthand notation can refer to:  
  - omitting octavation (underdot or overdot) where this does not cause ambiguity (e.g. notation for an individual reyong position)
  - writing notation for a group of positions (e.g. `gangsa` which refers to four positions: `pemade polos`, `pemade sangsih`, `kantilan polos` and `kantilan sangsih`.  

### Eliminating the use of a notation alphabet in the object model.
If we want to facilitate the use of multiple notation alphabets, we should consider eliminating the alphabet in the object model. We could use the following formal mapping for this purpose:
```
[symbol, instrument] -> [instrument, key, stroke, muting]
```
`key` - 'part of the instrument' that is being struck:
- For gangsa-types: the key (Balinese: _daun_).
- For reyong, trompong: the chime.
- For the gong section (considered as a single instrument): the individual instrument (GONG, KEMPUR, KEMONG)
- For the kendang: the hide (left or right).
- For ceng-ceng kopyak: the flat side (regular playing style) or the rim (holding one cymbals perpendicular to the other).
- Some instruments such as kempli, ceng-ceng kecek only have one `key`.  

`stroke` - the way the `key` is struck:
- reyong, kempli: striking on the knob or on the rim.
- kendang: the various stroke types kep, pak, de, tut, kung, cung, ...  

`muting`:
- open: no muting, the instrument is let to attenuate by itself.
- abbreviated: the key is muted immediately after the stroke (mostly used with gangsa type).
- muted: the key is muted while it is being struck.

Note: the sound of a kendang stroke can be modified by pressing the opposite hide inward. This effect might also be added to the `muting` types. In that case the term `effect` might be more appropriate than `muting`.


## json alternatives

Using one of these alternatives should reduce the loading time and CPU usage.

| Description       | Human-Readable? | Key Strengths                                                                 | Key Trade-offs                                                                                   | Best For                                                                                      |
|-------------------|------------------|--------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| JSON              | Yes              | Universal adoption, easy to read and debug, no schema needed.                 | Larger size, slower parsing than binary formats.                                                 | Public APIs, configuration files, quick prototyping.                                          |
| UBJSON            | Partially (via hex editor) | 100% JSON compatibility, more compact than JSON, faster parsing, rich numeric type support. | Less human-readable than pure text JSON; community-driven spec rather than formal standard like CBOR. | High-performance REST APIs seeking a drop-in binary optimization for JSON, data storage.      |
| MessagePack       | No               | Very fast, simple setup, good for network transmission, no schema needed.     | Not human-readable; less widely adopted than JSON.                                               | Network communication, resource-constrained environments (mobile/embedded).                  |
| CBOR              | No               | Highly compact, efficient parsing, designed for constrained devices, IETF standard. | Not human-readable; less mainstream tooling than Protobuf/MessagePack.                           | IoT applications, constrained networks, firmware manifests.                                   |
| Protocol Buffers  | No               | Extremely fast serialization/deserialization, highly compact data size, strong type safety, supports schema evolution. | Requires schema definition and code generation step; not human-readable.                         | High-performance RPC (gRPC), microservices communication, data storage where performance is critical. |
| Apache Avro       | No               | Strong support for schema evolution (backwards/forwards compatibility), good read/write performance. | Requires the schema to be available at both read and write time; not human-readable.             | Streaming data pipelines, long-term data storage, big data environments.                      |
| BSON              | No               | Extends JSON data types (e.g., date, binary data), efficient storage and traversal within the MongoDB ecosystem. | Tightly tied to MongoDB; can be less compact than other binary formats.                          | MongoDB applications, document databases.                                                     |
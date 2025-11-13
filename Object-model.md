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

|Note|| information about a note and its duration |
|------|----|----|
| s | string | symbol corresponds with a specific note - instrument - stroke combination |
| t | number | attack (start) time of the note. |
| d | number | duration of the note. |
This notation enables notes to 'overlap', meaning that a note can be sustained until after the next note is played on the same instrument.


|Symbol || a note or rest as it appears in the original notation.|
|------|----|----|
| s | string | symbol. |
| t | number | attack (start) time of the note or rest. |
| d | number | duration of the note or rest. |
The difference between Note and Symbol is that Symbol elements also contain rests (both note extensions '-' and silences '.'). The duration of a symbol therefore typically equals that of a base note. However there are a few exceptions.




| Key        | Level | Definition |
|------------|-------|------------|
| _System_   |   1   | Typically corresponds with a gongan. |
| _Part_     |   2   | Named part of a composition such as _pepeson_, _pengawak_, _pengecet_, _batel_. This level has two functionalities: <ol><li>Being able to add tags to the progress bar.</li><li>Being able to playback parts in a loop.</li></ol> **Not implemented yet**. |
| _Section_  |   3   | Mostly spans one kempli beat |
| _Measure_  |   4   | Notation of a single instrument within a section. Can contain multiple passes. |
| _Notes_    |   5   | List of notes. This is the source for the audio rendering and the instrument animation. Extensions (=prolongation of a note) and silences are not represented here. |
| _Notation_ |   5   | List of notation symbols, including extensions and silences. This is the source for the cursor animation (synchronized scrolling through the notation)  |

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
In the table below, the term `key` is used as a shorthand to refer to the part of the percussion instruments that is struck to play a sound: keys, chimes, cymbals etc.

| **Term**   | **Definition**    |
|------------|-------------------|
| Annotation | Playback instruction that can be added to a _Section_. There are two types of annotation: _Flow_ and _Expression_. The combination of _Notation_, _Expression_ and _Flow_ contains all the necessary information for the Playback Manager to generate the sound and animation for a score. |
| Beat | group of notes corresponding with one kempli beat. In the notation, each beat is represented in a separate _Section_. |
| Chime | Tuned kettle-shaped gongs on the reyong and trompong. The chimes are struck with a wooden sticks wrapped in string (_panggul_). |
| Expression  | Term used to denote **tempo** and **dynamics** which can be specified with _Annotations_.  |
| Flow | the sequence in which the gongans (systems) should be played. By default, the flow runs through the gongans in sequence. The flow can be modified with the use of **goto** and **loop** _Annotation_. These can be used to repeat parts of the score or to skip to a next part.|
| Gongan | Part of a score that spans one gong cycle. See System. |
| Grace Note | A superscript note preceding another note. A grace note has a short duration and is played right before the note that follows it. Grace notes do not have an octave indicator (dot above or below). Instead, the correct octave is inferred from the octave of the following note. |
| Instrument  | An instrument type, such as PEMADE or JEGOGAN |
| Instrument Group | Orchestra type, e.g. GONG_KEBYAR, SEMAR_PAGULINGAN. |
| Instrument Position | Same as Position. |
| Kempli Beat | See Beat. A kempli is an instrument that gives the beat in a Balinese gamelan orchestra. |
| Key | Brass tuned stave mounted above a bamboo resonator. The keys of gangsa-typed instruments are struck with a _panggul_ (mallet, wooden hammer). The term _key_ is sometimes used in this wiki to denote in general the sound-producing elements of any melodic instruments such as the chimes of a reyong. |
| Loop | Counter that is used during playback to keep track of the number of iterations of a _System_ that contains a **loop** annotation (see _Flow_). The _Loop_ counter is reset after the last loop iteration. This way the loop instruction can be performed again on the next _Pass_. |
| Measure | Notation of a single instrument within a section. Can contain multiple passes. |
| Metadata| instructions to the notation parser, such as tempo changes, loops and repeats.|
| Muting | Determines the muting type when striking a key OPEN: no muting. ABBREVIATED: the key is muted immediately after striking. MUTED: the key is muted while striking. |
| Notation | Human-readable transcription of a composition. When referring to a specific gongan in a score, this term denotes the lines containing the note symbols, as opposed to the lines containing directives such as dynamics or flow instructions. |
| Note    | A note is defined by four attributes: <ul><li>_tone_: For melodic instruments, this is the pitch expressed with the Balinese terms DING, DONG, DENG etc. For non-melodic instruments it represents the sound that is produced, e.g. X for striking (kempli, ceng-ceng etc.) GIR, PUR and TONG for the gongs or KA, PAK, DE, TUT etc. for the kendang.</li><li>_octave_: For melodic instruments only: the octave relative to the instrument's range. 1 = central octave, 0 = lower octave, 2 = higher octave. DING is the first note of an octave. </li><li>_stroke_: This term is introduced for melodic instruments where a key or chime can be struck in different ways, such as reyong chimes (striking the knob or ticking on the rim) </li><li>_muting_: Can have three values: OPEN (Unrestricted sounding of key or chime), ABBREVIATED (The key or chime is muted immediately after striking) and MUTED (The key or chime is muted while striking) </li></ul>|
| Octave | An octave runs from DING through DANG (or DAING for a seven-note tuning). Octaves are numbered from 0 through 2 and are relative to the instrument's range. The numbering depends on the number of octaves that are (partly) covered by the instrument. <ul><li>one octave: value = 1</li><li>two octaves: the lower octave is numbered 0, the second one 1.</li><li>three octaves: the octaves are numbered 0 through 3. Usually octaves 0 and 2 will contain fewer notes than octave 1.</li><ul/>||
| Part  | Collection of _Systems_ can be given a part name to visually organize the notation. E.g. _pepeson_, _pengawak_, _pengecet_, _batel_. These parts can also be used to enable users of the playback application to select a part of the score that should be repeated. |
| Pass | Counter used during playback mode, that is incremented each time a _System_ is played. The first pass is numbered 1. If a _System_ contains a **loop** annotation, the _Pass_ counter will not be incremented for each loop. See _Loop_ |
| Position | Corresponds with a specific part played on an instrument, e.g. PEMADE_SANGSIH, REYONG_1 (leftmost position) |
| Position | This term is used to discern the different parts that can be played on the same (type of) instrument. Possible positions are _pemade polos_ , _kantilan polos_, _pemade sangsih_, _kantilan sangsih_ and _reyong1_ through _reyong4_. If there is only one position for an instrument type, then the instrument and its position have the same name. E.g. _ugal_, _jegogan_. <br/>A notation can use aggregated positions, e.g. _gangsa polos_ for  _pemade polos_ + _kantilan polos_, _pemade_ for _pemade polos_ + _pemade sangsih_ and gangsa for all pemade and kantilan positions. |
| Score | The notation for an entire composition. Can also refer to a document containing this notation. | 
| Section  | Mostly spans one _Beat_. If the kempli is selected, a kempli beat will be added automatically at the beginning or end of each section (beginning or end depends on the gongan settings). In case of long _kebyar_ parts, Sections can be used to break up the notation for better readability. |
| Stave | Alternative term for Measure. |
| Stroke | Currently only used for the reyong, to denote whether the knob or the rim of a chime should be struck. |
| System   | Typically corresponds with a _Gongan_. However the users are free to organize the notation as they wish.  |
| Tag | the text at the beginning of a line (*comment*, *metadata* or the name of an instrument or instrument position).|
| Tone| The name of the note or sound, e.g. DONG, PAK, GIR |
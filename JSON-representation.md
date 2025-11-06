| Key        | Level | Definition |
|------------|-------|------------|
| _System_   |   1   | Typically corresponds with a gongan. |
| _Part_     |   2   | Named part of a composition such as _pepeson_, _pengawak_, _pengecet_, _batel_. This level has two functionalities: <ol><li>Being able to add tags to the progress bar.</li><li>Being able to playback parts in a loop.</li></ol> **Not implemented yet**. |
| _Section_  |   3   | Mostly spans one kempli beat |
| _Measure_  |   4   | Notation of a single instrument within a section. Can contain multiple passes. |
| _Notes_    |   5   | List of notes. This is the source for the audio rendering and the instrument animation. Extensions (=prolongation of a note) and silences are not represented here. |
| _Notation_ |   5   | List of notation symbols, including extensions and silences. This is the source for the cursor animation (synchronized scrolling through the notation)  |
The pre-processing of the .tsv notation files is performed by a Python application ([Gamelan Notation](https://github.com/marcpaelinck/gamelan-notation)). The application is set up as a pipeline of processes called _agents_ that are executed in sequence. Each agent uses the output of the previous agents as its input.

| Pipeline Step (agent) |Description|
|-|-|
| SettingsValidationAgent | Validates the configuration and user settings files. |
| NotationParserAgent  | Parses the notation into a dict structure that reflects the notation. It uses the Tatsu library in combination with ebnf grammar files. The parser has no 'knowledge' about the instruments and idiom of the music. It only checks the basic structure of the notation as described in the grammar files and reports any syntax error. |
| ScoreCreatorAgent  | Converts the results of the notation parser into a Score object: structure that is used internally. The agent uses 'knowledge' about the instruments and idiom of the music to interpret the notation. It also processes the metadata. |
| RulesAgent  | Applies transformations to individual notes according to a set of rules. In case the same notation line is used for multiple instruments, this agent duplicates the line for each instrument and converts the 'generic' notes to instrument specific notes by applying instrument rules. The agent also updates the octave of grace notes.
 also updateS grace note octaves |
| NotePatternGeneratorAgent  | Creates sequences of Note objects to emulate patterns such as _tremolo_, _rake_ or_ norot_.  |
| ScorePostprocessAgent  | Fills empty and shorthand beats and applies metadata. |
| ScoreValidationAgent  | Validates the score and performs corrections if required. |
| ExecutionCreatorAgent  | Takes care of the execution or 'performance' of a score. This consists of applying musical expression (dynamics, tempo) and flow (GOTO, LOOP and SEQUENCE). |
| MidiGeneratorAgent  | Generates the MIDI output for the Midi Player app. |
| JsonGeneratorAgent  | Generates the JSON output for the Tabuh Studio app. |
| PDFGeneratorAgent  | Generates a human-readable PDF score. |
| ScoreToNotationAgent  | Generates a corrected and standardized input file. |
| MidiPlayerUpdatePartAgent, MidiPlayerUpdatePdfAgent | Both agents update the JSON settings file for the Midi Player app. |
 
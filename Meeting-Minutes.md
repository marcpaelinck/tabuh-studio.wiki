## Nov 28, 2025

### Front End
- We have been looking at the score editor [Noteflight](www.noteflight.com) which seems to have the right look-and-feel and could inspire us.
- It's important to support ease and speed of notation by enabling
    - to use the keyboard as much as possible
    - to use instrument aggregation: write a single line of notation for multiple instruments.
- The user should be able to save gongans as templates which could be reused and modified: e.g. different dynamics or slight modification in the notation such as an angsel.
- It should be possible to playback a single gongan or measure while editing. This would be a valuable functionality to help find mistakes in the notation.

### Object Model
- The object model will consist of two parts:
  - The `notation` with levels Score > System/Gongan > Section/Beat > Staff/Stave
  - The `structure` containing the flow
- The metadata can (partly?) be stored in the `structure` part.
- Templates should be marked, e.g. with a human-readable label.
- When a template is copied and modified, only the modifications would need to be stored in the object model.

### Actions
- **S** Elaborate the object model
- **S** Suggest a way to store this model on file (e.g. JSON or YAML) and (for the future situation) in a database.
- **M** Check if all metadata can be stored in the 'structure' part of the object model
- **M** Determine which steps of the notation conversion could be done 'on the fly' by the editor, and which by the player.
- **M** If any steps remain, determine how/when these should be performed.
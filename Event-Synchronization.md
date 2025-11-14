# Event Synchronization
The application generates and processes events which trigger actions such as playing a sample or animating the _panggul_ (mallet) of an instrument. These events are created each time a new composition is loaded, and are then scheduled in the Tone.js Transport instance (see the Tone.js [documentation](https://tonejs.github.io/docs)).

## Event generation
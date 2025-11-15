The application generates and processes events which trigger actions such as playing a sample or animating the _panggul_ (mallet) of an instrument. These events are created each time a new composition is loaded, and are then scheduled in the Tone.js Transport instance (see the Tone.js [documentation](https://tonejs.github.io/docs)). This is a two-step process:
1. Create action objects.
2. Schedule the events based on these actions and the corresponding callback functions.

This two-step approach enables to preprocess the input before the audio components have been initialized. These components are needed to scheduling the events.

## Create Actions
Module `score.ts` reads and processes the score (JSON input file) of the composition that has been requested by the user. This module creates a Timeline object that contains several actions lists, each one containing a specific type of actions. 

Each action object contains the schedule `time` and the data needed to parametrize the callback function.

 ```ts
export interface SamplerAction {
  time: Tone.Unit.TimeObject
  position: string
  cleanedSymbol: string
  bpm: number
  velocity: Tone.Unit.NormalRange
  duration: Tone.Unit.TimeObject
}

export type TempoAction = {
  time: Tone.Unit.TimeObject
  bpm: (Tone.Unit.NormalRange)[]
  duration: Tone.Unit.TimeObject
}

export type AnimationNote = {
  system: number
  section: number
  time: Tone.Unit.TimeObject
  keyname: string
  tone: ToneType
  stroke: StrokeType | null
  muting: MutingType
  duration: Tone.Unit.TimeObject
  islast: boolean
}

export type AnimationAction = {
  time: Tone.Unit.TimeObject
  position: string
  prevsystem: number | null
  prevsection: number | null
  currnotes: AnimationNote[]
  nextnotes: AnimationNote[]
  timeuntil: Tone.Unit.TimeObject
  timeuntilMs: number
}

export type CursorAction = {
  time: Tone.Unit.TimeObject
  position: string
  symbol: string
  newsystem: boolean
  newsection: boolean
  line: number
  range: number[]
}
```
# Schedule Events
A scheduled event consists of a time value and a parametrized instance of a callback function that generates a sound or animation effect. Each action type corresponds with one specific callback function. The parameters for the function are taken from the action's values.  
The events are scheduled by the React `ScorePlayer` element. For each action object an event is scheduled in the Tone.js `Transport` instance. The same scheduler is used for both the audio and the animation events. This ensures that all events will be performed in sync.


**Example**  
The following `SamplerAction` instance will result in the call `playInstrument(sAction)` to be scheduled at time `{'16n' : 234`} (time since the start of playback expressed in 1/16th notes). When fired, the callback will play the `gangsa polos DANG octave 0` sample for a duration of 1/16th note with a velocity of 75%. The tempo value of 60 BPM sets the exact duration of the sample playback to 0.25 seconds: tempo values are relative to 4 sixteenth notes, 1/16th note being the basic time unit.

````js
sAction = SamplerAction {
  time: {'16n' : 234},
  position: 'GANGSA_POLOS',
  cleanedSymbol: 'a,',
  bpm: 60,
  velocity: 0.75,
  duration: {'16n': 1}
}
````

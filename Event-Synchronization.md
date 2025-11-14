The application generates and processes events which trigger actions such as playing a sample or animating the _panggul_ (mallet) of an instrument. These events are created each time a new composition is loaded, and are then scheduled in the Tone.js Transport instance (see the Tone.js [documentation](https://tonejs.github.io/docs)). This is a two-step process:
1. Create action objects
2. Schedule the events based on these actions and using the corresponding callback function (`hook`)

This two-step approach enables to preprocess the input before the audio components have been initialized. These components are needed to scheduling the events.

## Action Generation
Module `score.ts` reads and processes the input file that corresponds with the selected composition. This module creates a Timeline object with lists of actions. Each list contains actions that will later be linked to a specific callback function during the execution step. These callback functions contain the code that takes care of the sound and animation. The Timeline object contains four lists, each containing one type of actions.   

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
# Event Scheduling
The events are scheduled by the React `ScorePlayer` element using the actions stored in the Timeline object. For each action object an event is scheduled in the Tone.js `Transport` instance. A schedule entry consists of a time value and a parametrized value of the corresponding callback function. The parameters are derived from the action's values. The same scheduler is used to fire both the audio and the animation events. This ensures that all events will be performed in sync.
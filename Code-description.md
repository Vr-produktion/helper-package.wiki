# system content
   ## JSON based data engine
      all language versions are contained in a json structure as objecrts, all scripts are contained in a language version.
   ### Version structure
          name: string language name  in short ie. UK  DA etc.
          sittuation objects

### Sittuation structure
          name: string - name of the help context.
          storyLines: array of story objects
          contentHints: array of content hint objects
          requiredHelp: array of req. help objects.

### storyLines structure
          storyTexts: array of strings to trigger. in progression order.

### contentHints structure
          hints: array of strings to trigger. randomly

### requiredHelp structure
          required: array of strings to trigger.


# Code description

## Object states
    The Object has 4 states: Active, waiting, triggered and passive

### Passive
     No player has entered or is currently in the area, code is dormant. Is also entered upon player exit.

### triggered
     a player has entered the trigger, activates waiting, with a timer.

### waiting
     if timer runs out, triggers active. If reset recived, timer is reset.

### Active
     Shows story, hint or required help acording to settings properties on behaviour. timer is deactivated. returns to waiting when done.

## Object propperties
### Properties accessable in editor
     sittuation: a name from the data file, pointing to the relevant sittuation for the trigger.
     storyLine: boolean - should storyline be triggered? (default true).
     triggerOnce: boolean: should storyline be triggered only once for the sittuation. (default true).
     contextualHints: boolean. sholud contextual hints be triggered (default true).
     WaitPeriod: in milliseconds default 2000

### Private properties
    helpState: Enum with the states described
    currentState: from helpState.
    storyLineTriggered: boolena - is storyline triggered. uset to track for repeating storyline. (default false).

## Functions
### EnterPassiveState
     kills timer, and any actors or other functions running, and sets currentState to passive

### TriggerEnter
     Activates timer and sets currentState  to waiting

### TriggerLeave

### EnterWaitingState

### EnterActiveState

### ResetWait

### Update


## editor functions


    
    
 




          
          
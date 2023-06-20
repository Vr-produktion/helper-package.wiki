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



          
          
## Make all variables within a file locally scoped.
### Rationale:
File scoped variables in SCSS files will accomplish two things. 
1. create a consistent 'header' within the file that exposes all variables used. This will aid legibility and allow simple tweaks to me made in a consistent place.
2. Adjustment of a global variable can be easily interrupted if the downstream effects are problematic or an alternative is desired in a specific instance. 
### Example:

      $accordion-background-color: $primary-brand-color;
      
      .....
      
      .accordion {
        background-color: $accordion-background-color;
      }

instead of

      .accordion {
        background-color: $primary-brand-color;
      }
* Base
  * Must figure out modularization structure
  * Handles all no UI related info
    * navigation
      * Interface and sealed classes
      * Defines how to navigate
    * networking
    * Persistence
      * Provide way to encrypt
      * In mem
      * DB
      * Shared pref
      * Timed cache
    * Logging
    * Analytics
* Rn base
  * Defines the rn structure
  * Must make baseapplication open
* UI base
  * Holds sharable components
    * Like edittext with error message
  * Wrap style
    * Need a way to swap material design and custom
  * Base
    * Activity
    * Fragment???
      * Theres a small set of people who say do not use fragment and instead write own view handler. Might be worth looking at depending on what compose brings to the table
    * State
    * ViewModel???
      * Theres a small set of people who recommended using an alternative such as MVI, MVP, redux
    * Recycler view rendering
      * Need something like epoxy or custom
    * Session handling
* Feature
  * No navigation
  * No networking definition
* App
  * Implements navigation
  * Implements the application
  * Implements the application config
  * Needs flavor/variant names
  * Defines the logging level

* Key points
  * Maximize modularization for features
  * We want to be able to remove them at build time
  * Minimize modularization for base and app
  * Potentially just base and base network, base navigation, base ui
  * Minimize use of API, maximize use of implementations
  * Timber is the logger

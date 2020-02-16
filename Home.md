# Project Denmark

## Goals

* Provide a base Android Framework targeted for applications that primarily "Pick things up and put things down" (Hit service, Process Data, Render)
* Create a documentation hub that the describes the underlying concepts and use cases of the project. Consumers should not just use the framework but also understand it. 

## Project Breakdown (In Progress)
All DI and wiring will be handled by [Dagger 2](https://github.com/google/dagger)

### Core Layer
[Core Layer Dependency Graph](https://drive.google.com/file/d/1-Dsqo9j3r71h5TzR7gFyt6PXmaaP56HP/view?usp=sharing)
* Networking
* Persistence
* Logging
* Environment

### Framework Layer
* Base Application
* Base Activity
* Base Fragment
* Base UI State
* Navigation

### Uncategorized (Will categorize in future)
* Image Loading
* Biometrics
* Logout handling

## Builds
* All gradle files will be written in `kts`. Strongly recommend using latest canary version for Android Studio.
* All dependencies will leverage the `buildSrc` folder
* All code MUST PASS static code analysis [detekt](https://github.com/arturbosch/detekt)
* All code MUST BE appropriately documented and follow the [kotlin documentation standards](https://kotlinlang.org/docs/reference/kotlin-doc.html)
* All code MUST PASS linting [ktlint](https://github.com/pinterest/ktlint)
* All code MUST HAVE appropriate unit testing (Still defining what exactly this means...)

## Implementation Phases
- [Phase 1: Implement Persistence and Logging Layer](https://github.com/kursivee/project-denmark/wiki/Phase-1)
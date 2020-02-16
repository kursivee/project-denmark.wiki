# Phase 1

Dependency Diagram

https://drive.google.com/file/d/1EhA3WeR9EI5SVfBDUdKPkt6549tKQwR2/view?usp=sharing

Create core layer implementation with the following modules. 

## Persistence
Responsible for handling all access into local storage. 

* In memory 
  * Own Implementation
  * [Guava](https://github.com/google/guava/wiki/CachesExplained)
  * Timed Cache
    * Own implementation
    * [Guava](https://github.com/google/guava/wiki/CachesExplained)
* Database
  * Investigating
    * [Room](https://developer.android.com/topic/libraries/architecture/room) + [SQLCipher](https://github.com/sqlcipher/android-database-sqlcipher) for encryption
    * [Sqlite](https://github.com/requery/sqlite-android) + [SQLCipher](https://github.com/sqlcipher/android-database-sqlcipher) for encryption
    * [Realm](https://realm.io/docs/java/latest/)
* Shared Preferences
  * [Android Security Crypto](https://developer.android.com/topic/security/data) for encryption 

[Store](https://github.com/nytimes/Store) might be a strong candidate for handling all of this. Need time to investigate.

## Logging
Just a wrapper for defining a log implementation. Default wrapper will be using [Timber](https://github.com/JakeWharton/timber) 
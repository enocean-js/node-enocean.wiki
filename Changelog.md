### changelog 2.0.0

* split the known sensor file and last value store
* use levelDB as last value store
* add parsing of the optionalData part of a telegram
* include RSSI, Destination adress, subTelNum...
* new API getLastValues for getting a sensors last value.



### changelog 1.4.0

* added support for VLD Telegrams
* added Universal TeachIn procedure (UTE)
* implemented d2-32-02
* implemented a5-12-01
* moved to node-serialport 3.x.x
* fixed some Bugs
* added more tests


### changelog 1.0.0

* include tests for all supported eeps
* add automatic sensor classification
* handle unknown eeps
* changed event names from "learn" to "learned" and "forget" to "forgotten"
* add callback to the .close method
* lots of new test
* and even more bugfixes

### changelog 0.7.7

* integrated mocha testing
* implemented a5-11-02
* fixes...

### changelog 0.7.0 

* implementation event emitter hook.
* bug fixes

### changelog 0.6.0 

* implementation of eep resolvers.
* bug fixes

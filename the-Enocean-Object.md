# the Enocean Objects Interface

* [Properties](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#properties)
   * [base](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#base)
   * [configFilePath](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#configfilepath)
   * [eepDesc](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#eepdesc)
   * [eepResolvers](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#eepresolvers)
   * [emitters](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#emitters)
   * [forgetMode](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#forgetmode)
   * [learnMode](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#learnmode)
   * [sensorFilePath](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#sensorfilepath)
   * [timeout](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#timeout)
* [Methods](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#methods)
    * [close](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#close)
    * [crc](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#crc)
    * [emit](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#emit)
    * [forget](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [getBase](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [getData](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [getSensors](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [info](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [learn](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [listen](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [on](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [pad](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [receive](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [register](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [send](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [startForgetting](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [startLearning](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [stopForgetting](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
    * [stopLearning](https://github.com/Holger-Will/node-enocean/wiki/the-Enocean-Object#)
## Properties

|name|type|description|
|----|----|-----------|
|base|string|the base address of the connected EnOcean device (USB TCM or Enocen Pi).    Its a 4 Byte hex String (f.e.: ff00ff00). Don't set it! use getBase() or edit the config File|    
|configFilePath|string|path to the config File. Don't set it! use a config parameter to set it|
|eepDesc|object|holds the description for all EEPs.|
|eepResolvers|array|a list of EEP resolver functions, used by `.getData()`.|
|emitters|array|a list of event emitters. you can add your own to listen for all events. see Events|
|forgetMode|string|"on" or "off". used to indicate the forget mode|
|learnMode|string|"on" or "off". used to indicate the learn mode|
|sensorFilePath|string|path to the sensor File. Don't set it! use a config parameter to set it|
|timeout|number|time in seconds for the duration of the learn and forget mode| 

### base
the base address of the connected EnOcean device (USB TCM or Enocen Pi).    
Its a 4 Byte hex String (f.e.: ff00ff00). usually you don't have to set it. The base is automatically determined at the first start, or if you change  the config file, or if you set the address to "00000000" in the config file yourself.   
If you need to set the base, for example when you attach a new device with a different address than the one saved in the config file, just edit the config file and set the address to "00000000", or call `.getBase()` manually.

### configFilePath

Path to the config file. Currently the only thing save in the config file is the base address of your device. If you want to change the path to your config file, create your enocean object with a config parameter.

    var enocean = require("node-enocen")({configFilePath : "path/to/file.json"})

### eepDesc

This object holds the description for all EEPs. The members of the object are the eep identifier strings.
Here is an excerpt:

    {
        "f6-02" : "Rocker Switch, 2 Rocker",
		"f6-02-01" : "Light and Blind Control - Application Style 1",
		"f6-02-02" : "Light and Blind Control - Application Style 1",
		"f6-02-03" : "Light Control - Application Style 1",
		"f6-02-04" : "Light and Blind Control ERP2"
    }

see the file for more details...

### eepResolvers

a list of EEP resolver functions, used by `.getData()`. Every resolver function expects two parameters.

   `function(eep,data){return ArrayOfValues}`

#### parameters

|name|type|description|
|----|----|-----------|
|eep|string|the eep identifier. f.e. "f6-02-01". see eepDesc for description|
|data|string| the data bytes as a hex-string.|

##### eep
the eep identifier. f.e. "f6-02-01". see eepDesc for description.

##### data
representation of the hexadecimal value of the data bytes.
* For RPS and 1BS its 1 Byte so two characters with a value ranging from `00` to `ff`.
* For 4BS its 4 Byte so eight characters with a value ranging from `00000000` to `ffffffff`.

### ArrayOfValues
a resolver returns an array of values, or `null`. (see getData)    
#### value
its an object with 3 members.

|name|description|
|----|-----------|
|type|the type of value|
|unit|the unit of the value|
|value|the actual value|

for example the returned array for a "a5-02-01" Sensor may look like this:
    
    [{
        type : "Temperature",
        unit : "°C",
        value: -5
    }]

you can add your own resolver by pushing a resolver function to eepResolvers. It may look like this:

    enocean.eepResolvers.push( function(eep,data) {
	if( eep === "a5-99-99" ) {
		return [ 
			{
				type:"custom",value:"Hello World!"+data.substring(0,2),unit:""
			}
		]
	}
	return null
    })

### emitters

This is an array of event emitters to which events are forwarded when they occur. you can push your own emitters to it. One example where this might be useful is in combination with socket.io.
You can just push the socket.io object to this array, and all the events are automaticly forwarded to the connected client. A full server that passes all events to the connected client may look like this:
    
    var express = require("express")
    var app = express();
    var http = require('http').Server(app);
    var io = require('socket.io')(http);
    var enocean = require('../node-enocean')()

    enocean.listen("/dev/ttyUSB0")

    enocean.emitters.push(io)

    io.on('connection', function(socket){
	enocean.register(socket)
    });

    http.listen(3000, function(){
       console.log('listening on *:3000');
    });

this example also uses the register() method.

### forgetMode

the variable to indicate the state of the forget mode.
see startForgetting,stopForgetting, timeout

### learnMode

the variable to indicate the state of the forget mode.
see startLearning,stopLearning, timeout

### sensorFilePath

the path to the sensor File. All learn sensors are saved in the sensor file.
you can change the file used by passing a config parameter to the enocean constructor.

    var enocean = require("node-enocen")({sensorFilePath : "path/to/file.json"})

### timeout

sets the timeout in seconds for the learn and forget mode. can be set during runtime, or with a config parameter.
    
    var enocean = require("node-enocen")({timeout : 30})

default is 60s

## Methods

|name|descriptio|
|close||
crc||
emit||
forget||
getBase||
getData||
getSensors||
info||
learn||
listen||
on||
pad||
receive||
register||
send||
startForgetting||
startLearning||
stopForgetting||
stopLearning||



### close
### crc
### emit
### forget
### getBase
### getData
### getSensors
### info
### learn
### listen
### on
### pad
### receive
### register
### send
### startForgetting
### startLearning
### stopForgetting
### stopLearning





## Events
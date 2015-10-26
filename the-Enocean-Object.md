# Interface

* [Properties](#properties)
   * [base](#base)
   * [configFilePath](#configfilepath)
   * [eepDesc](#eepdesc)
   * [eepResolvers](#eepresolvers)
   * [emitters](#emitters)
   * [forgetMode](#forgetmode)
   * [learnMode](#learnmode)
   * [sensorFilePath](#sensorfilepath)
   * [timeout](#timeout)
* [Methods](#methods)
    * [close](#close)
    * [crc](#crc)
    * [emit](#emit)
    * [forget](#forget)
    * [getBase](#getbase)
    * [getData](#getdata)
    * [getSensors](#getsensors)
    * [info](#info)
    * [learn](#learn)
    * [listen](#listen)
    * [on](#on)
    * [pad](#pad)
    * [receive](#receive)
    * [register](#register)
    * [send](#send)
    * [startForgetting](#startforgetting)
    * [startLearning](#startlearning)
    * [stopForgetting](#stopforgetting)
    * [stopLearning](#stoplearning)
* [emitted Events](#emitted-events)
    * [all-sensors](#all-sensors)    
    * [base](#base)
    * [forget-error](#forget-error)
    * [forget-mode-start](#forget-mode-start)
    * [forget-mode-stop](#forget-mode-stop)
    * [forgotten](#forgotten)
    * [known-data](#known-data)
    * [learn-error](#learn-error)
    * [learn-mode-start](#learn-mode-start)
    * [learn-mode-stop](#learn-mode-stop)
    * [learned](#learned)
    * [ready](#ready)
    * [response](#response)
    * [sensor-info](#sensor-info)
    * [sent](#sent)
    * [sent-error](#sent-error)
    * [unknown-data](#unknown-data)
    * [unknown-teach-in](#unknown-teach-in)
* [received Events](#received-events)
    * [forget](#forget)
    * [get-all-sensors](#get-all-sensors)
    * [get-sensor-info](#get-sensor-info)
    * [learn](#learn)
    * [send](#send)
    * [start-forgetting](#start-forgetting)
    * [start-learning](#start-learning)
    * [stop-forgetting](#stop-forgetting)
    * [stop-learning](#stop-learning)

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
    var enocean = require('node-enocean')()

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

|name|description|
|----|-----------|
|close|closes the serialport|
|crc|helper function to calculate crc8 checksum|
|emit|raises an event on this object|
|forget|delete a sensor|
|getBase|gets the base address of the attached device|
|getData|decode data from a telegram into human readable form|
|getSensors|list all known sensors|
|info|git info for one specific sensor|
|learn|add/save a sensor|
|listen|start listening on a serial port|
|on|listen for events|
|pad|helper function to add leading zeros|
|receive|fake receiving telegrams(used for testing)|
|register|register an event emitter that we can listen to, to receive event commands|
|send|send data to the enocean bus|
|startForgetting|start the forget mode|
|startLearning|start the learn mode|
|stopForgetting|stop the forget mode|
|stopLearning|stop the learn mode|


### close
call close with an optional callback, to close the connection to the serial port.
useful when writing a CLI.

### crc

CRC8 checksum calculation. see file

#### Parameters

|name|description|
|----|-----------|
|buffer| a Buffer that holds the bytes you want to calculate the checksum for|

returns a single Byte

### emit
you may emit the events listed under [received Events](#received-events)

### forget

deletes a sensor from the sensor file

|name|description|
|----|-----------|
|id| id of the sensor you want to delete|

emits the [forgotten](#forgotten) event when succesfull. otherwise emits [forget-error](#forget-error)
also always emits [learn-mode-stop](#learn-mode-stop) (I'm looking into only emitteng it when learn mode was started)

### getBase

gets the base address from the attached device. 
The received base address is automatically saved to the config file.
This function is automatically called when the base address is not know (ie base="00000000")
this works by sending a common command to the serial port. the telegram send is:

    5500010005700838

you will get back a RESPONSE package which tells you the base address.
after `getBase()` three events are fired:
* [ready](#ready)
* [base](#base-event)
* [response](#response)

### getData

decodes a telegrams based on its eep. `getData()` works, by passing the "data" to all [resolvers](#eepresolvers) until one of the resolvers returns something other than `null`.
If no resolver exist for a given eep, an unknown value will be returned.

####Parameters

|name|description|
|----|-----------|
|eep| the enocean equipment protocol(EEP) identifier|
|data| the data bytes of the telegram|

#### eep
one of the supported EEPs.

#### data
the data bytes of a telegram as a hex string. 1BS and RPS are 1 Byte so "00" to "ff" and 4BS are 4 Byte, so the string is 8 characters long (from "00000000" to "ffffffff") the Bytes are counted from right to left (-> 33221100).

#### returns
getData returns an array of values. Values are always object with 3 prperties: 

    [{
        type : "Temperature",
        unit : "°C",
        value: -5
    }]

### getSensors
returns an array of all known Sensors.

### info
|name|description|
|----|-----------|
|id| the id of the sensor you want info of|
returns one single Sensor

### learn
|name|description|
|----|-----------|
|sensor|a json reprensentation of a sensor|

with this function you can manually teach in sensors, as well as edit and save existing sensors.
a sensor should have at least the following fields

    {
        id: "00112233",
        eep: "00-00-00",
        manufacturer: "foo",
        title: "title",
        desc: "description",
        eepFunc: "",
        eepType: ""
    }

the values for eepFunc and eepType can be retrieved from [eepDesc](#eepdesc) for all legal eeps.
You can also override this and attach any info you might want. For Example by default, the latest telegram of any known sensor is saved to its object.

### listen

|name|description|
|----|-----------|
|port|serial port|

opens a serial port and listens to all incoming traffic. On Linux you typically pass somthing like `/dev/ttyUSB0`. For a EnOcean Pi you pass `/dev/ttyAMA0` and on Windows its somthing like `COM1`...

fires the [ready event](#ready) when everything is set up and working.

### on

inherited from EventEmitter. your can listen for [events](#incoming-events) here

### pad

|name|description|
|----|-----------|
|num|the value you want padded|
|size|the length you want the value to be padded to|

helper function used to fill a string representation of a value with leading zeros

### receive

used to simulate recieving telegrams... used for testing

### register

register an event listener here...

### send
### startForgetting
### startLearning
### stopForgetting
### stopLearning

## emitted Events

|name|descrption|
|----|----------|
|all-sensors||
|base||
|forget-error||
|forget-mode-start||
|forget-mode-stop||
|forgotten||
|known-data||
|learn-error||
|learn-mode-start||
|learn-mode-stop||
|learned||
|ready||
|response||
|sensor-info||
|sent||
|sent-error||
|unknown-data||
|unknown-teach-in||


### all-sensors
### base event
### forget-error
### forget-mode-start
### forget-mode-stop
### forgotten
### known-data
### learn-error
### learn-mode-start
### learn-mode-stop
### learned
### ready
### response
### sensor-info
### sent
### sent-error
### unknown-data
### unknown-teach-in

## received Events

|name|description|
|----|-----------|
|forget||
|get-all-sensors||
|get-sensor-info||
|learn||
|send||
|start-forgetting||
|start-learning||
|stop-forgetting||
|stop-learning||

### forget
### get-all-sensors
### get-sensor-info
### learn
### send
### start-forgetting
### start-learning
### stop-forgetting
### stop-learning
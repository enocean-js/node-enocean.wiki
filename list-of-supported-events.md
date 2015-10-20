|event|description|
|------------|-----------|
|data|is fired for all received packages. an object is passed to the callback holding informations about the received telegram.|
|known-data|is fired for all known sensors telegrams. additionaly to the object passed to the "data"-event, sensor details like its eep, manufacturere, and an optional description is available. If the eep is know to the enocean object, the telegrams data is also decoded, and all known data extracted.|
|unknow-data|like "data", but only fired for unknown data.| 
Mesosfer provide a specialized bucket **Beacon** that automatically handles much of the functionality required for beacon management. 

### Objects ###

Here is some predefined **Beacon** object :
* **name** => `String`, define the name of a beacon.
* **uuid** => `UUID`, define the proximity UUID of a beacon. Most commonly represented as a string, e.g. `CB10023F-A318-3394-4199-A8730C7C1AEC`.
* **major** => `Number`, define the major number of a beacon. An unsigned short integer, i.e., an integer ranging from `1` to `65535`, (`0` is a reserved value).
* **minor** => `Number`, define the minor number of a beacon. Also an unsigned short integer, like the major number.
* **metadata** => `Object`, define custom object of a beacon. 


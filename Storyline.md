Within Beacon modules, Mesosfer provide a specialized bucket **Log** that use for logging. 

### Objects and Types ###

Here is some predefined **Storyline** object :
* **beacon** => `String`, define the beacon that detected.
* **event** => `String`, define the event beacon that happen.
* **interval** => `Number`, define the interval between entering and exiting region of beacon.
* **module** => `String`, define the module that used for logging. There are 4 modules :
    * `STORYLINE`
    * `PRESENCE`
    * `TAGGING`
    * `MICROLOCATION`

### Sending Logs ###

Let’s say you want to send a `Log` to Mesosfer Cloud with `saveAsync` method:

```java
// create log object
MesosferLog log = MesosferLog.createLog();
// set module log
log.setModule(MesosferBeacon.Module.STORYLINE);
// set beacon for log
log.setBeacon(MesosferBeacon.createWithObjectId("foo0HW4mZA"));
// set event beacon that triggering log
log.setEvent(MesosferBeacon.Event.FAR);
// sending log to Mesosfer Cloud
log.sendAsync(new SaveCallback() {
            @Override
            public void done(MesosferException e) {
                // check if exception happen
                if (e != null) {
                    Log.e(TAG, "Failed to send log.");
                    return;
                }

                Log.e(TAG, "Log sent.");
            }
        });
```
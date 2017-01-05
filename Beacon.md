Mesosfer provide a specialized bucket **Beacon** that automatically handles much of the functionality required for beacon management. 

### Objects and Types ###

Here is some predefined **Beacon** object :
* **name** => `String`, define the name of a beacon.
* **uuid** => `UUID`, define the proximity UUID of a beacon. Most commonly represented as a string, e.g. `CB10023F-A318-3394-4199-A8730C7C1AEC`.
* **major** => `Number`, define the major number of a beacon. An unsigned short integer, i.e., an integer ranging from `1` to `65535`, (`0` is a reserved value).
* **minor** => `Number`, define the minor number of a beacon. Also an unsigned short integer, like the major number.
* **metadata** => `Object`, define custom object of a beacon. 

#### Predefined Getters & Setters Method ####

* `getName()` - `setName(String name)`, getter and setter for **name** of beacon.
* `getProximityUUID()` - `setProximityUUID(UUID uuid)`, getter and setter for **uuid** of beacon.
* `getMajor()` - `setMajor(int major)`, getter and setter for **major** of beacon.
* `getMinor()` - `setMinor(int minor)`, getter and setter for **minor** of beacon.
* `getData(String key)` - `setData(String key, Object value)`, getter and setter for custom object **metadata** of beacon.

### Saving Beacons ###

Let’s say you want to save the `Beacon` described above to the Mesosfer Cloud. The interface is similar to a `Map`, plus the `saveAsync` method:

```java
// create new beacon object
MesosferBeacon beacon = MesosferBeacon.createBeacon();
// set beacon proximity UUID
beacon.setProximityUUID(UUID.fromString("CB10023F-A318-3394-4199-A8730C7C1AEC"))
// set beacon major number
beacon.setMajor(1);
// set beacon minor number
beacon.setMinor(284);
// set beacon name
beacon.setName("Cubeacon");
// set beacon custom objects
beacon.setData("identifier", "Beacon-Red-Front-Gate-1-284");
beacon.setData("timestamp", new Date());
beacon.setData("object", new JSONObject());
beacon.setData("array", new JSONArray());
// execute save async using callback
beacon.saveAsync(new SaveCallback() {
        @Override
        public void done(MesosferException e) {
            // check if there is an exception happen
            if (e != null) {
                Log.e(TAG, "Error saving Beacon, cause: " + e);
                return;
            }

            Log.d(TAG, "Beacon successfully saved);
        }
    });
```

### Retrieve Beacons ###

If you need to fetch a **Beacon** with the latest data that is in the cloud, you can call the `fetchAsync` method like so:

```java
// create beacon from existing objecId
MesosferBeacon beacon = MesosferBeacon.createWithObjectId("beaconObjectId");
// fetching the beacon data
beacon.fetchAsync(new GetCallback() {
    @Override
    public void done(MesosferBeacon beacon, MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // fetch beacon succeeded
    }
});
```
This will automatically update `beacon` with the latest data from cloud.

### Querying Beacon ###

There are many other ways to retrieve data with `Mesosfer Query`. You can retrieve many data at once, put conditions on the data you wish to retrieve.

#### Basic Query ####

In many cases, there is a condition that need to specify which datas you want to retrieve. The `MesosferQuery` offers different ways to retrieve a list of `beacon`s. The general pattern is to create a `MesosferQuery`, put conditions on it, and then retrieve a `List` of matching `MesosferBeacon`s using the `findAsync` method with a `FindCallback`. For example, to retrieve `Beacon`s data with a `name`, use the `whereEqualTo` method to constrain the `value` for a `key`:

```java
MesosferQuery query = MesosferBeacon.getQuery();
query.whereEqualTo(MesosferBeacon.KEY_NAME, "Beacon-Red-Front-Gate-1-284");
query.findAsync(new FindCallback() {
    @Override
    public void done(List<MesosferBeacon> list, MesosferException e) {
        if (e != null) {
            // exception happen, handle the message
            return;
        } 

        // found the beacons, show in listview
    }
});
```

#### Query Constraint ####
Refer to this [link](https://docs.mesosfer.com/android.html#querying-data) to learn more about query constraint.

### Update Beacon ###
After getting the `beacon` data, you can update your data that stored in cloud using method `saveAsync`.

```java
MesosferBeacon beacon; // fetched beacon data
// update beacon data
beacon.setProximityUUID(UUID.fromString("11111111-2222-3333-4444-555555555555"));
beacon.setMajor(6);
beacon.setMinor(7);
beacon.setName("Beacon-Red-Waiting-Room-6-7");
beacon.setData("timestamp", new Date());
// execute save data
beacon.saveAsync(new SaveCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // beacon updated, show success message
    }
});
```

### Delete Beacon ###

To delete a `beacon` from the Mesosfer Cloud, use method `deleteAsync` :

```java
// the current beacon object to delete
MesosferBeacon beacon;
// execute delete beacon async
beacon.deleteAsync(new DeleteCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // beacon deleted successfully
    }
});
```
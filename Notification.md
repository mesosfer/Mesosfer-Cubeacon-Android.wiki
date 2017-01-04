Mesosfer provide a specialized bucket **Notification** that automatically handles much of the functionality required for notification management. 

### Objects and Types ###

Here is some predefined **Notification** object :
* **beacon** => `MesosferBeacon`, define the beacon object of a notification.
* **description** => `String`, define the description of notification.
* **event** => `String`, define the event name of a notification.
* **type** => `String`, define the event type of a notification.
* **isEnabled** => `Boolean`, define the state of notification whether it is enabled or not.
* **message** => `Object`, define custom object of a notification. 

#### Predefined Getters & Setters Method ####

* `getBeacon()` - `setBeacon(MesosferBeacon beacon)`, getter and setter for **beacon** of notification.
* `getDescription()` - `setDescription(String description)`, getter and setter for **description** of notification.
* `getEvent()` - `setEvent(MesosferBeacon.Event event)`, getter and setter for **event** of notification.
* `getType()` - `setType(Type type)`, getter and setter for **type** of notification.
* `getMessage()` - `setMessage(MesosferObject message)`, getter and setter for custom object **message** of notification.

### Saving Notifications ###

Let’s say you want to save the `Notification` described above to the Mesosfer Cloud. The interface is similar to a `Map`, plus the `saveAsync` method:

```java
// create new notification object
MesosferNotification notif = MesosferNotification.createNotification();
// set beacon
notif.setBeacon(beacon);
// set description
notif.setDescription("Monday-Notification");
// set event
notif.setEvent(MesosferBeacon.Event.ENTER);
// set type
notif.setType(Type.TEXT);
// set custom objects
notif.setData("alertTitle", "Hello, good morning.");
notif.setData("alertMessage", "How is your weekend? It's great, isn't it? Have a nice day.");
notif.setData("timestamp", new Date());
notif.setData("object", new JSONObject());
notif.setData("array", new JSONArray());
// execute save async using callback
notif.saveAsync(new SaveCallback() {
        @Override
        public void done(MesosferException e) {
            // check if there is an exception happen
            if (e != null) {
                Log.e(TAG, "Error saving Notification, cause: " + e);
                return;
            }

            Log.d(TAG, "Notification successfully saved);
        }
    });
```

### Retrieve Notifications ###

If you need to fetch a **Notification** with the latest data that is in the cloud, you can call the `fetchAsync` method like so:

```java
// create notification from existing objecId
MesosferNotification notif = MesosferNotification.createWithObjectId("notificationObjectId");
// fetching the notification data
notif.fetchAsync(new GetCallback() {
    @Override
    public void done(MesosferNotification notif, MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // fetch notification succeeded
    }
});
```
This will automatically update `notif` with the latest data from cloud.

### Querying Notification ###

There are many other ways to retrieve data with `MesosferQuery`. You can retrieve many data at once, put conditions on the data you wish to retrieve.

#### Basic Query ####

In many cases, there is a condition that need to specify which datas you want to retrieve. The `MesosferQuery` offers different ways to retrieve a list of `notification`s. The general pattern is to create a `MesosferQuery`, put conditions on it, and then retrieve a `List` of matching `MesosferNotification`s using the `findAsync` method with a `FindCallback`. For example, to retrieve `Notification`s data with a `type`, use the `whereEqualTo` method to constrain the `value` for a `key`:

```java
MesosferQuery query = MesosferNotification.getQuery();
query.whereEqualTo(MesosferNotification.KEY_TYPE, Type.TEXT.name());
query.findAsync(new FindCallback() {
    @Override
    public void done(List<MesosferNotification> list, MesosferException e) {
        if (e != null) {
            // exception happen, handle the message
            return;
        } 

        // found the notifications, show in listview
    }
});
```

#### Query Constraint ####
Refer to this [link](https://docs.mesosfer.com/android.html#querying-data) to learn more about query constraint.

### Update Notification ###
After getting the `notification` data, you can update your data that stored in cloud using method `saveAsync`.

```java
MesosferNotification notif; // fetched notification data
// update notification data
notif.setEvent(MesosferBeacon.Event.EXIT);
notif.setType(Type.IMAGE);
notif.setData("timestamp", new Date());
notif.setData("urlImageAndroid", "http://image.com/image-android-720x1280.png");
// execute save notification data
notif.saveAsync(new SaveCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // notification updated, show success message
    }
});
```

### Delete Notification ###

To delete a `notification` from the Mesosfer Cloud, use method `deleteAsync` :

```java
// the current notification object to delete
MesosferNotification notif;
// execute delete notification async
notif.deleteAsync(new DeleteCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // notification deleted successfully
    }
});
```
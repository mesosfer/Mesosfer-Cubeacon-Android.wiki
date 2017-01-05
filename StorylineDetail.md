Mesosfer provide a specialized bucket **StorylineDetail** that automatically handles much of the functionality required for storyline management. 

### Objects and Types ###

Here is some predefined **StorylineDetail** object :
* **event** => `String`, define the event name of a storyline.
* **campaign** => `String`, define the campaign type of a storyline.
* **beacons** => `Array`, define array of beacon of a storyline.
* **showOn** => `Array`, define array of key and value pairs within day name and boolean state of a storyline.
* **alertTitle** => `String`, define the alert title of storyline, used for **TEXT** campaign.
* **alertMessage** => `String`, define the alert message of storyline, used for **TEXT** campaign.
* **urlImageAndroid** => `String`, define the url image for Android of storyline, used for **IMAGE** campaign.
* **urlImageiOS** => `String`, define the url image for iOS of storyline, used for **IMAGE** campaign.
* **urlPage** => `String`, define the url page of storyline, used for **URL** campaign.
* **urlVideo** => `String`, define the url video of storyline, used for **VIDEO** campaign.

#### Predefined Getters & Setters Method ####

* `getEvent()` - `setEvent(MesosferBeacon.Event event)`, getter and setter for **event** of storyline.
* `getCampaign()` - `setCampaign(MesosferStoryline.Campaign campaign)`, getter and setter for **campaign** of storyline.
* `getBeacons()` - `setBeacons(List<MesosferBeacon> beacons)`, getter and setter for custom object **beacons** of storyline.
* `getShowOn()` - `setShowOn(MesosferShowDay showOn)`, getter and setter for custom object **showOn** of storyline.
* `getAlertTitle()` - `setAlertTitle(String alertTitle)`, getter and setter for custom object **alertTitle** of storyline.
* `getAlertMessage()` - `setAlertMessage(String alertMessage)`, getter and setter for custom object **alertMessage** of storyline.
* `getUrlImageAndroid()` - `setUrlImageAndroid(String urlImageAndroid)`, getter and setter for custom object **urlImageAndroid** of storyline.
* `getUrlImageIOS()` - `setUrlImageIOS(String urlImageIOS)`, getter and setter for custom object **urlImageIOS** of storyline.
* `getUrlPage()` - `setUrlPage(String urlPage)`, getter and setter for custom object **urlPage** of storyline.
* `getUrlVideo()` - `setUrlVideo(String urlVideo)`, getter and setter for custom object **urlVideo** of storyline.

### Saving Storyline Details ###

Let’s say you want to save the `StorylineDetail` described above to the Mesosfer Cloud with `saveAsync` method:

```java
// Storyline object
MesosferStory storyline;

// create new Storyline Detail object
MesosferStorylineDetail detail = MesosferStorylineDetail.createStoryline(storyline);
// set campaign
detail.setCampaign(MesosferStoryline.Campaign.VIDEO);
// set event
detail.setEvent(MesosferBeacon.Event.IMMEDIATE);
// set alert title
detail.setAlertTitle("App Notification");
// set alert message
detail.setAlertMessage("You have a notification.");
// set url video
detail.setUrlVideo("https://youtube.com/watch?v=mesosfer-video-campaign");

// set beacon list
List<MesosferBeacon> beaconList;
detail.setBeacons(beaconList);
// set show on
MesosferShowDay showOn = new MesosferShowDay();
detail.setShowOn(showOn);

// execute saving storyline detail
detail.saveAsync(new SaveCallback() {
        @Override
        public void done(MesosferException e) {
            // check if there is an exception happen
            if (e != null) {
                Log.e(TAG, "Error saving storyline detail, cause: " + e);
                return;
            }

            Log.d(TAG, "Storyline detail successfully saved);
        }
    });
```

### Retrieve Storyline Details ###

If you need to fetch a **StorylineDetail** with the latest data that is in the cloud, you can call the `fetchAsync` method like so:

```java
// create storyline detail from existing objecId
MesosferStorylineDetail detail = MesosferStorylineDetail.createWithObjectId("storylineDetailObjectId");
// fetching the storyline detail data
detail.fetchAsync(new GetCallback() {
    @Override
    public void done(MesosferStorylineDetail storyline, MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // fetch storyline detail succeeded
    }
});
```
This will automatically update `detail` with the latest data from cloud.

### Querying Storyline ###

There are many other ways to retrieve data with `MesosferQuery`. You can retrieve many data at once, put conditions on the data you wish to retrieve.

#### Basic Query ####

In many cases, there is a condition that need to specify which datas you want to retrieve. The `MesosferQuery` offers different ways to retrieve a list of `Storyline`s. The general pattern is to create a `MesosferQuery`, put conditions on it, and then retrieve a `List` of matching `MesosferStorylineDetail`s using the `findAsync` method with a `FindCallback`. For example, to retrieve `Storyline`s data with **campaign** `VIDEO` and **event** `ENTER`, use the `whereEqualTo` method to constrain the `value` for a `key`:

```java
MesosferQuery query = MesosferStorylineDetail.getQuery();
query.whereEqualTo(MesosferStorylineDetail.KEY_CAMPAIGN, MesosferStoryline.Campaign.VIDEO.name());
query.whereEqualTo(MesosferStorylineDetail.KEY_EVENT, MesosferBeacon.Event.ENTER.name());
query.findAsync(new FindCallback() {
    @Override
    public void done(List<MesosferStorylineDetail> list, MesosferException e) {
        if (e != null) {
            // exception happen, handle the message
            return;
        } 

        // found the storyline details, show in listview
    }
});
```

#### Query Constraint ####
Refer to this [link](https://docs.mesosfer.com/android.html#querying-data) to learn more about query constraint.

### Update Storyline ###
After getting the `StorylineDetail` data, you can update your data that stored in cloud using method `saveAsync`.

```java
MesosferStorylineDetail detail; // fetched storyline detail data
// update storyline detail data
detail.setUrlVideo("https://youtube.com/watch?v=cubeacon-video-campaign");
detail.setEvent(MesosferBeacon.Event.NEAR);
// execute save data
detail.saveAsync(new SaveCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // storyline detail updated, show success message
    }
});
```

### Delete Storyline Detail ###

To delete a `Storyline` from the Mesosfer Cloud, use method `deleteAsync` :

```java
// the current Storyline object to delete
MesosferStorylineDetail storyline;
// execute delete storyline async
storyline.deleteAsync(new DeleteCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // Storyline detail deleted successfully
    }
});
```
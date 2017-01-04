Mesosfer provide a specialized bucket **Storyline** that automatically handles much of the functionality required for storyline management. 

### Objects and Types ###

Here is some predefined **Storyline** object :
* **title** => `String`, define the title of a storyline.
* **isEnabled** => `Boolean`, define the state of storyline, whether it is enabled or not.

#### Predefined Getters & Setters Method ####

* `getTitle()` - `setTitle(String title)`, getter and setter for **title** of storyline.
* `isEnabled()` - `isEnabled(boolean isEnabled)`, getter and setter for **isEnabled** of storyline.

### Saving Storylines ###

Let’s say you want to save the `Storyline` described above to the Mesosfer Cloud with `saveAsync` method:

```java
// create new Storyline object
MesosferStoryline storyline = MesosferStoryline.createStoryline();
// set title
storyline.setTitle("Entering-region-storyline");
// set isEnabled
storyline.isEnabled(true);
// execute save async using callback
storyline.saveAsync(new SaveCallback() {
        @Override
        public void done(MesosferException e) {
            // check if there is an exception happen
            if (e != null) {
                Log.e(TAG, "Error saving Storyline, cause: " + e);
                return;
            }

            Log.d(TAG, "Storyline successfully saved);
        }
    });
```

### Retrieve Storylines ###

If you need to fetch a **Storyline** with the latest data that is in the cloud, you can call the `fetchAsync` method like so:

```java
// create storyline from existing objecId
MesosferStoryline storyline = MesosferStoryline.createWithObjectId("storylineObjectId");
// fetching the storyline data
storyline.fetchAsync(new GetCallback() {
    @Override
    public void done(MesosferStoryline storyline, MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // fetch storyline succeeded
    }
});
```
This will automatically update `storyline` with the latest data from cloud.

### Querying Storyline ###

There are many other ways to retrieve data with `MesosferQuery`. You can retrieve many data at once, put conditions on the data you wish to retrieve.

#### Basic Query ####

In many cases, there is a condition that need to specify which datas you want to retrieve. The `MesosferQuery` offers different ways to retrieve a list of `Storyline`s. The general pattern is to create a `MesosferQuery`, put conditions on it, and then retrieve a `List` of matching `MesosferStoryline`s using the `findAsync` method with a `FindCallback`. For example, to retrieve `Storyline`s data where `isEnabled`, use the `whereEqualTo` method to constrain the `value` for a `key`:

```java
MesosferQuery query = MesosferStoryline.getQuery();
query.whereEqualTo(MesosferStoryline.KEY_IS_ENABLED, true);
query.findAsync(new FindCallback() {
    @Override
    public void done(List<MesosferStoryline> list, MesosferException e) {
        if (e != null) {
            // exception happen, handle the message
            return;
        } 

        // found the storylines, show in listview
    }
});
```

#### Query Constraint ####
Refer to this [link](https://docs.mesosfer.com/android.html#querying-data) to learn more about query constraint.

### Update Storyline ###
After getting the `Storyline` data, you can update your data that stored in cloud using method `saveAsync`.

```java
MesosferStoryline storyline; // fetched storyline data
// update Storyline data
storyline.setTitle("Exiting-region-storyline");
storyline.isEnabled(false);
// execute save data
storyline.saveAsync(new SaveCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // Storyline updated, show success message
    }
});
```

### Delete Storyline ###

To delete a `Storyline` from the Mesosfer Cloud, use method `deleteAsync` :

```java
// the current Storyline object to delete
MesosferStoryline storyline;
// execute delete storyline async
storyline.deleteAsync(new DeleteCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // Storyline deleted successfully
    }
});
```
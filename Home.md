<!-- TITLE: Fitpro 2 Api -->
<!-- SUBTITLE: Library Api to be used when working with FitPro2 -->

# Files
The following are the files with their associated methods that will be able to be interacted with.

* [FitPro2System](#fit-pro-2-system)
* [FitPro2Callback](#fit-pro-2-callback)
* [FitPro2AdvancedCallback](#fit-pro-2-advanced-callback)
* [CommunicationCallback](#communication-callback)
* [FitPro2Device](#fit-pro-2-device)
* [FeatureWithData](#feature-with-data)

### FitPro2System
```java
/**
 * Sets the callback to be able to receive updates from the FitPro2 library.
 * @param callback    Callback used to receive updates
 */
public void setCommunicationCallback(CommunicationCallback callback);

/**
 * Generic get method to get the current value of the selected feature. If feature
 * is not supported on the console the FeatureNotSupported(FitPro2Utility.Feature feature)
 * from the FitPro2Callback will be called. If feature is not subscribed to the
 * FeatureNotSubscribedTo(FitPro2Utility.Feature feature) from the FitPro2Callback will be
 * called.
 * @param feature    Feature to receive the current value
 * @return    Current value of selected feature
 */
public float getValue(FitPro2Utility.Feature feature);
 
/**
 * Generic set method to set the value to the selected feature. If feature
 * is not supported on the console the FeatureNotSupported(FitPro2Utility.Feature feature)
 * from the FitPro2Callback will be called. If feature is not subscribed to the
 * FeatureNotSubscribedTo(FitPro2Utility.Feature feature) from the FitPro2Callback will be
 * called.
 * @param feature    Feature to change value
 * @param value    New value to set
 */
public void setValue(FitPro2Utility.Feature feature, float value);
 
/**
 * Registers to receive updates for a specific FeatureReceiver object. This will be used to
 * subscribe to specific features to receive the new value when it has been received from
 * the console.
 * @param feature    receiver object where the data for the feature will be called
 */
public void registerFeature(FeatureReceiver feature);
 
/**
 * Unregisters the receiver from receiving future updates.
 */
public void unregisterFeature(FeatureReceiver feature);
 
/**
 * Unregister all receivers. This will also unregister receivers created from other classes
 * if using same FitPro2System object
 */
public void unregisterAll();
 
/**
 * Returns a list of features supported on the console
 * @return    List of supported Features on console
 */
public ArrayList<FitPro2Utility.Feature> getSupportedFeatures();

/**
 * Gets the device information associated with the connected console like serial number, software and hard version, etc.
 * @return device object that contains a list of data
 */
public FitPro2Device getFitPro2Device()
```

The following methods will be used for advanced/testing purposes.
```java
/**
 * Retrieves a list of supported features with their current values. Data will be returned
 * from the method onSupportedDataReceived(ArrayList<FeatureWithData> data) from the
 * FitPro2AdvancedCallback.
 */
public void getSupportedData();
 
/**
 * Sets the console into dfu mode for the purposes of updating the it.
 */
public void EnterBootloader();

/**
 * Subscribe to specific features. This will have the library receive updates
 * to the features subscribed to instead of all of them. By default all available
 * features will be subscribed to receive updates. If there is an issue with
 * subscribing to the data, an onError(FitPro2Utility.ErrorCode code) will be
 * called, otherwise onSubscribeSuccess() will be called.
 * @param dataToSubscribeTo    List of features to receive future data changes to
 */
public void SubscribeToData(ArrayList<FitPro2Utility.Feature> dataToSubscribeTo);
```

### FitPro2Callback
This is where the general connection issues or tasks will be called from the library to the app. FitPro2 Inherits from
CommuncationCallback
```java
/**
 * If the library receives a reply from the console and does not know how to handle it, this
 * will be called.
 */
void UnrecognizedError();

/**
 * Callback with a list of features that are not supported. This is an error received from the
 * console. The FeatureNotSupported callback is a library check before a call to the console is
 * made
 * @param features list of features not supported
 */
void FeaturesNotSupportedError(ArrayList<FitPro2Utility.Feature> features);

/**
 * Callback for when a feature cannot be written to either because the feature is readonly or
 * unsupported. This error is received from the console.
 * @param feature feature where writing to it is unsupported.
 * @param isReadOnly true if read only, false if unsupported.
 */
void WriteNotSupportedError(FitPro2Utility.Feature feature, boolean isReadOnly);

/**
 * Callback for when a feature has been written to with a value outside of its allowed
 * parameters. The error is received from the console.
 * @param feature feature where incorrect value was written to
 * @param exceededValue value of the allowed limit.
 */
void DataOutOfRangeError(FitPro2Utility.Feature feature, float exceededValue);

/**
 * Callback for the method call getSupportedFeatures
 */
void onFeaturesReceived(ArrayList<FitPro2Utility.Feature features);
	
/**
 * Callback for when a feature is not supported. This will be called from
 * getValue or setValue methods.
 */
void FeatureNotSupported(FitPro2Utility.Feature feature);

/**
 * Callback when feature has not been subscribed to and getValue or setValue
 * methods were called.
 */
void FeatureNotSubscribedTo(FitPro2Utility.Feature feature);

/**
 * Callback when an attempt to change to a different system mode that is not allowed to be
 * changd to.
 */
void UnableToChangeSystemMode();

/**
 * Callback when an attempt to change to a different workout state that is not allowed to be
 * changd to.
 */
void UnableToChangeWorkoutState();
 ```
 
 ### FitPro2AdvancedCallback
 This is the callback for the methods used in the advanced/testing section of FitPro2System
 ```java
/**
 * Callback from the method getSupportedData();
 */
void onSupportedDataReceived(ArrayList<FeatureWithData> data);
 
/**
 * Callback for when the SubscribeToData method is successfully executed.
 */
void onSubscribeSuccess();
```

### CommunicationCallback
This is the callback for the base communcation callback interface
```java
/**
 * Callback for when the console has been disconnected from the application.
 * @param device Which device has been disconnected.
 */
void DeviceDisconnected(DeviceBase device);

/**
 * Callback when there was an issue with the communication of the data
 * @param reason Reason for the failed communication
 *
 */
void FailedCommunication(CommunicationCallback.FailedCommunicationReason reason);

/**
 * Callback giving the details of the communication stats. Will be given every second
 * @param commandSet the command set where the stats are coming from
 * @param stats Stats as a String
 */
void onCommunicationStatsDetailsUpdated(MainUtility.DeviceCommandSet commandSet, String stats);
```

### FitPro2Device
This is a small object that contains device information that is not feasible to contain as Feature Data. It is
stored as a HashMap of data like serial number, software and hardware version, etc. The info will be as an
enumeration with their values as strings.
```java
/**
 * Returns a list of data associated with the connected console.
 * @return HashMap object of the data
 */
public Map<FitPro2Utility.ProductInfo, String> getDeviceInfo()
```

### FeatureReceiver
This abstract class is used to register a receiver with the Fitpro2System class by just overriding the onFeatureUpdated method. It allows several outside classes in the UI app to receive updates from a single feature, as well as a single receiver collecting events from multiple features.
```java
/**
 * Callback for when the given feature's value has been updated
 * @param feature    Feature's value that was updated
 * @param value    new value of feature
 */
public abstract void onFeatureUpdated(FitPro2Utility.Feature feature, float value)
```
Below is an example of how it will be able to be used.
```java
private FeatureReceiver featuresReceiver = new FeatureReceiver() {
    @Overrride
		public void onFeatureUpdated(FitPro2Utility.Feature feature, float value) {
		    //add code here
		}
}

public RegisterKph() {
    this.fitPro2System.registerFeature(featuresReceiver, FitPro2Utility.Feature.TargetKph);
}

public RegisterGrade() {
		this.fitpro2System.registerFeature(featuresReceiver, FitPro2Utility.Feature.TargetGrade);
}
```

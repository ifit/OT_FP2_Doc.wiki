## Heart Rate Monitor Overview

The exercise machine, able to detect Heart Rate Monitors within its range, will save the Heart Rate Monitors information in a file on the Brain Board. When that file is updated, it will notify the app through a feature ID in FitPro2. You MUST subscribe to the HRFile feature ID or you will not recieve updates.

## Subscribe to FitPro2 Feature ID

Before we get the Heart Rate File we need to subscribe to the correct feature ID in order to get updates. This is generally done automatically as it is custom to subscribe to all available features.

Here is an example of subscribing to all data features

```
    private FitPro2System fitPro2System;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        this.fitPro2System = (FitPro2System)(CommunicateWithAndroidLib.ConnectedDevice.getInterpreter(MainUtility.DeviceInterpreter.FitPro2));
        this.fitPro2System.setCommunicationCallback(this);
        this.fitPro2System.setCommunicationStatsCallback(this);

        ArrayList<FitPro2Utility.Feature> features = this.fitPro2System.getSupportedFeatures();
        for (FitPro2Utility.Feature id: features) {
            this.fitPro2System.registerFeature(featuresReceiver, id);
        }
    }
```

If not already created, create a FeatureReceiver that you will override for 'onFfeatureUpdated' callback. Setup a HRFile feature case in the switch statement to handle any updates. The float variable 'value' will not be used when the HRFile comes through on the 'onFeatureUpdated' method.

```
    private FeatureReceiver featuresReceiver = new FeatureReceiver() {
        @Override
        public void onFeatureUpdated(FitPro2Utility.Feature feature, float value) {
            switch (feature) {
                case SystemMode: // 102
                case HRFile: // 232
                    fileSystem.ReadFromFile(FileSystemUtility.RequestItem.HRMHeader);
                    break;
            }
        }
    };
```

## Hear Rate Monitor data objects

The Heart Rate Monitor object will be passed back in publicly accessed Java Object. 

```
public class HearRateMonitorObject {

    private ArrayList<HeartRateMonitorEntryObject> heartRateMonitorEntryObjects;

    public HearRateMonitorObject() {}

    public ArrayList<HeartRateMonitorEntryObject> getHeartRateMonitorEntryObjects() {
        return heartRateMonitorEntryObjects;
    }

    public void setHeartRateMonitorEntryObjects(ArrayList<HeartRateMonitorEntryObject> heartRateMonitorEntryObjects) {}
}
```

The Object contains an ArrayList of HeartRateMonitorEntryObjects. 

```
public class HeartRateMonitorEntryObject {

    private int deviceType;

    private int deviceNumber;

    private int signalStrength;

    private int manufacturerID;

    private int serialNumberLSB;

    private int serialNumberMSB;

    private int hardwareVersion;

    private int softwareVersion;

    private int modelNumber;

    private int serialNumberCalculated;

    /*
    Getters and Setters for each variable contained in this object.
    */

}
```

The Arraylist of Heart Rate Monitors is packaged into the single object to be passed through callbacks into the Android App. 


## Heart Rate File Callback

In order to get the callback in the app, extend the FileSystemCallback interface

```
public class FileSystemInteractiveController extends InteractiveFileSystemBase implements DeviceDisconnectedCallback, FileSystemCallback {

    private FileSystem fileSystem;

    public FileSystemInteractiveController(InteractiveCallback internalCallback) {}

    @Override
    public void OnDataReceived(ArrayList<DataPacket> arrayList) {}

    @Override
    public void OnRead(byte[] bytes, UUID uuid) {}

    @Override
    public void onHeartRateFileUpdate(HearRateMonitorObject heartRateObjects){
        super.interactiveCallback.onHeartRateFileUpdate(heartRateObjects);
    }

}
```
You now have access to the updated Heart Rate monitor file.

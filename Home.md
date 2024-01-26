# True Heading

magneticHeading and trueHeading are two different types of orientations used to indicate direction.

**magnetic heading**: This is an orientation based on the geomagnetic field. That is, it is the azimuth angle with respect to north as indicated by the earth's magnetic field. This value is affected by the geomagnetic field and therefore depends on geographic location and variations in the geomagnetic field.

**true heading**: This is the azimuth relative to the geographic north pole (true north). Since true north is based on the earth's axis of rotation, it is not affected by the geomagnetic field. However, to accurately determine true north, the deviation between the device's current position and the geomagnetic field must be taken into account.

CompassX uses trueHeading to obtain a more accurate value from north.

# Calibration

![How to calibrate compass](https://lh3.googleusercontent.com/eloZBMBLQ9o8CC_84rfN-JedVCdzStQhhbs1FImcgOEmUYoeijg-tS4xNh6Kmd234n4=w350)

It is impossible to get perfect values with the physical compass sensor on the phone. However, calibration can improve accuracy.

Hold the smartphone and draw the number "8" Repeat a couple of times.  You can see more details on [google maps](https://arc.net/l/quote/rshihwtu).

# Checking the accuracy of CompassX

Prepare an actual iOS device.

1. Go to Settings -> Privacy & Security -> Location Service -> System Service -> Calibrate Compass = On
2. Go to Settings -> Compass app -> Use true north = On

After calibrating the device sufficiently, compare the CompassX `heading` with the iOS compass app.

Android will be compared to the iOS device prepared here.
Unfortunately, Google does not provide a standard compass app, we do not recommend using third-party apps from the Google Play Store for measuring accuracy. You don't know if they really provide true heading.
In Android, the sensors on each device are different, so there are individual differences.

# How does it work

## True heading

### - iOS: Use CoreLocation library's CLLocationManager. Obtain using [CLHeading.trueHeading](https://developer.apple.com/documentation/corelocation/clheading/1423568-trueheading).

```swift
public func locationManager(_ manager: CLLocationManager, didUpdateHeading newHeading: CLHeading) {
    eventSink?(newHeading.trueHeading)
}
```

### - Android: Use [Sensor.TYPE_HEADING](https://developer.android.com/reference/android/hardware/Sensor#STRING_TYPE_HEADING) from the android.hardware.Sensor library.

```kotlin
override fun onAttachedToEngine(flutterPluginBinding: FlutterPlugin.FlutterPluginBinding) {
    context = flutterPluginBinding.applicationContext
    sensorManager = context?.getSystemService(Context.SENSOR_SERVICE) as SensorManager
    headingSensor = sensorManager?.getDefaultSensor(Sensor.TYPE_HEADING)
}
```

However, Sensor.TYPE_HEADING was added from API 33 and is still rare in Android devices. Therefore, in most cases, it is necessary to calculate using [Sensor.TYPE_ROTATION_VECTOR](https://developer.android.com/reference/android/hardware/Sensor#STRING_TYPE_ROTATION_VECTOR) adjusted with declination.

Calculate the true heading based on the true north by adding the magnetic declination to the azimuth based on the geomagnetic north.

Calculation formula: trueHeading = azimuth + declination

Azimuth (Geomagnetic direction): This is the angle based on geomagnetic north representing the direction to a target from a specific point.

Declination (Magnetic declination): Magnetic declination is the angular difference between magnetic north (geomagnetic north) and geographic north (true north) at a location. This value varies by geographic location and changes over time.

Add sensor
```kotlin
override fun onAttachedToEngine(flutterPluginBinding: FlutterPlugin.FlutterPluginBinding) {
    ///
    rotationVectorSensor = sensorManager?.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR)
    ///
}
```

Calculate azimuth with ROTATION_VECTOR sensor
```kotlin
override fun onSensorChanged(event: SensorEvent) {
    if (event.sensor.type == Sensor.TYPE_ROTATION_VECTOR) {
        val rotationMatrix = FloatArray(9)
        SensorManager.getRotationMatrixFromVector(rotationMatrix, event.values)
        val orientationAngles = FloatArray(3)
        SensorManager.getOrientation(rotationMatrix, orientationAngles)
        val azimuth = Math.toDegrees(orientationAngles[0].toDouble()).toFloat()
    }
}
```

Obtain location and calculate declination from GeomagneticField
```kotlin
locationListener = object : LocationListener {
    override fun onLocationChanged(location: Location) {
        currentLocation = location
    }
    ///
}
private fun calculateTrueHeading(azimuth: Float): Float {
    val declination = currentLocation?.let {
        val geoField = GeomagneticField(
            it.latitude.toFloat(),
            it.longitude.toFloat(),
            it.altitude.toFloat(),
            System.currentTimeMillis()
        )
        geoField.declination
    } ?: 0f
}
```

Calculate trueHeading from azimuth and declination
```kotlin
///
var trueHeading = azimuth + declination
if (trueHeading < 0) trueHeading += 360
if (trueHeading >= 360) trueHeading -= 360
return trueHeading
```

## Accuracy
Due to the use of physical sensors, results can be unstable. Calibration may be necessary in situations where accuracy is crucial. On Android, the type of sensors varies by device, leading to significant differences.

### - iOS: Obtain using [CLHeading.headingAccuracy](https://developer.apple.com/documentation/corelocation/clheading/1423705-headingaccuracy).
Estimated error. Larger values indicate greater deviation. Negative values are returned when estimation is not possible. (degrees)
```swift
public func locationManager(_ manager: CLLocationManager, didUpdateHeading newHeading: CLHeading) {
    eventSink?(newHeading.headingAccuracy)
}
```

### - Android: Acquired through SensorEventListener.
Accuracy can be obtained with [SensorManager.SENSOR_STATUS_ACCURACY](https://developer.android.com/reference/kotlin/android/hardware/SensorManager#sensor_status_accuracy_high)
```kotlin
override fun onAccuracyChanged(sensor: Sensor, accuracy: Int) {
    if (sensor != rotationVectorSensor && sensor != headingSensor) {
        return
    }
    val shouldCalibrate = accuracy != SensorManager.SENSOR_STATUS_ACCURACY_HIGH
    events.success(shouldCalibrate)
}
```

For [Rotation Vector Sensor](https://source.android.com/docs/core/interaction/sensors/sensor-types?hl=ja#rotation_vector),
event.values[4] can provide the estimated error. However, many devices lack the necessary sensors for estimation, in which case -1 is returned. (radians)
```kotlin
override fun onSensorChanged(event: SensorEvent) {
    if (event.sensor.type == Sensor.TYPE_ROTATION_VECTOR) {
       var estimatedAccuracy = event.values[4]
    }
}
```
For [Heading Sensor](https://source.android.com/docs/core/interaction/sensors/sensor-types?hl=ja#automotive_sensors),
event.values[1] can provide the estimated error. (degrees)


# References

- [Developing compass android application](https://talesofcode.com/developing-compass-android-application/)
- [About bearing and azimuth](https://www.jmc.or.jp/keihatsu-kyouiku/faq/faq-map-list/faq-map-page2/)
- [Sensor Types](https://source.android.com/docs/core/interaction/sensors/sensor-types)
- [Android Compass Project on GitHub](https://github.com/Kr0oked/Compass)
- [Getting heading by Apple](https://developer.apple.com/documentation/corelocation/getting_heading_and_course_information)
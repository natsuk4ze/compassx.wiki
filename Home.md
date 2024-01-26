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

### - iOS: CoreLocation ライブラリのCLLocationManagerを使う。[CLHeading.trueHeading](https://developer.apple.com/documentation/corelocation/clheading/1423568-trueheading)で取得できる。

```swift
public func locationManager(_ manager: CLLocationManager, didUpdateHeading newHeading: CLHeading) {
    eventSink?(newHeading.trueHeading)
}
```

### - Android: android.hardware.Sensor ライブラリの[Sensor.TYPE_HEADING](https://developer.android.com/reference/android/hardware/Sensor#STRING_TYPE_HEADING)を使う。

```kotlin
override fun onAttachedToEngine(flutterPluginBinding: FlutterPlugin.FlutterPluginBinding) {
    context = flutterPluginBinding.applicationContext
    sensorManager = context?.getSystemService(Context.SENSOR_SERVICE) as SensorManager
    headingSensor = sensorManager?.getDefaultSensor(Sensor.TYPE_HEADING)
}
```

しかし、`Sensor.TYPE_HEADING`はAPI33から追加された上に、搭載されているAndroidデバイスはまだ少ない。よって、
ほとんどの場合は[Sensor.TYPE_ROTATION_VECTOR](https://developer.android.com/reference/android/hardware/Sensor#STRING_TYPE_ROTATION_VECTOR)をdeclinationで修正して計算する必要がある。

地磁気に基づく方位角（azimuth）に地磁気の偏差（declination）を加えることで、真北に基づく方位角（trueHeading）を求める。

**計算式: trueHeading = azimuth + declination**
> Azimuth (地磁気方位): これは、特定の地点から見た目標までの方向を地磁気の北を基準にした角度で表したものです。

> Declination (地磁気の偏差): 地磁気の偏差は、ある場所における地磁気の北（磁北）と地理的な北（真北）との間の角度差です。この値は地理的な位置によって異なり、また時間の経過とともに変化します。

センサーを追加
```kotlin
override fun onAttachedToEngine(flutterPluginBinding: FlutterPlugin.FlutterPluginBinding) {
    ///
    rotationVectorSensor = sensorManager?.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR)
    ///
}
```

ROTATION_VECTORセンサーで、azimuthを計算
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

位置情報を取得し、GeomagneticFieldから、declinationを求める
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

azimuthとdeclinationからtrueHeadingを計算
```kotlin
///
var trueHeading = azimuth + declination
if (trueHeading < 0) trueHeading += 360
if (trueHeading >= 360) trueHeading -= 360
return trueHeading
```

## Accuracy
物理的なセンサーを使用する都合上、不安定。正確さが求められる場面では、ユーザーに[キャリブレーション](https://www.youtube.com/watch?v=cCMVQ5hxrRM)を求める必要がある。Androidでは、デバイス毎に搭載されているセンサーも違うため、差が大きい。

### - iOS: [CLHeading.headingAccuracy](https://developer.apple.com/documentation/corelocation/clheading/1423705-headingaccuracy)で取得できる。
推定誤差。大きい程ずれていることになる。推定できない場合は負の値が返される。(degree)
```swift
public func locationManager(_ manager: CLLocationManager, didUpdateHeading newHeading: CLHeading) {
    eventSink?(newHeading.headingAccuracy)
}
```

### - Android: SensorEventListenerで取得。

[SensorManager.SENSOR_STATUS_ACCURACY](https://developer.android.com/reference/kotlin/android/hardware/SensorManager#sensor_status_accuracy_high)で精度が取得できる
```kotlin
override fun onAccuracyChanged(sensor: Sensor, accuracy: Int) {
    if (sensor != rotationVectorSensor && sensor != headingSensor) {
        return
    }
    val shouldCalibrate = accuracy != SensorManager.SENSOR_STATUS_ACCURACY_HIGH
    events.success(shouldCalibrate)
}
```

[Rotation Vector Sensor](https://source.android.com/docs/core/interaction/sensors/sensor-types?hl=ja#rotation_vector)の
event.values[4]で、推定誤差を取得できるが、推定するためのセンサーが搭載されていないデバイスも多く、その場合は-1が返される。(ラジアン)
```kotlin
override fun onSensorChanged(event: SensorEvent) {
    if (event.sensor.type == Sensor.TYPE_ROTATION_VECTOR) {
       var estimatedAccuracy = event.values[4]
    }
}
```
[Heading Sensor](https://source.android.com/docs/core/interaction/sensors/sensor-types?hl=ja#automotive_sensors)の
event.values[1]で、推定誤差を取得できる。(degree)


参考記事
- [developing compass android application](https://talesofcode.com/developing-compass-android-application/)
- [方位、方位角とは](https://www.jmc.or.jp/keihatsu-kyouiku/faq/faq-map-list/faq-map-page2/)
- [Sensor Type](https://source.android.com/docs/core/interaction/sensors/sensor-types?hl=ja)
- [Android Compass Projet on GitHub](https://github.com/Kr0oked/Compass)
- [getting heading by Apple](https://developer.apple.com/documentation/corelocation/getting_heading_and_course_information)
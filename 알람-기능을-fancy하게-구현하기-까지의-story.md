## Plz Stop에 알람이 필요한 이유??

💡 막차 시간 확인을 위해 사용자가 계속 핸드폰을 붙잡고 확인하는게 아니라 알람을 울려 막차시간이 임박하다는것을 알려주기 위해서

## Plz Stop의 알람 기능 요구사항

- 사용자가 막차시간 전 원하는 시간에 알람을 등록하면 해당 시간에 `정확하게` 울려야함
- 사용자가 알람 해제를 할 수 있도록 `알람 해제 화면`을 보여줘야 함
- 알람의 소리 또는 진동이 사용자가 `알람해제` 또는 `미션시작` 버튼을 누르기 전까지 `계속` 울려야함

## 그렇다면 GO

## 1. 정확한 시간에 울리는 알람

[AlarmManager](https://www.notion.so/AlarmManager-e8a8a13a900e45b7b0ba97b9392c2484)를 통해 지정된 시간에 이벤트를 발생시킬 수 있습니다.

![image](https://user-images.githubusercontent.com/61337202/208232120-9af92cad-3df0-4154-8744-4db326290a99.png)

위 안드로이드 공식 문서를 통해 확인 해보면 정확한 시간에 알람을 울리게 하기 위해서는 `setExact()`, `setExactAndAllowWhileIdle()`, `setAlarmClock()` API를 제공하는것을 확인할 수 있습니다.

- setExact() : API 버전이 올라가면서 더 이상 정확한 시간을 보장할 수 없는 API 입니다.
- setExactAndAllowWhileIdle() : 정확한 알람시간을 보장하고 Doze 모드 동안에도 알람을 발생 시키는 API 입니다.
- setAlarmClock() : setExactAndAllowWhileIdle과 달리 비슷한 시간대의 모든 앱들을 Doze 모드에서 깨우고 정확도도 정확합니다. 하지만 여러 앱의 백그라운드 작업이 재활성화되어 배터리 자원을 상대적으로 많이 잡아먹어 의도된 목적으로만 사용해야 합니다.


![image](https://user-images.githubusercontent.com/61337202/208232147-dadba38b-97c1-4b71-8e4b-5927b3ef73c6.png)

정확한 시간에 알람을 울리게 하는 행위는 특히 절전 모드에서 `배터리 리소스에` 영향을 많이 끼칩니다. 또한 배치를 통해 시스템 리소스를 보다 효율적으로 사용하는 행위도 할 수 없습니다.

![image](https://user-images.githubusercontent.com/61337202/208232156-dbab914a-6d20-41e5-8e37-d145b09ec5c0.png)

이러한 리소스 문제를 해결하고자 구글에서는 Android12 버전 이상 부터는 [SCHEDULE_EXACT_ALARM](https://www.notion.so/Android12-Alarm-476c0c0f6ac3485f96ddfdff1176fb34) 권한을 추가해야 합니다. 해당 퍼미션을 추가하게 되면 리소스를 절약할 수 있습니다.

### Plz Stop 예시

```kotlin
class AlarmFunctions(
    private val context: Context
) {
    fun callAlarm(lastTime: String, alarmTime: Int) {
        
				...

        val alarmReceiverPendingIntent = context.getBroadcastPendingIntent(
            Intent(context, AlarmReceiver::class.java),
            ALARM_CODE
        )

        val alarmManager = context.getSystemService(Context.ALARM_SERVICE) as AlarmManager
        alarmManager.setExactAndAllowWhileIdle(
            AlarmManager.RTC_WAKEUP,
            makeFullTime(lastTime).timeInMillis - (alarmTime * 60 * 1000),
            alarmReceiverPendingIntent
        )
    }

    fun cancelAlarm() {
        val alarmManager = context.getSystemService(Context.ALARM_SERVICE) as AlarmManager
        val alarmReceiverPendingIntent = context.getBroadcastPendingIntent(
            Intent(context, AlarmReceiver::class.java),
            ALARM_CODE
        )

        alarmManager.cancel(alarmReceiverPendingIntent)

        ...
    }

}
```

```kotlin
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    package="com.stop">

    ...

    <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
    
		...
```

Plz Stop 앱에서는 AlarmFunction 이라는 클래스를 만들고 Hilt에서 Singleton으로 instance를 만들어 주입받아 사용하는 방식으로 사용하였습니다.

## 2. start 알람 해제 화면

알람이 시작되면 사용자에게 화면을 띄워 알람을 해제하거나 미션을 시작할 수 있게 해야 합니다.

![image](https://user-images.githubusercontent.com/61337202/208232197-cba3a55d-d7f2-401d-8e4f-c48b588345f3.png)

하지만 안드로이드 공식 문서에 따르면 `백그라운드에서 액티비티 실행에 제한`을 두고 있습니다. 또한 `포그라운 서비스를 실행하더라도 앱은 여전히 백그라운드`에 있는 것으로 간주하고 있어 액티비티 실행에 제한이 있습니다.

![image](https://user-images.githubusercontent.com/61337202/208232217-40f4aa92-c73d-4ac2-8566-df0cf264f6fb.png)

![image](https://user-images.githubusercontent.com/61337202/208232228-0cd5569b-6e2c-4bb9-b2ab-2aa38a3b847c.png)

그래서 공식 문서에서는 백그라운드에서 액티비티 실행을 원한다면, Notification과 [Full Screen Intent](https://www.notion.so/Full-Screen-Intent-186425c05218495da5262528da165b98)를 권장하고 있습니다.

그러나 Full Screen Intent를 사용하더라도 항상 화면 전체로 나오는 것은 아니였고, 아래와 같이 Heads Up Notifiction만 보여주는 경우도 있었습니다.

![image](https://user-images.githubusercontent.com/61337202/208232263-29de901e-4de8-4076-a1f0-cfef2f5753dc.png)

그래서 이러한 부분을 해소하고자 [알라미](https://play.google.com/store/apps/details?id=droom.sleepIfUCan) 앱을 들여다 보았습니다.

![image](https://user-images.githubusercontent.com/61337202/208232312-1907e72b-d1be-47f0-9d9b-d3edc08caece.png)

![image](https://user-images.githubusercontent.com/61337202/208232324-b106ef29-f4f0-45aa-ad1d-04690fd8c686.png)


알라미 앱을 살펴보니 `다른 앱 위에 그리기 권한`을 요청하고 있고 해당 권한을 허용 하는 경우 알람 해제 화면이 뜨는것을 확인할 수 있었습니다.

![image](https://user-images.githubusercontent.com/61337202/208232347-8a5f5ad2-3965-485b-9db9-60aab63d72bf.png)

알라미 홈페이지 확인할 수 있듯이 다른 앱 위에 그리기 권한을 통해 `항상 전체 화면`을 띄우는 것을 확인할 수 있었습니다.

이를 바탕으로 팀원들과 모여 회의를 하였습니다.

👨🏻‍💻 본인 : 여러분!! 알라미 앱을 보면 다른 앱 위에 그리기 권한을 허용하는 경우 항상 전체 화면을 띄워 알람해제할 수 있도록 유도하고있는데, 이처럼 저희 앱도 항상 전체 화면을 뜨게 해야할까요??
</br>

👩🏻‍💻 팀원 1 : 굳이요?? 어차피 노티랑 소리나 진동이 울리지 않나요??
</br>

👩🏻‍💻 👨🏻‍💻 팀원 2, 3 : 오히려 사용자에게 부정적인 경험을 주지 않을까요??
</br>

👨🏻‍💻 본인 : 맞아요, 오히려 제가 다른 앱을 사용중인데 화면이 뜬다면 기분이 나쁠 수도 있을꺼 같아요.
</br>

### Plz Stop 예시

```kotlin
fun Context.getAlarmHighNotification(
    pendingIntent: PendingIntent, content: String
): Notification {
    val id = applicationContext.getString(R.string.notification_channel_high_id)
    val name = applicationContext.getString(R.string.notification_channel_high_name)
    val title = applicationContext.getString(R.string.notification_title)

    createHighNotificationChannel(applicationContext, id, name)

    return NotificationCompat.Builder(applicationContext, id).setContentTitle(title).setContentText(content).setSmallIcon(R.mipmap.ic_bus).setAutoCancel(true)
        .setPriority(NotificationCompat.PRIORITY_HIGH).setCategory(NotificationCompat.CATEGORY_ALARM).setContentIntent(pendingIntent).setFullScreenIntent(pendingIntent, true).build()
}

private fun createHighNotificationChannel(context: Context, id: String, name: String) {
    if (isMoreThanOreo()) {
        val notificationManager = context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        val importance = NotificationManager.IMPORTANCE_HIGH

        NotificationChannel(
            id, name, importance
        ).apply {
            notificationManager.createNotificationChannel(this)
        }
    }
}
```

Plz Stop에서는 Context 유틸 파일을 만들어 해당 코드들을 관리하고 있습니다. 

Full Screen Intent를 사용하기 위해서는 `IMPORTANCE_HIGH`인 Notification Channel이 필수입니다.

또한, `Priority_HIGH` 역시 설정해 주어야 합니다.

## 3. 죽지 않는 서비스

사용자가 알람을 해제하거나 미션을 시작하기 전까지 계속 소리나 진동이 울리기 위해서 처음에는 아래와 같이 Notification에 `setSound()`와 `setVibrate()` API를 통해 소리나 진동이 울리게 하고 알람을 해제하거나 미션을 시작할 때 해당 `Notification을 지우는 방식`을 생각하였습니다.

```kotlin
return NotificationCompat.Builder(applicationContext, id)
        .setContentTitle(title)
        .setContentText(content)
        .setSmallIcon(R.mipmap.ic_bus)
        .setSound(uri)
        .setVibrate(pattern)
        .setOngoing(true)
        .setContentIntent(pendingIntent)
        .build()
```

하지만 구현하고 보니 Notification은 사용자의 `디바이스 소리 설정`에 영향을 받기 때문에 사용자가 `무음`으로 설정하면 알람이 울리지 않는다는 문제점을 확인하였습니다.

뿐만아니라 사용자가 알람을 등록할때 `소리로 설정하였다면 setSound를` 추가하였고 `진동으로 설정하였다면 setVibrate를` 추가하였지만 디바이스 소리 설정에 영향을 받기 때문에 원하는 방식이 아니였습니다.

추가로 공부해보니 [죽지않는 서비스](https://www.notion.so/1dfe7384ad674d73ad023db8c429ec24)를 구현하여 해당 서비스안에서 소리 또는 진동을 울리게 해야하는것을 확인하였습니다.

![image](https://user-images.githubusercontent.com/61337202/208232453-9a7fab9c-37f7-4cca-a7bb-fd02e6b62f3a.png)

하지만 알람이 울리는 상황일 때는 거진 백그라운드에서 서비스를 실행해야합니다.

하지만 안드로이드 8.0 부터는 백그라운드에서 서비스를 실행하는 작업은 `IllegalStateException`을 발생하고 있습니다.

![image](https://user-images.githubusercontent.com/61337202/208232461-841880ab-49e4-46cc-adbf-a3409bbe09ea.png)

![image](https://user-images.githubusercontent.com/61337202/208232472-1f80eef2-d29a-446f-932a-a0d7142549c1.png)

하지만 위 두개의 공식문서를 조합해서 확인해보면, Alarm에서의 `PendingIntent는 몇 분 동안 임시 허용 목록`에 들어갑니다. 또한, `startForegroundService()를 통해 포그라운드 서비스`를 시작하는 것은 가능합니다. 이 경우에는 `Notification을 startForeground()`를 통해 호출을 무조건 해야 하는것을 알 수 있었습니다.

![image](https://user-images.githubusercontent.com/61337202/208232488-1908b1dd-c30e-4f5e-aa50-7bfbd0939935.png)

이를 바탕으로 Plz Stop에서는 다음과 같은 순서로 서비스가 죽지 않게 구현하였습니다.

1. 앱이 비정상적으로 종료되어 SoundService가 죽을 때, `AlarmManager`의 PendingIntent를 통해 Broadcast합니다.
2. Android 8.0 이상이라면 startForegroundService()로 `SoundRestartService`로, 그렇지 않으면 startService()로 `SoundService`를 호출하였습니다.
3. 이후, SoundRestartService에서는 5초 이내에 `startForeGround()`를 호출하고 startService()로 SoundService를 호출 합니다.

이러한 과정을 통해 SoundService에서 발생하는 소리나 진동이 사용자가 알람을 해제하거나 미션을 시작하기 전까지는 계속 발생하게 됩니다.

### Plz Stop 예시

```kotlin
class AlarmReceiver : BroadcastReceiver() {

    override fun onReceive(context: Context, intent: Intent) {
        
				...

        if (isMoreThanOreo()) {
            val soundRestartServiceIntent = Intent(context, SoundRestartService::class.java)
            context.startForegroundService(soundRestartServiceIntent)

						...            

        } else {
            val soundServiceIntent = Intent(context, SoundService::class.java)
            context.startService(soundServiceIntent)

            ...

        }
    }

}
```

AlarmReceiver에서는 버전체크를 통해 `SoundRestartService`를 시작하거나 `SoundService`를 시작합니다.

```kotlin
class SoundService : LifecycleService() {

		...

    private var mediaPlayer: MediaPlayer? = null
    private var vibrator: Vibrator? = null
    private var vibratorManager: VibratorManager? = null

    override fun onCreate() {
        super.onCreate()
        normalExit = false

				/// 소리 또는 진동을 발생시키는 로직

    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        super.onStartCommand(intent, flags, startId)

        return START_STICKY
    }

    override fun onDestroy() {
        
				...

        if (!normalExit) {
            setAlarmTimer()
        }

        super.onDestroy()
    }

    private fun setAlarmTimer() {
        val restartPendingIntent = this.getBroadcastPendingIntent(
            Intent(this, AlarmReceiver::class.java),
            ALARM_CODE
        )
        val alarmManager = getSystemService(Context.ALARM_SERVICE) as AlarmManager
        alarmManager.setExactAndAllowWhileIdle(
            AlarmManager.RTC_WAKEUP,
            System.currentTimeMillis(),
            restartPendingIntent
        )
    }

    companion object {
        var normalExit: Boolean = false
    }

}
```

`SoundService에서는 정상적으로 종료되었는지` 확인하는 과정을 거칩니다. 만약 비정상적으로 종료된다면 AlarmManager를 통해 바로 `AlarmReceiver를 트리거되도록 하여 다시 실행`하도록 합니다.

  

```kotlin
class SoundRestartService : Service() {

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val notImportantPendingIntent = this.getActivityPendingIntent(
            Intent(this, AlarmActivity::class.java),
            ALARM_CODE
        )
        val notImportantNotification = this.getAlarmDefaultNotification(
            notImportantPendingIntent,
            ""
        )
        startForeground(ALARM_NOTIFICATION_ID, notImportantNotification)

        val serviceIntent = Intent(this, SoundService::class.java)
        startService(serviceIntent)

        stopForeground(true)
        stopSelf()

        return START_NOT_STICKY
    }

    override fun onBind(intent: Intent?): IBinder? {
        return null
    }
}
```

SoundRestartService에서는 `의미없는 notification`을 만들어 `startForeground()`호출하고 startService()를 통해 `SoundService를 실행`하고 바로 죽도록 `stopSelf()`를 호출합니다

## 요약

- 사용자가 막차시간 전 원하는 시간에 알람을 등록하면 해당 시간에 정확하게 울려야함

  **→ setExactAndWhileIdle(), SCHEDULE_EXACT_TIME**

- 사용자가 알람 해제를 할 수 있도록 알람 해제 화면을 보여줘야 함

  **→ Full Screen Intent**

- 알람의 소리 또는 진동이 사용자가 알람해제 또는 미션시작 버튼을 누르기 전까지 계속 울려야함

  **→ ForegroundService()**
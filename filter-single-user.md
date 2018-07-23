# ارسال اعلان به کاربر خاص

## با کمک pushe_id

**راه حل پیشنهادی پوشه**

روی گوشی با کمک این کد میتونید پوشه‌آی‌دی کاربر رو بگیرید

```java
String pid = Pushe.getPusheId(this);
```

هنگام ارسال اعلان از فیلتری مشابه زیر استفاده کنید

```json
{
  "applications": ["YOUR_APPLICATION_ID"],
  "notification": {
    "title": "this is the title",
    "content": "this is the content"
  },
  "filter": {
    "imei": ["PUSHE_ID_GOES_HERE"]
  }
}
```

## با کمک android_id

روی گوشی با کمک این کد میتونید اندرویدآی‌دی کاربر رو بگیرید
([لینک](https://developer.android.com/reference/android/provider/Settings.Secure.html#ANDROID_ID) راهنما)

```java
String androidId = Settings.Secure.getString(
    this.getContentResolver(),
    Settings.Secure.ANDROID_ID
);
```

هنگام ارسال اعلان از فیلتری مشابه زیر استفاده کنید

```json
{
  "applications": ["YOUR_APPLICATION_ID"],
  "notification": {
    "title": "this is the title",
    "content": "this is the content"
  },
  "filter": {
    "device_id": ["ANDROID_ID_GOED_HERE"]
  }
}
```

## با کمک instance_id

روی گوشی با کمک این کد میتونید اینستس‌آی‌دی کاربر رو بگیرید
([لینک](https://developers.google.com/instance-id/guides/android-implementation) راهنما)

```java
String iid = InstanceID.getInstance(context).getId();
```

هنگام ارسال اعلان از فیلتری مشابه زیر استفاده کنید

```json
{
  "applications": ["YOUR_APPLICATION_ID"],
  "notification": {
    "title": "this is the title",
    "content": "this is the content"
  },
  "filter": {
    "instance_id": ["INSTANCE_ID_GOES_HERE"]
  }
}
```

## با کمک imei

ارسال اعلان با کمک کد آی‌ام‌ای‌آی مدتی هست که از طریق پوشه امکان پذیر نیست

## با کمک برنامه گرفتن پوشه آی‌دی

اگر فعلا در وضعیت تست هستید و حوصله و علاقه ندارید کد مربوط به گرفتن پوشه‌آی‌دی رو به برنامه تون اضافه کنید می‌تونید با کمک این برنامه پوشه‌آی‌دی گوشی خودتون رو به دست بیارید

پس از نصب این برنامه و باز کردن اون می‌تونید پوشه‌آی‌دی خودتون رو مشاهده کنید

لینک دانلود برنامه:
https://github.com/aliva/pushe-api-samples/blob/master/files/pusheId-v1.2.apk

[[https://github.com/aliva/pushe-api-samples/blob/master/files/pusheId-v1.2.jpg|alt=screenshot]]
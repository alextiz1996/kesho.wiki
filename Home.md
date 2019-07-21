# kesho

create a new instance, need context kesh instance and cache type.

```kotlin
   val kesho = Kesho(this, Kesho.SHARED_PREFERENCES_MANAGER)
```
when enabling encryption data, add two parameters in a constructor, parameters include encrypt type and encrypt key

```kotlin
   val kesho = Kesho(this, Kesho.SHARED_PREFERENCES_MANAGER, Kesho.Encrypt.DESEDE_ENCRYPT,"_hello_world_secret_key_")
```

push data

```kotlin
   kesho.push(YOUR_KEY, your_value)
```

when store data with TTL(time to life), should be pass time

```kotlin
   kesho.push(YOUR_KEY, your_value, Kesho.ONE_HOURS)
```

pull data

```kotlin
   kesho.pull(YOUR_KEY, default_value)
``` 

when retrieving custom object class like data model, should be pass class type 

```kotlin
   kesho.pull(KEY_OBJECT, default_value, SampleModel::class)
```

remove specific key

```kotlin
   kesho.remove(YOUR_KEY)
```

clear all key

```kotlin
   kesho.clear()
```


has specific key

```kotlin
   kesho.has(YOUR_KEY)
```

valid specific key

```kotlin
   kesho.valid(YOUR_KEY)
```

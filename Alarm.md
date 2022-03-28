# Alarm
Alarms are a modification of the standard dart `Timer` class. They can be used like timers, waiting a certain duration until firing a callback, however with a few differences.

There are 2 variants of Alarms, `Duration` alarms and `DateTime` alarms.

## `Duration` Alarms
`Duration` Alarms work more or less the same as the standard dart `Timer`. They take in a `Duration`, and after `Alarm.start()` is called, they wait for the given `Duration` and then run their callback.

```dart
Log log = Log("Alarm");

Alarm alarm = Alarm.duration(const Duration(seconds:10), () {
  log.info("Alarm went off!");
});
```
This alarm will not start its' countdown until you call `Alarm.start()`.
The alarm will then log "Alarm went off!" to the console after 10 seconds.

## `DateTime` Alarms
`DateTime` Alarms are somewhat different. Rather than taking in a `Duration`, they take in a `DateTime`.

```dart
Log log = Log("Alarm");

Alarm alarm = Alarm.at(const DateTime.utc(2022, 3, 28), () {
  log.info("Alarm went off!");
});
```
This alarm will now fire at the given `DateTime`. Unlike `Duration` alarms, you do not need to call `Alarm.start()`. If the `DateTime` is in the past, then the alarm will fire immediately.

 


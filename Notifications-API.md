### _int_ `multishell.sendNotification(s: applicationName, s: message)` 
Adds a notification to the Notification tray, and plays a sound.

### _bool_ `multishell.dismissNotification(n: notificationId)` 
Removes a notification from the notification list. `notificationId` is returned when a notification is created.

### _table_ `multishell.getNotifications()` 
Get all current notifications. They will be returned in the following structure:
```
{
  [1] = {
    application = "zOS",
    time = "12:34 PM", -- note: this is in real time
    message = "Example notification"
  }
}
```

**Note:** `multishell` will be changed to `notifications` in the next update.
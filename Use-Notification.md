`MMM-CalendarExt` can converse with other modules.

# Available Request Notifications

|notification    |payload structure |description    |
|--- |--- |--- |
|`CURRENT_PROFILE` |String| Request for change profile configuration and/or redraw view by profile class name.|
|`CALEXT_TELL_SCHEDULE`|{filter:{}, sessionId:'`sessionId`'} |Request for telling schedule by profile.|
|`CALEXT_MODIFY_CONFIGS` | {config:{}, sessionId:'`sessionId'`|Request for modifying current configs. <br> This modifying will be ignored when new configuration is set. And this request cannot add or remove or reset Calendars.|
|`CALEXT_ADD_EVENT`|{event:{}, sessionId:'`sessionId`'}|Request for adding instant event.|
|`CALEXT_REMOVE_EVENT`|{uid:'`event uid`', sessionId:'`sessionId`'}|Request for removing instant event which you've already added.<br>You should know exact event uid to remove.|


## How to use
### `'sessionId'`
MM's notification system is not for conversation between 2 modules. Thus when you receive several messages from modules, You cannot distinguish which response notification is for your previous request. So, if you send a notification with this unique `sessionId` value, `MMM-CalendarExt` will respond with this `sessionId` and `name of the sender(your module)`. You can find your right answer with these two values.

### `CURRENT_PROFILE`
`MMM-ProfileSwitcher` module could emit this notification. But any other module who can broadcast this notification can use. `MMM-CalendarExt` will change the profile and load new configuration(`useProfileConfig:1`), then redraw views.

### `CALEXT_TELL_SCHEDULE`
`MMM-CalendarExt` can tell you about events. You can specify events by the filter.
What can you do with this feature? Maybe your Chatbot or voice assistant module can tell schedules.

These default values are predefined, so you can omit some fields.
```javascript
filter: {
  profiles: [], //for all profiles
  names: [], //for all calendar names
  from: moment().format('x') // start time : now; Unix ms timestamp format
  to: moment().add(2, 'days').format('x') // end time : until 2 days later from now; Unix ms timestamp format
  count: 10 //how many events should be returned.
}

```
By example;
```javascript
var filter = {
  profiles: ['daddy', 'John'],
  names: ['excersise plan'],
  to: 1514764799000, // 2017-12-31 23:59:59 Unix ms timestamp
  count: 100
}
notification.filter = filter
notification.sessionId = '123456789'
this.sendNotification('CALEXT_TELL_SCHEDULE', notification)
```

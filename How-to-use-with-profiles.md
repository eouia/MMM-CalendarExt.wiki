# 1. Just show and hide by profile
```javascript
{
  module: 'MMM-CalendarExt',
  position: "top_left",
  classes: 'daddy John',
  ...
},
```
You can use `classes` field for just showing and hiding this module. But I recommend this module to be enabled in all profiles.

# 2. Profile specific calendar
```javascript
config: {
  calendars: [
    {
      name: "Jane's piano lesson",
      profiles: ['Jane'],
      ...
    },
    {
      name: "for adults",
      profiles: ['daddy', 'mom'],
      ...
    },
    {
      name: "Family affair",
      profiles: [],
      ...
    },
  ...
  ],
...
},
```
Let's look this example. 
`"for adults"` calendar is shared with `'daddy'` and `'mom'`. `"Family affair"` calendar is shared with all profile.
- If `CURRENT_PROFILE` is `Jane`, `"Jane's piano lesson"` and `"Family affair"` events will be shown.
- If `CURRENT_PROFILE` is `daddy`, `"for adults"` and `"Family affair"` events will be shown.
- If `CURRENT_PROFILE` is `John`, only `"Family affair"` events will be shown.

With `system.showEmptyView:0`, You can hide unnecessary views of the profile.  
```javascript
config: {
  system: {
    showEmptyView:0
  }
  calendars: [
    {
      name: "only for my family",
      profiles: ['daddy','mom','Jane','John'],
      ...
    }
  ],
...
},
```
In this case, if `CURRENT_PROFILE` is `GUEST`, he cannot see any event even empty view frame. Because all calendars are not dedicated to him, and `system.showEmptyView` is set by `0`.


# 3. use `profileConfig`
I don't recommend this feature. As all know, writing valid configuration is very irritating. Using `profileConfig` may increase the possibility of misconfiguration. And it can cause unintended recursive or self-referenced configuration issue. (`profileConfig` in `profileConfig` in `profileConfig`...)
And changing Configuration will initialize all current setting. Especially you cannot take advantage of `shared calendar` features.
The only possible advantage of using this feature is **changing view position** by simple `CURRENT_PROFILE` notification. But you can do this `runtime configuration modifying` without `profileConfig`.

But the choice is yours, go ahead.
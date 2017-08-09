This module supports `MMM-ProfileSwitcher` or any other module which can send notification `CHANGED_PROFILE` of `MMM-ProfileSwitcher`. `MMM-CalendarExt` will change profile when `CHANGED_PROFILE` notification is received.

Usages are various.

## Without `profileConfigs` (when `system.useProfileConfig:0` and `profileConfigs` not defined)
Even without profileConfigs, you can use features of profile.


### 1. Just showing and hiding by profile (with `MMM-ProfileSwitcher`)
```javascript
{
  module: 'MMM-CalendarExt',
  position: "top_left",
  classes: 'daddy John',
  ...
},
```
You can use `classes` field for just showing and hiding this module. In above example, this module will be shown when the profile is `daddy` or `John`. 
However, I recommend this module to be enabled in all profiles.
> When the profile is changed, there might be some time gap before showing and hiding. Calendar redrawing needs small time so it could cause that gap.

### 2. Events by profile
You can dedicate some calendar to specific profile.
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
...
```
In this case, if `CURRENT_PROFILE` is `GUEST`, he cannot see any event even empty view frame. Because all calendars are not dedicated to him, and `system.showEmptyView` is set by `0`.


### 3. `system.startProfile`
```javascript
config : {
  system: {
    startProfile: 'daddy'

```
You can set the first profile after starting with this `startProfile` value. If you want to show every calendars at start, just leave this `startProfile` to `""`.



## Use `profileConfigs`
**WARNING: This is experimental. I have not tested this feature fully enough.**

I don't recommend this feature. As you know, writing valid configuration is very irritating. 

Using multi configurations may increase the possibility of misconfiguration. And it can cause unintended recursive or self-referenced configuration issue. (`profileConfigs` in `profileConfigs` in `profileConfigs`... I have already prevented that possibility, but who knows...)

And changing Configuration will initialize all current setting. Especially you cannot take advantage of `shared calendar` features.

The only possible advantage of using this feature is **changing view position** by simple `CHANGED_PROFILE` notification. But you can do this `runtime configuration modifying` without `profileConfigs`.

But the choice is yours, go ahead with luck!
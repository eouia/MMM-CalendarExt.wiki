You can manipulate many points of looks.

## system.showEmptyView
![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/replaced.png?raw=true)
![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/showEmptyView1.png?raw=true)
![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/showEmptyView0.png)
`system.showEmptyView:0` makes empty `current` view hiding.

## view.direction
[[ScreenCapture]]
4 directions by `view.direction:` `row`, `row-reverse`, `column`, `column-reverse`

## view.limit && view.overflow*
![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/no_overflow_no_limit.png)
No limit, No Overflowrolling

![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/no_overflow_limit.png)
`view.limit:4`

![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/no_rolling_height.png)
`view.limit:0`, `view.overflowRolling:0`, `view.overflowHeight:400`

![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/rolling.png)
`view.limit:0`, `view.overflowRolling:1`, `view.overflowHeight:400`

# Looks for event

## default calendar looks without decoration
```javascript
calendar: [
  {
    name: 'mlb mariners',
    url: "http://mlb.am/tix/mariners_schedule_full",
  },
]
```
![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/default.png)

## set Style and symbol
```javascript
calendar: [
  {
    name: 'mlb mariners',
    styleName:"style15",
    symbol:"baseball@em",
    url: "http://mlb.am/tix/mariners_schedule_full",
  },
]
```
![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/styled.png)

20 of predefined styles(`style1` ~ `style20`) are supported. Of course you can create your own styles in `.css` files.
![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/styles_daily.png)
![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/styles_month.png)

4 types of symbols are supported.
- `@fa` - font-awsome (http://fontawesome.io/icons/)  e.g)`flag` or `flag@fa`
- `@md` - Material design icons (https://materialdesignicons.com/) e.g) `cake@md`
- `@fi` - flag-icon-css (http://flag-icon-css.lip.is/) e.g) `de@fi`
- `@em` - emoji-css (https://afeld.github.io/emoji-css/) e.g) `--1@em`



## .classPattern 
```javascript
calendar: [
  {
    name: 'mlb mariners',
    classPattern: [["/Mariners$/g", "style18"], ["/^Seattle/g", "style17"]],
    symbol:"baseball@em",
    url: "http://mlb.am/tix/mariners_schedule_full",
  },
]
```
![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/classPattern.png)
For Home and Away games, `classPattern` is used.

Or you can try this for Home games.
```javascript
classPattern: [["Safeco Field", "style3"]],
classPatternWhere: ["location"],
```

Of course, You can use `classPattern` and `classPatternWhere` in `views` configuration. But in this case, calendar-specific is better.





`pattern` could be `String` or `RegExp` or `RegExp-String`. So, All of these are available. eg) `/abc/gi`, `"/abc/gi"`, `"abc"`

You should write an array of pairs(array) of `SearchingPattern` and `style class name` for using this feature. See the example code above.  

## .ellipsis 
```javascript
calendar: [
  {
    name: 'mlb mariners',
    ellipsis: 18,
    symbol:"baseball@em",
    url: "http://mlb.am/tix/mariners_schedule_full",
  },
]
```
![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/ellipsis_18.png)
The title of events is too long, so I set `ellipsis`, but not pretty. `ellipsis` is used for truncating title by absolute length.

## .oneLineEvent
```javascript
calendar: [
  {
    name: 'mlb mariners',
    oneLineEvent: 1,
    symbol:"baseball@em",
    url: "http://mlb.am/tix/mariners_schedule_full",
  },
]
```
![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/onelineevent.png)
It's better, but it has lost some meanings.

## .replaceTitle
```javascript
calendar: [
  {
    name: 'mlb mariners',
    replaceTitle:[[" vs", " VS"], ["/([A-Z])([a-z]+ ?)/g", "$1"], ["VS.", " vs."]],
    symbol:"baseball@em",
    url: "http://mlb.am/tix/mariners_schedule_full",
  },
]
```
![](https://github.com/eouia/MMM-CalendarExt/blob/master/screencaptures/replaced.png)
Okay, it's perfect... Wait, MLB abbreviation is not that!

```javascript
replaceTitle:[
  ["Seattle Mariners", "SEA"],
  ["Arizona Diamondbacks", "ARI"],
  ["Atlanta Braves", "ATL"],
  ["Baltimore Orioles", "BAL"],
  ["Boston Red Sox - BOS"],
  ["Chicago Cubs", "CHC"],
  ...
```
Wow, It looks some ridiculous, but it works well!
You can manipulate many points of looks.

## system.showEmptyView
[[ScreenCapture]]
> `system.showEmptyView:0` makes `current` view hiding.

## view.direction
[[ScreenCapture]]
> 4 directions by `view.direction:` `row`, `row-reverse`, `column`, `column-reverse`

## view.limit && view.overflow*
[[ScreenCapture]]
> No limit, No Overflowrolling

[[SC]]
> `view.limit` is set. (`view.limit:1`)

[[SC]]
> `view.limit` is not set. `view.overflowHeight` is set, but not rolling (`view.limit:0`, `view.overflowRolling:0`, `view.overflowHeight:400`)

[[SC]]
> `view.limit` is not set. overflowed events are rolling (`view.limit:0`, `view.overflowRolling:1`, `view.overflowHeight:400`)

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
20 of predefined styles(`style1` ~ `style20`) are supported. Of course you can create your own styles in `.css` files.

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
For Home and Away games, `classPattern` is used. `pattern` could be `Text` or `RegExp`. So, All of these are available. eg) `/abc/gi`, `"/abc/gi"`, `"abc"` 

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
The title of events are too long, so I set `ellipsis`, but not pretty. `ellipsis` is truncating title by absolute length 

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
It's better, but it lost some meanings.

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
Okay, it's perfect now.
You can manipulate many points of looks.

## showEmptyView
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


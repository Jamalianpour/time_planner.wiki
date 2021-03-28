### Style:

You can customize the style of time planner with `TimePlannerStyle`:

``` dart
style: TimePlannerStyle(
  backgroundColor: Colors.blueGrey[700],
  cellHeight: 60,
  cellWidth: 60,
  dividerColor: Colors.white,
  showScrollBar: true,
),
```

* _backgroundColor_: Main background color of time planner
* _cellHeight_: Size of every hour, default value for height is 80
* _cellWidth_: Size of every day, default value for width is 90
* _dividerColor_: Colors of main dividers (under the title and next to hours)
* _showScrollBar_: Show horizontal and vertical `scrollBar` on time planner, defaults is false.
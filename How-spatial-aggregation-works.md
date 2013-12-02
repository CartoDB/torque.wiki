When Torque library render points it does not render exactly the same points you have in the database, it aggregates the points in clusters in order to speedup rendering and data transfer.

So imagine you have this cartocss

```css
Map {
-torque-aggregation-function:"count(cartodb_id)";
-torque-resolution: 2;
}
```

This means that for the current zoom torque will fetch points in clusters of 2x2 pixels. Every cluster has a value, that value is calculated using ``-torque-aggregation-function``, so in this case the value will be the number of points inside that cluster. That value can be accessed from CartoCSS using the variable ``value``.

Every cluster is renderer as a point.

Given that you can do:

```
#layer {
[value > 1] { marker-fill: #000; }
[value > 4] { marker-fill: #400; }
[value > 16] { marker-fill: #800; }
[value > 32] { marker-fill: #F00; }
}
```

and this would render the point with different color depending on the number of points inside it.

## Can I use strings with torque?

In general you can **not** do:
```css
[column = 'mytext'] { marker-fill: red; }
```

Because of two things:
  - cluster does not contain values for all the columns, you can only use ``value`` variable
  - you would need to use an aggregation function for strings





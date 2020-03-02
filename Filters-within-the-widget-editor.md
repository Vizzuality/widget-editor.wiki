Filters are independent of the `Adapters` and the adapter needs to handle how to save these filters within its API. 

There are a few different types of filters, each of the filters have: 

1. `indicator` what type of field are we filtering on
2. `values` can be a type of Array, Int, String
4. `type` type of filter.
5. `min`, `max` (Int) optional. 
6. `notNull` (Boolean) optional. indicates if the value can be null 

## Value Filter

Filters columns by value eq: `WHERE X = Y`

```
{
  indicator: String,
  values: Int
  type: 'value',
  notNull: Boolean,
  max: Int
  min: Int
}
```

## Range Filter

Filters columns by range eq: `WHERE X >= Y OR X <= Y`

```
{
  indicator: String,
  values: [Int, Int]
  type: 'range',
  notNull: Boolean,
  max: Int
  min: Int
}
```

## Values Filter

Filters by columns/values eq: `SELECT col1,col2 FROM X`

```
{
  indicator: String,
  values: [String]
  type: 'values',
  notNull: Boolean,
  max: Int
  min: Int
}
```

These Filters are stored in a new redux node called `filters` with its own independent `actions` and `reducers`. It's up to the `Adapter` to grab and serialize these filters when performing a query. 


### Redux Node structure (initial state)

```
filters: {
  loading: Boolean,
  list: [Filters]
}
```

### Actions

```
'WidgetEditor/FILTERS/setLoading'
'WidgetEditor/FILTERS/setFilters'
```


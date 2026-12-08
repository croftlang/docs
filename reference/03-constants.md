# Constants

A constant is a named value fixed at compile time. Give a number or a string a name once, and every use of it says what it means.

## Declaring constants

Constant names are in UPPER_SNAKE_CASE.

```croft
const MAX_LATITUDE: Int = 90
const MAX_LONGITUDE: Int = 180
const MAX_CONTAINERS: Int = 16
const LINE_NAME: String = "North Sea Line"
```

## Using constants

A constant can be used anywhere an expression can. That includes the arguments of a [constraint](09-constraints.md):

```croft
value Position {
    latitude: Int where Range(-MAX_LATITUDE, MAX_LATITUDE)
    longitude: Int where Range(-MAX_LONGITUDE, MAX_LONGITUDE)
}
```

A static class that contains tools for working with generic dictionaries.

***

### GetKeyByValue

`public static T1 GetKeyByValue<T1, T2>(this Dictionary<T1, T2> dict, T2 value)`

Returns the first key in `dict` that has the same value as `value`.
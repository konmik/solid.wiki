### Table of contents

[Stream construction](#stream-construction)

[Basic operations](#basic-operations)

[Control operations](#control-operations)

[Advanced operations](#advanced-operations)

[Utility operations](#utility-operations)

[Side effects](#side-effects)

[Collectors](#collectors)

[Primitive array operations](#primitive-array-operations)

### Stream construction

##### An empty stream

`Stream.of()` 

``` java
assertIterableEquals(emptyList(),
    Stream.of());
```

##### A stream of one value

`Stream.of(value)`

``` java
assertIterableEquals(singletonList(1),
    Stream.of(1));
```

##### A stream of given values

`Stream.of(values)`

``` java
assertIterableEquals(asList(1, 2, 3),
    Stream.of(1, 2, 3));
```
##### A stream of array values

`Stream.stream(array)`

``` java
assertIterableEquals(asList(1, 2, 3),
    Stream.stream(new Integer[]{1, 2, 3}));
```

##### A stream of iterable values

`Stream.stream(iterable)`

``` java
assertIterableEquals(asList(1, 2, 3),
    Stream.stream(asList(1, 2, 3)));
```

### Basic operations

###### Return only the first value (as `Optional`)

`Stream.first()`

``` java
assertEquals((Integer) 1,
    Stream.of(1, 2, 3)
        .first()
        .get());
```

##### Return only the last one value (as `Optional`)

`Stream.last()`

``` java
assertEquals((Integer) 3,
    Stream.of(1, 2, 3)
        .last()
        .get());
```

##### Skip all items that do not satisfy a given condition

`Stream.filter(condition)`

``` java
assertIterableEquals(asList(1, 2),
    Stream.of(1, 2, 3)
        .filter(it -> it < 3));
```

##### Transform each item

`Stream.map(transforming function)`

``` java
assertIterableEquals(asList("1", "2", "3"),
    Stream.of(1, 2, 3)
        .map(it -> it.toString()));
```

### Control operations

##### Add an item to the end

`Stream.merge(item)`

``` java
assertIterableEquals(asList(1, 2, 3),
    Stream.of(1, 2)
        .merge(3));
```
##### Add a stream to the end

`Stream.merge(stream)`

``` java
assertIterableEquals(asList(1, 2, 3),
    Stream.of(1)
        .merge(Stream.of(2, 3)));
```

##### Remove an item

`Stream.separate(item)`

``` java
assertIterableEquals(asList(1, 2, 3),
    Stream.of(1, 2, 3, 4)
        .separate(4));
```

##### Remove all items of a given stream

`Stream.separate(stream)`

``` java
assertIterableEquals(asList(1, 2, 3),
    Stream.of(1, 2, 3, 4, 5)
        .separate(Stream.of(4, 5)));
```

##### takes only the first x items

`Stream.take(amount)`

``` java
assertIterableEquals(asList(1, 2, 3),
    Stream.of(1, 2, 3, 4)
        .take(3));
```

##### Skip first x items

`Stream.skip(x)`

``` java
assertIterableEquals(asList(1, 2, 3),
    Stream.of(-1, 0, 1, 2, 3)
        .skip(2));
```

##### Skip duplicate items

`Stream.distinct()`

``` java
assertIterableEquals(asList(1, 2, 3),
    Stream.of(1, 1, 2, 3, 3)
        .distinct());
```

##### Reverse items order

`Stream.reverse()`

``` java
assertIterableEquals(asList(1, 2, 3),
    Stream.of(3, 2, 1)
        .reverse());
```

##### Sort items

`Stream.sort(comparator)`

``` java
assertIterableEquals(asList(1, 2, 3),
    Stream.of(2, 1, 3)
        .sort(Integer::compareTo));
```

### Advanced operations

##### Accumulate values using an accumulating function

`Stream.reduce(accumulator)`

``` java
assertEquals((Integer) 6,
    Stream.of(1, 2, 3)
        .reduce((x, y) -> x + y)
        .get());
```

##### Accumulate values using an initial value and an accumulating function

`Stream.reduce(initial value, accumulator)`

``` java
assertEquals((Integer) 16,
    Stream.of(1, 2, 3)
        .reduce(10, (x, y) -> x + y));
```

##### Replace each item with set of items

`Stream.flatMap(stream generator)`

``` java
assertIterableEquals(asList(100, 1, 200, 2, 300, 3),
    Stream.of(1, 2, 3)
        .flatMap(it -> Stream.of(it * 100, it)));
```

##### Group items using a group selector

`Stream.groupBy(group selector)`

``` java
assertGroupedEquals(asList(new Grouped<>(0, Stream.of(1, 3)), new Grouped<>(10, Stream.of(12, 13))),
    Stream.of(1, 12, 3, 13)
        .groupBy(value -> value - value % 10));
```

##### Group items using a group and a value selectors

`Stream.groupBy(group selector, value selector)`

``` java
assertGroupedEquals(asList(new Grouped<>(0, Stream.of(1, 3)), new Grouped<>(10, Stream.of(2, 3))),
    Stream.of(1, 12, 3, 13)
        .groupBy(value -> value - value % 10, value -> value % 10));
```

### Utility operations

##### Index each value

`Stream.index()`

``` java
assertIterableEquals(asList(new Indexed<>(0, "1"), new Indexed<>(1, "2"), new Indexed<>(2, "3")),
    Stream.of("1", "2", "3")
        .index());
```

### Side effects


##### Feed items into a consuming function

`Stream.forEach(consumer)`

``` java
ArrayList<Integer> out = new ArrayList<>();

Stream.of(1, 2, 3)
    .forEach(it -> out.add(it));

assertIterableEquals(asList(1, 2, 3), out);
```

##### Feed items to a consuming function during lazy evaluation

`Stream.onNext(consumer)`

``` java
ArrayList<Integer> out2 = new ArrayList<>();

Stream.of(1, 2, 3, 4, 5)
    .onNext(it -> out2.add(it))
    .take(3)
    .last();

assertIterableEquals(asList(1, 2, 3), out2);
```

### Collectors

##### Transform stream into another data structure using a custom collection function

`Stream.collect(collector)`

``` java
assertEquals(asList(1, 2, 3),
    Stream.of(1, 2, 3).collect(it -> {
        ArrayList<Integer> list = new ArrayList<>();
        for (int i : it)
            list.add(i);
        return list;
    }));
```

##### Collect stream into List

`toList()`

``` java
assertEquals(asList(1, 2, 3),
    Stream.of(1, 2, 3)
        .collect(toList()));
```

##### Collect into ArrayList

`toArrayList()`

``` java
assertEquals(asList(1, 2, 3),
    Stream.of(1, 2, 3)
        .collect(toArrayList()));
```

##### Join strings

`toJoinedString()`

``` java
assertEquals("123",
    Stream.of("1", "2", "3")
        .collect(toJoinedString()));
```

##### Join strings with a given delimiter

`toJoinedString(delimiter)`

``` java
assertEquals("1, 2, 3",
    Stream.of("1", "2", "3")
        .collect(toJoinedString(", ")));
```

### Primitive array operations


##### Boxe primitive array items

`Primitives.box(primitive array)`

``` java
assertIterableEquals(asList(1, 2, 3),
    Primitives.box(new int[]{1, 2, 3}));

assertIterableEquals(asList(1L, 2L, 3L),
    Primitives.box(new long[]{1, 2, 3}));

assertIterableEquals(asList(1f, 2f, 3f),
    Primitives.box(new float[]{1, 2, 3}));

assertIterableEquals(asList(new Byte[]{1, 2, 3}),
    Primitives.box(new byte[]{1, 2, 3}));

assertIterableEquals(asList(1., 2., 3.),
    Primitives.box(new double[]{1, 2, 3}));
```

##### Unbox a primitive array

`ToArrays.toInts()`, `toLongs()`, `toFloats()`, `toBytes()`, `toDoubles()`

``` java
assertArrayEquals(new int[]{1, 2, 3},
    Stream.of(1, 2, 3)
        .collect(toInts()));

assertArrayEquals(new long[]{1L, 2L, 3L},
    Stream.of(1L, 2L, 3L)
        .collect(toLongs()));

assertArrayEquals(new float[]{1, 2, 3},
    Stream.of(1f, 2f, 3f)
        .collect(toFloats()),
    0);

assertArrayEquals(new byte[]{1, 2, 3},
    Stream.of(new Byte[]{1, 2, 3})
        .collect(toBytes()));

assertArrayEquals(new double[]{1, 2, 3},
    Stream.of(1., 2., 3.)
        .collect(toDoubles()),
    0);
```
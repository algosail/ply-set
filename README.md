# @plylang/set

Persistent ordered set backed by Map, with set algebra (union, intersection, difference, subset, disjoint) and O(log n) extrema.

### Types

#### `.newtype Set a = ( Map a Unit ) ;`

A persistent ordered set backed by Map.

### Instances

- `Ord a => Semigroup ( Set a )`
- `Ord a => Monoid ( Set a )`
- `Setoid a => Setoid ( Set a )`
- `Ord a => Ord ( Set a )`
- `Show a => Show ( Set a )`
- `Foldable Set`

### Words

#### `.def mapSet ( Ord b => ( Set a ) ( a -- b ) -- ( Set b ) ) ;`

Maps each element and rebuilds an ordered set.

```ply
< 1 2 3 > fromFoldable [ inc ] mapSet toArray  ' => < 2 3 4 >
```

#### `.def mapMaybeSet ( Ord b => ( Set a ) ( a -- ( Maybe b ) ) -- ( Set b ) ) ;`

Maps each element to a Maybe and collects all Just values into a set.

```ply
< 1 2 3 > fromFoldable [ dup 1 gt [ 10 add Just ] [ drop Nothing ] if ] mapMaybeSet toArray  ' => < 12 13 >
```

#### `.def filterSet ( Ord a => ( Set a ) ( a -- Bool ) -- ( Set a ) ) ;`

Keeps only elements matching the predicate.

```ply
< 1 2 3 4 > fromFoldable [ 2 gt ] filterSet toArray  ' => < 3 4 >
```

#### `.def partitionSet ( Ord a => ( Set a ) ( a -- Bool ) -- ( Set a ) ( Set a ) ) ;`

Splits the set into elements matching the predicate (lower) and the rest (upper).

#### `.def emptySet ( -- ( Set a ) ) ;`

An empty set.

```ply
emptySet isEmpty  ' => true
```

#### `.def singleton ( a -- ( Set a ) ) ;`

A set containing a single element.

```ply
42 singleton toArray  ' => < 42 >
```

#### `.def isEmpty ( ( Set a ) -- Bool ) ;`

True when the set contains no elements.

```ply
1 singleton isEmpty  ' => false
```

#### `.def member ( Ord a => ( Set a ) a -- Bool ) ;`

True when the element belongs to the set.

```ply
< 1 2 3 > fromFoldable 2 member  ' => true
< 1 2 3 > fromFoldable 9 member  ' => false
```

#### `.def findMin ( ( Set a ) -- ( Maybe a ) ) ;`

Returns the smallest element in O(log n) time.

```ply
< 5 2 8 1 3 > fromFoldable findMin  ' => 1 Just
```

#### `.def findMax ( ( Set a ) -- ( Maybe a ) ) ;`

Returns the largest element in O(log n) time.

```ply
< 5 2 8 1 3 > fromFoldable findMax  ' => 8 Just
```

#### `.def insert ( Ord a => ( Set a ) a -- ( Set a ) ) ;`

Adds an element to the set.

```ply
emptySet 2 insert 1 insert toArray  ' => < 1 2 >
```

#### `.def delete ( Ord a => ( Set a ) a -- ( Set a ) ) ;`

Removes an element from the set if present.

```ply
< 1 2 3 > fromFoldable 2 delete toArray  ' => < 1 3 >
```

#### `.def union ( Ord a => ( Set a ) ( Set a ) -- ( Set a ) ) ;`

Elements present in either set.

```ply
< 1 2 > fromFoldable < 2 3 4 > fromFoldable union toArray  ' => < 1 2 3 4 >
```

#### `.def unions ( Ord a, Foldable f => ( f ( Set a ) ) -- ( Set a ) ) ;`

Union of all sets in a Foldable.

```ply
< < 1 2 > fromFoldable < 2 3 4 > fromFoldable < 4 5 > fromFoldable > unions toArray  ' => < 1 2 3 4 5 >
```

#### `.def intersection ( Ord a => ( Set a ) ( Set a ) -- ( Set a ) ) ;`

Elements present in both sets.

```ply
< 1 2 3 > fromFoldable < 2 3 4 > fromFoldable intersection toArray  ' => < 2 3 >
```

#### `.def difference ( Ord a => ( Set a ) ( Set a ) -- ( Set a ) ) ;`

Elements in the lower set that are not in the upper set.

```ply
< 1 2 3 > fromFoldable < 2 3 4 > fromFoldable difference toArray  ' => < 1 >
```

#### `.def subset ( Ord a => ( Set a ) ( Set a ) -- Bool ) ;`

True when every element of the lower set belongs to the upper set.

```ply
< 1 3 > fromFoldable < 1 2 3 > fromFoldable subset  ' => true
< 1 4 > fromFoldable < 1 2 3 > fromFoldable subset  ' => false
```

#### `.def properSubset ( Ord a => ( Set a ) ( Set a ) -- Bool ) ;`

True when the lower set is a strict subset of the upper set.

```ply
< 1 3 > fromFoldable < 1 2 3 > fromFoldable properSubset  ' => true
```

#### `.def disjoint ( Ord a => ( Set a ) ( Set a ) -- Bool ) ;`

True when the two sets share no elements.

```ply
< 1 2 > fromFoldable < 3 4 > fromFoldable disjoint  ' => true
```

#### `.def toArray ( ( Set a ) -- ( Array a ) ) ;`

All elements in ascending order.

#### `.def fromFoldable ( Ord a, Foldable f => ( f a ) -- ( Set a ) ) ;`

Builds a set from any Foldable collection.

```ply
< 3 1 2 1 3 > fromFoldable toArray  ' => < 1 2 3 >
```


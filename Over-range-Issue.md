# Overview

People usually follow the template below when using Java ```Iterable```
```java
Iterator iter = xxx.iterator();
while (iter.hasNext()) {
    doSomething(iter.next());
}
```
or its equivalent for-each syntax
```java
for (T item : xxx) {
    doSomething(item);
}
```
Even there is no any official restriction about how to implement the ```Iterator``` interface, the stereotypes above imply the following facts.

- the ```hasNext()``` method is idempotent, which means continuously invoking ```hasNext()``` multiple times always get same result and has no side effect.
- the ```next()``` method usually has side effects.

Things get complicated when directly translating our "co-routine" to Iterator, consider the following example
```java
Iterable<Integer> foo() {
    for (int i = 0; i < 5; ++i) {
        yield(i);
    }
    return null;
}
```

The expecting equivalent ```Iterator``` should like this
```java
class MyIterator<Integer> implements Iterator {
    private int i;

    public boolean hasNext() {
        return i < 5;
    }

    public Integer next() {
        return i++;
    }
}
```

The ```Iterator``` above is totally handwritten, so we can put proper logic in the ```hasNext()``` method to generate expecting results, which is ```[0, 1, 2, 3, 4]```

However, when dealing with the co-routine, the only thing we can test in the ```hasNext()``` is  ***does the control flow reach the end?***
Here comes the problem, imaging the co-routine example, when the value 4 is yielded, the control flow suspended, next time the ```hasNext()``` is called, it check the control flow and found it is not end yet, so the client gets a ```true``` value and call ```next()``` method again, where ```i``` becomes 5 and leave the for loop, next time the ```hasNext()``` will know the routine is ended and return ```false```, however, since the ```next()``` method is already been called, there must be something to return, that is why the co-routine example generate the values ```[0, 1, 2, 3, 4, null]``` instead, the extra ```null``` generated in the end is what we called the ***over range issue***.

# Solution
You may think there is some perfect solution to avoid this issue, sadly
> A co routine is like a box of chocolates. You never know what you're gonna get.

But we do have some workarounds to solve it to some extent, as you can guess, **none of them are perfect**

The workarounds are listed as member of the [OverRangePolicy](https://github.com/GuuJiang/Jacob/blob/master/jacob-core/src/main/java/com/guujiang/jacob/annotation/OverRangePolicy.java) enum, which you can specify in the ```GeneratorMethod``` annotation to indicate which one you want.

## ReturnNull

This is the default policy, a extra ```null``` is generated in the end, which clients can determine is it a expecting value or not like below
```java
// with the ReturnNull policy, clients must deal with the extra null manually.
// you must use Integer here instead of int to avoid the NullPointException when unboxing the sentinel. 
for (Integer i : someCoRoutineMethod()) {
    if (i != null) {
        // do the normal logic
    }
}
```

## ThrowException

A NoSuchElementException is thrown in the end, this is useful when ```null``` is in the set of expecting values
```java
// with the ThrowException, clients must catch the NoSuchElementException and ignore it.
try {
    for (int i : someCoRoutineMethod()) {
        // do the normal logic
    }
} catch (NoSuchElementException e) {
    // ignore the exception
}
```

## PreFetch

This may be people's favorite option, but it should be used carefully, only if clients always use the ```Iterator``` in the ```while``` loop or the ```for-each``` syntax, in that case no other guard mechanism is need.
```java
// with the PreFetch policy, does not need additional check
for (int i : someCoRoutineMethod()) {
    // do the normal logic
}
```
The black magic behind this is to move the co-routine to the ```hasNext()``` method instead of the ```next()``` method, that means it breaks the law we mentioned in the first paragraph.
- the ```hasNext()``` method is no longer idempotent, each time ```hasNext()``` is called will cause the co-routine move one step forward.
- the ```next()``` method now has no side effect, it always return the value cached in last ```hasNext()``` method.

So if clients directly call ```hasNext()``` and ```next()``` separately and not in the ```while``` loop form, the behavior is not like expected.  
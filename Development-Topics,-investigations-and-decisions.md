# Developement Topics, Investigations and Decisions

### Should the `iTData` data class inherit from `dict` (builtin) or from `collections.UserDict`?

The `collections.UserDict` provides an dictionary interface to create own dictionary classes. the advantage using the user `dict` is that just by defining the `__setitem__()` method the `__init__()` and `update()` methods considers the `__setitem__` functionality automatically.

If using the builtin `dict` as a superclass we must create the matching `__init__()` and `update()` methods.

The following performance test shows that the builtin `dict` is 2x faster as `UserDict`:

```
import timeit

def empty_not():
    mydict={1:1}
    return not mydict

def empty_bool():
    mydict={1:1}
    return bool(mydict)

def empty_len():
    mydict={1:1}
    return len(mydict)==0

def non_empty_not():
    mydict={1:1}
    return not mydict

def non_empty_bool():
    mydict={1:1}
    return bool(mydict)

def non_empty_len():
    mydict={1:1}
    return len(mydict)==0

repeat=1000000
print(timeit.timeit(empty_not, number=repeat))
print(timeit.timeit(empty_bool, number=repeat))
print(timeit.timeit(empty_len, number=repeat))
print(timeit.timeit(non_empty_not, number=repeat))
print(timeit.timeit(non_empty_bool, number=repeat))
print(timeit.timeit(non_empty_len, number=repeat))
```
Result:
```
0.1033028
0.1394914
0.1845557
0.10374059999999996
0.137725
0.12716249999999996
```

### Check the best implementation for `is_empty()` method of the `iTData` data class

```
import timeit

def empty_not():
    mydict={1:1}
    return not mydict

def empty_bool():
    mydict={1:1}
    return bool(mydict)

def empty_len():
    mydict={1:1}
    return len(mydict)==0

def non_empty_not():
    mydict={1:1}
    return not mydict

def non_empty_bool():
    mydict={1:1}
    return bool(mydict)

def non_empty_len():
    mydict={1:1}
    return len(mydict)==0

repeat=1000000
print(timeit.timeit(empty_not, number=repeat))
print(timeit.timeit(empty_bool, number=repeat))
print(timeit.timeit(empty_len, number=repeat))
print(timeit.timeit(non_empty_not, number=repeat)) 
print(timeit.timeit(non_empty_bool, number=repeat))
print(timeit.timeit(non_empty_len, number=repeat))
```
The result is:
```
0.1033028
0.1394914
0.1845557
0.10374059999999996
0.137725
0.12716249999999996
```
We will go for the `return not self` solution.

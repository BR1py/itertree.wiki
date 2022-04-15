# Developement Topics, Investigations and Decisions

## class iData related Investigations and Decisions 
 
### Should the `iTData` data class inherit from `dict` (builtin) or from `collections.UserDict`?

The `collections.UserDict` provides an dictionary interface to create own dictionary classes. the advantage using the user `dict` is that just by defining the `__setitem__()` method the `__init__()` and `update()` methods considers the `__setitem__` functionality automatically.

If using the builtin `dict` as a superclass we must create the matching `__init__()` and `update()` methods.

The following performance test shows that the builtin `dict` is 2x faster as `UserDict`:

```
from collections import UserDict
import timeit

class A_USERDICT(UserDict):
    pass

class B_DICT(dict):
    pass

def userdict():
    a=A_USERDICT([(i,i) for i in range(10000)])
    a.update([(i,i) for i in range(10000,20000)])
    [a.__setitem__(i,i) for i in range(20000, 30000)]

def realdict():
    a = B_DICT([(i,i) for i in range(10000)])
    a.update([(i,i) for i in range(10000,20000)])
    [a.__setitem__(i,i) for i in range(20000, 30000)]

repeat=100
print(timeit.timeit(userdict, number=repeat))
print(timeit.timeit(realdict, number=repeat))
```
Result:
```
0.6663411
0.3783795
```
Checking our usecase (more overloaded methods) the difference is same:
```
from collections import UserDict,deque
import timeit
import itertools
from functools import partial
from itertree.itree_data import iTDataModel

class iTDataValueError(Exception):
    pass
class iTDataTypeError(Exception):
    pass

class iTData1(dict):

    def __init__(self,seq=None,**kwargs):
        try:
            super().__init__(seq,**kwargs)
        except :
            super().__init__(((None, seq),)) # not sure if we must consider **kwargs too


    def __setitem__(self,key,value):
        try:
            item = super().__getitem__(key)
            item._value = item.validator(value)
        except (KeyError, AttributeError):
            super().__setitem__(key, value)

    def update(self, E=None, **F):
        """
        function update of multiple items
        if one item is invalid the whole update will be skipped and an iDataValueError exception will thrown!

        Parameters taken from builtin dict:

        Update D from dict/iterable E and F.
        If E is present and has a .keys() method, then does:
        If E is present and lacks a .keys() method, then does:
        In either case, this is followed by:

        :except: raises iDataValueError exception if a value in the given object is not matching to the data-model.
                 The iData object will not be updated in this case.

        :param E:
                  * with .keys() method: for k in E: D[k] = E[k]
                  * without .keys() method: for k, v in E: D[k] = v

        :param **F: we run: for k in F:  D[k] = F[k]

        :return: None
        """

        if hasattr(E, 'keys'):
            # we cannot keep an pure iterator here because we have to consume twice!
            items = deque(itertools.chain(E.items(), F.items()),2)
        else:
            # we cannot keep an pure iterator here because we have to consume twice!
            items = deque(itertools.chain(E, F.items()),2)
        # check if we have just valid items will raise an exception if not matching!
        [k for k, v in items if k in self and hasattr(self[k],'validator') and self[k].validator(v)]
        # run update (we cannot use the iterator it is already consumed!
        super().update(items)

class iTData2(UserDict):

    def __init__(self,seq=None,**kwargs):
        try:
            super().__init__(seq,**kwargs)
        except :
            super().__init__(((None, seq),)) # not sure if we must consider **kwargs too

    def __setitem__(self,key,value):
        try:
            item = super().__getitem__(key)
            item._value = item.validator(value)
        except (KeyError, AttributeError):
            super().__setitem__(key, value)

    def update(self, E=None, **F):
        """
        function update of multiple items
        if one item is invalid the whole update will be skipped and an iDataValueError exception will thrown!

        Parameters taken from builtin dict:

        Update D from dict/iterable E and F.
        If E is present and has a .keys() method, then does:
        If E is present and lacks a .keys() method, then does:
        In either case, this is followed by:

        :except: raises iDataValueError exception if a value in the given object is not matching to the data-model.
                 The iData object will not be updated in this case.

        :param E:
                  * with .keys() method: for k in E: D[k] = E[k]
                  * without .keys() method: for k, v in E: D[k] = v

        :param **F: we run: for k in F:  D[k] = F[k]

        :return: None
        """

        if hasattr(E, 'keys'):
            # we cannot keep an pure iterator here because we have to consume twice!
            items = deque(itertools.chain(E.items(), F.items()),2)
        else:
            # we cannot keep an pure iterator here because we have to consume twice!
            items = deque(itertools.chain(E, F.items()),2)
        # check if we have just valid items will raise an exception if not matching!
        [k for k, v in items if k in self and hasattr(self[k],'validator') and self[k].validator(v)]
        # run update (we cannot use the iterator it is already consumed!
        super().update(items)


class Model(iTDataModel):
    def validator(self,value):
        if type(value) is not int:
            raise iTDataValueError('Wrong type given')
        return value

    def formatter(self,value):
        return str(value)

def test(data_class,show_except=False):
    test_dict={'model_item':Model(),'normal_item':1}
    a=data_class(test_dict)
    try:
        a['model_item']='abc'
    except iTDataValueError:
        pass
    a['model_item'] = 1
    try:
        a.update({'_a':1,2:2,'model_item':'abc'})
    except Exception as e:
        pass
    else:
        raise Exception('Error not found!')
    assert len(a)==2,'LEN changed: %i'%len(a)

    a.update({'model_item': 3, 1: 1, 2: 2})
    assert len(a)==4,'LEN wrong!: %i'%len(a)

test(iTData1,True)
test(iTData2,True)

repeat=100000
f=partial(test,iTData1)
print('dict time:',timeit.timeit(f,number=repeat))
f=partial(test,iTData2)
print('UserDict time:',timeit.timeit(f,number=repeat))

```
Result:
```
dict time: 0.4913588
UserDict time: 1.3558285999999997
```

**HINT:**
`        assert len(a)==2,'LEN changed: %i'%len(a) # checks if the class is unchanged in case of the exception!`
The line is very important if `update()`  is not overloaded with a precheck the length is changed and this is not what we expect!  
 
**RESULT: We will go for a dict as superclass of the iData class** 

### Check the best implementation for `is_empty()` method of the `iTData` data class

```
import timeit

def empty_not():
    mydict={}
    return not mydict

def empty_bool():
    mydict={}
    return bool(mydict)

def empty_len():
    mydict={}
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
0.0831594
0.1305993
0.09715660000000001
0.10642479999999999
0.1802181
0.17068060000000007
```
We will go for the `return not self` solution.

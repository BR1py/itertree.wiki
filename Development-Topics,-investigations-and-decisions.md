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
Checking our use case (more overloaded methods) the difference is same.
HINT: Ensure to execute in a python version were  `dict` is ordered! (I used 3.9)
```
from collections import UserDict,deque
import timeit
import itertools
import abc
from functools import partial

__NOKEY__=('__iTree_NOKEY__',)
__NOVALUE__ = ('__iTree_NOVALUE__',)

class iTDataValueError(Exception):
    pass
class iTDataTypeError(Exception):
    pass

class iTDataModel(abc.ABC):

    __slots__ = ('_value', '_formatter_cache')

    def __init__(self, value=__NOVALUE__):
        if not value == __NOVALUE__:
            value = self.validator(value)
        self._value = value
        self._formatter_cache = None

    def is_empty(self):
        return self._value == __NOVALUE__

    def get(self):
        if self._value == __NOVALUE__:
            return None
        return self._value

    def set(self, value, _it_data_model_identifier=None):
        self._value = self.validator(value)
        self._formatter_cache = None

    value = property(get, set)

    def clear(self):
        v = self.value
        self._value = __NOVALUE__
        self._formatter_cache = None
        return v

    @abc.abstractmethod
    def validator(self, value):
        return value

    @abc.abstractmethod
    def formatter(self, value=None):
        # place specific formatting here:
        if value is None:
            if self.is_empty():
                return 'None'
            value = self._value
        return str(value)

    def __contains__(self, item):
        return self._value == item

    def __format__(self, format_spec=None):
        if self.is_empty:
            # we might create an exception here when we have numerical values!
            # must be overloaded!
            return 'None'
        if format_spec is None or format_spec == '':
            # as long as the value is not changed we cache the result for quicker reuse:
            if self._formatter_cache is None:
                # run the formatter
                self._formatter_cache = self.formatter()
            return self._formatter_cache
        else:
            return super(iTDataModel, self).__format__(format_spec)

    def __repr__(self):
        if self.is_empty():
            return 'iTDataModel()'
        return 'iTDataModel(value= %s)' % self._value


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

        if hasattr(E, 'keys'):
            items = deque(itertools.chain(E.items(), F.items()))
        else:
            items = deque(itertools.chain(E, F.items()))
        # check if we have just valid items will raise an exception if not matching!
        # precheck:
        i=0
        super_class=super(iTData1,self)
        try:
            models=deque()
            for i, (k, v) in enumerate(items):
                append=False
                try:
                    super_class.__getitem__(k).validator(v)
                    append = True
                except (KeyError,AttributeError):
                    pass
                models.append(append)
        except Exception as e:
            raise e.__class__('Input item %s raises: %s'%(str(items[i]),str(e)))
        #finally fill the data
        for (k, v), m in zip(items, models):
            if m:
                super_class.__getitem__(k).set(v)
            else:
                super_class.__setitem__(k, v)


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
        if hasattr(E, 'keys'):
            items = deque(itertools.chain(E.items(), F.items()))
        else:
            items = deque(itertools.chain(E, F.items()))
        # check if we have just valid items will raise an exception if not matching!
        # precheck:
        i=0
        super_class=super(iTData2,self)
        try:
            models=deque()
            for i, (k, v) in enumerate(items):
                append=False
                try:
                    super_class.__getitem__(k).validator(v)
                    append = True
                except (KeyError,AttributeError):
                    pass
                models.append(append)
        except Exception as e:
            raise e.__class__('Input item %s raises: %s'%(str(items[i]),str(e)))
        #finally fill the data
        for (k, v), m in zip(items, models): #we reuse here the validation that was already done!
            if m:
                super_class.__getitem__(k).set(v,_it_data_model_identifier=0)
            else:
                super_class.__setitem__(k, v)

class Model(iTDataModel):
    def validator(self,value):
        if type(value) is not int:
            raise iTDataValueError('Wrong type given')
        return value

    def formatter(self,value):
        return str(value)

def test(data_class,show=False):
    test_dict={'normal_item':1,'model_item':Model()}
    a=data_class(test_dict)
    try:
        a['model_item']='abc'
    except iTDataValueError:
        pass
    a['model_item'] = 1
    try:
        a.update({'_a':1,2:2,'model_item':'abc'})
    except Exception as e:
        if show:
            print('Exception:',str(e))
        pass
    else:
        raise Exception('Error not found!')
    assert len(a)==2,'LEN changed: %i'%len(a)

    a.update({'_a':1,2:2,'model_item':3})
    assert len(a)==4,'LEN wrong!: %i'%len(a)
    if show:
        print('Result:',a)

test(iTData1,True)
test(iTData2,True)
print('SPEEDTEST:')

repeat=100000
f=partial(test,iTData1)
print('dict time:',timeit.timeit(f,number=repeat))
f=partial(test,iTData2)
print('UserDict time:',timeit.timeit(f,number=repeat))

```
Result:
```
Exception: Input item ('model_item', 'abc') raises: Wrong type given
Result: {'normal_item': 1, 'model_item': iTDataModel(value= 3), '_a': 1, 2: 2}
Exception: Input item ('model_item', 'abc') raises: Wrong type given
Result: {'normal_item': 1, 'model_item': iTDataModel(value= 3), '_a': 1, 2: 2}
SPEEDTEST:
dict time: 0.9468585
UserDict time: 1.6912311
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

### encoding/decoding issues in render

The rendering of the trees contains some unicode characters to avoid issues with wrong encoding/decoding (especially in the actions we run on WINDOWS) we have two solutions:

1. The user might set environment variables to the right encoding:

```
set PYTHONIOENCODING=utf-8
set PYTHONLEGACYWINDOWSSTDIO=utf-8
```
But this might have impact on other code parts and might be a bit to complex for the user.

2. We added around the prints() made in render functions a try: except: to catch the related error. And in case we have the error we run an encoding/decoding action to get a matching output:
```
try:
    print(out)
except UnicodeEncodeError:
    print(out.encode().decode('cp1252'))
```
To reproduce the isssue and get this code running and tested one might set the environment variables to:
```
set PYTHONIOENCODING=windows-1252
set PYTHONLEGACYWINDOWSSTDIO=windows-1252
```
And afterwards do a print with the critical unicode characters:
```
>>> print(u' \u2514\u2500\u2500')
Traceback (most recent call last):
  File "<input>", line 1, in <module>
  File "C:\Tools\python\python35\lib\encodings\cp1252.py", line 19, in encode
    return codecs.charmap_encode(input,self.errors,encoding_table)[0]
UnicodeEncodeError: 'charmap' codec can't encode characters in position 0-4: character maps to <undefined>
>>> print(u'\u2514\u2500\u2500'.encode().decode('cp1252'))
 └──
```


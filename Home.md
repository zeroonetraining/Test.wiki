Welcome to the Test wiki!
>>> test_list = [1,2,3,4,5]
>>> test_list_iter = test_list.__iter__()
>>> print(type(test_list_iter))
<type 'listiterator'>
>>> print(next(test_list_iter))
1
>>> print(next(test_list_iter))
2
>>> print(next(test_list_iter))
3
>>> print(next(test_list_iter))
4
>>> print(next(test_list_iter))
5
>>> print(next(test_list_iter))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
StopIteration
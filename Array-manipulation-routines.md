### Changing array shape

<a href="#reshape">reshape(a, newshape)</a>  
<a href="#ravel">ravel(a)</a>  
<a href="#flatten">ndarray.flatten()</a>  

### Transpose-like operations  

<a href="#T">ndarray.T</a>  

### Joining arrays  

<a href="#concatenate">concatenate((a1, a2, ...)</a>

***
**<a name="reshape">numpy.reshape</a>**

Gives a new shape to an array without changing its data.  

_Parameters:_  
_x_ : array_like Angle to be reshaped.  
_Returns:_  
reshaped_array.  
  
_Example:_  
  
Python

    >>> import numpy
    >>> a = numpy.arange(6).reshape([3, 2])
    >>> a
        array([[0, 1],
               [2, 3],
               [4, 5]])

<br>
Javascript with PyExtJS

    > a = numpy.arange(6).reshape([3, 2]);
    [[0, 1], [2, 3], [4, 5]]
    > a = numpy.arange(6).reshape(3, 2);   // <----- It works without brackets also
    [[0, 1], [2, 3], [4, 5]]

**<a name="ravel">numpy.ravel</a>**

Return a contiguous flattened array.  

_Parameters:_  
_x_ : array_like input array. The elements in a are read in the order specified by order, and packed as a 1-D array.  
_Returns:_  
y : array_like. If a is a matrix, y is a 1-D ndarray, otherwise y is an array of the same subtype as a. The shape of the returned array is (a.size,). Matrices are special cased for backward compatibility.  
  
_Example:_ 

Python

    >>> import numpy
    >>> a = numpy.arange(6).reshape(3, 2)
    >>> numpy.ravel(a)
        array([0, 1, 2, 3, 4, 5])

<br>
Javascript with PyExtJS

    > a = numpy.arange(6).reshape(3, 2);
      [[0, 1], [2, 3], [4, 5]]
    > numpy.ravel(a);
      [0, 1, 2, 3, 4, 5]

<br>

**<a name="flatten">ndarray.flatten</a>**

Return a copy of the array collapsed into one dimension.  

_Parameters:_  
none.  
_Returns:_  
y : array_like. A copy of the input array, flattened to one dimension.  
  
_Example:_ 

Python

    >>> import numpy
    >>> a = numpy.arange(6).reshape(3, 2)
    >>> a.flatten()
        array([0, 1, 2, 3, 4, 5])

<br>
Javascript with PyExtJS

    > a = numpy.arange(6).reshape(3, 2);
      [[0, 1], [2, 3], [4, 5]]
    > a.flatten();
      [0, 1, 2, 3, 4, 5]

<br>

**<a name="T">numpy.ndarray.T</a>**

Same as numpy.transpose().  

_Parameters:_  
none.  
_Returns:_  
y : array_like. An array with its axes permuted. A view is returned whenever possible.  
  
_Example:_ 

Python

    >>> import numpy
    >>> a = numpy.arange(6).reshape(3, 2)
    >>> a.T
        array([[0, 2, 4],
               [1, 3, 5]])

<br>
Javascript with PyExtJS

    > a = numpy.arange(6).reshape(3, 2);
      [[0, 1], [2, 3], [4, 5]]
    > a.T;
      [[0, 2, 4], [1, 3, 5]]

<br>

**<a name="concatenate">numpy.concatenate([a1, a2, ...])</a>**

Join a sequence of arrays along an existing axis.  

_Parameters:_  
a1, a2, ... : sequence of array_like. The arrays must have the same shape, except in the dimension corresponding to axis (the first, by default).  
_Returns:_  
res : ndarray. The concatenated array.  
  
_Example:_ 

Python

    >>> import numpy as np
    >>> a = np.array([[1, 2], [3, 4]])
    >>> b = np.array([[5, 6]])
    >>> np.concatenate([a, b])
        array([[1, 2],
               [3, 4],
               [5, 6]])

<br>
Javascript with PyExtJS

    > a = np.array([[1, 2], [3, 4]]);
      [[0, 1], [3, 4]]
    > b = np.array([[5, 6]]);
      [[5, 6]]
    > np.concatenate([a, b]);
      [[0, 1], [3, 4],[5, 6]]

<br>
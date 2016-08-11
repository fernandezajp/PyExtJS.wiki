### Changing array shape

<a href="#reshape">reshape(a, newshape)</a>  
<a href="#ravel">ravel(a)</a>  
<a href="#flatten">ndarray.flatten([order])</a>  

### Transpose-like operations  

<a href="#T">ndarray.T</a>  

### Joining arrays  

<a href="#concatenate">concatenate((a1, a2, ...)</a>

***
**<a id="reshape">numpy.reshape</a>**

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


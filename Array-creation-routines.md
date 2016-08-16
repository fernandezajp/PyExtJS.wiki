### Ones and zeros  

<table>
  <tr>
    <td><a href="#ones">ones(shape)</a></td>
    <td>Return a new array of given shape and type, filled with ones.</td>
  </tr>
  <tr>
    <td><a href="#zeros">zeros(shape)</a></td>
    <td>Return a new array of given shape and type, filled with zeros.</td>
  </tr>
</table>  

### Numerical ranges

<table>
  <tr>
    <td><a href="#arange">arange([start,] stop[, step])</a></td>
    <td>Return evenly spaced values within a given interval.</td>
  </tr>
  <tr>
    <td><a href="#linspace">linspace(start, stop[, num])</a></td>
    <td>Return evenly spaced numbers over a specified interval.</td>
  </tr>
  <tr>
    <td><a href="#logspace">logspace(start, stop[, num, base=10.0])</a></td>
    <td>Return numbers spaced evenly on a log scale.</td>
  </tr>
</table>  

### Array attributes  

<table>
  <tr>
    <td><a href="#shape">ndarray.shape</a></td>
    <td>Tuple of array dimensions.</td>
  </tr>
  <tr>
    <td><a href="#strides">ndarray.strides</a></td>
    <td>Tuple of bytes to step in each dimension when traversing an array.</td>
  </tr>
  <tr>
    <td><a href="#ndim">ndarray.ndim</a></td>
    <td>Number of array dimensions.</td>
  </tr>
  <tr>
    <td><a href="#size">ndarray.size</a></td>
    <td>Number of elements in the array.</td>
  </tr>
  <tr>
    <td><a href="#T">ndarray.T</a></td>
    <td>Same as self.transpose(), except that self is returned if self.ndim < 2.</td>
  </tr>
</table>

### Shape manipulation  
  

<table>
  <tr>
    <td><a href="#reshape">ndarray.reshape(shape)</a></td>
    <td>Returns an array containing the same data with a new shape.</td>
  </tr>
  <tr>
    <td><a href="#transpose">ndarray.transpose()</a></td>
    <td>Returns a view of the array with axes transposed.</td>
  </tr>
  <tr>
    <td><a href="#flatten">ndarray.flatten()</a></td>
    <td>Return a copy of the array collapsed into one dimension.</td>
  </tr>
  <tr>
    <td><a href="#ravel">ndarray.ravel()</a></td>
    <td>Return a flattened array.</td>
  </tr>
</table> 
 
***
**<a name="ones">ones(shape)</a>**

Return a new array of given shape and type, filled with ones.  

**_Parameters:_**  
**_shape_** : int or sequence of ints.  
**_Returns:_**  
ndarray. Array of ones with the given shape, dtype, and order.
  
_Example:_  

Python

    >>> import numpy
    >>> numpy.ones(5)
        array([ 1.,  1.,  1.,  1.,  1.])
    >>> numpy.ones([3, 2])
        array([[ 1.,  1.],
               [ 1.,  1.],
               [ 1.,  1.]])

<br>
Javascript with PyExtJS

    > numpy.ones(5);
      [1, 1, 1, 1, 1]
    > numpy.ones([3, 2]);
      [[1, 1],[1, 1],[1, 1]]  

**<a name="zeros">zeros(shape)</a>**

Return a new array of given shape and type, filled with zeros.  

**_Parameters:_**  
**_shape_** : int or sequence of ints.  

**_Returns:_**  
**_ndarray_**. Array of ones with the given shape, dtype, and order.
  
_Example:_  

Python

    >>> import numpy
    >>> numpy.zeros(5)
        array([ 0.,  0.,  0.,  0.,  0.])
    >>> numpy.zeros([3, 2])
        array([[ 0.,  0.],
               [ 0.,  0.],
               [ 0.,  0.]])

<br>
Javascript with PyExtJS

    > numpy.zeros(5);
      [0, 0, 0, 0, 0]
    > numpy.zeros([3, 2]);
      [[0, 0],[0, 0],[0, 0]]

<br>
**<a name="arange">numpy.arange</a>**

Return evenly spaced values within a given interval.  
Values are generated within the half-open interval [start, stop) (in other words, the interval including start but excluding stop). For integer arguments the function is equivalent to the Python built-in range function, but returns an ndarray rather than a list.  

*_Parameters:_*  
**_start_** : number, optional.  Start of interval. The interval includes this value. The default start value is 0.  
**_stop_** : number.  End of interval. The interval does not include this value, except in some cases where step is not an integer and floating point round-off affects the length of out.
**_step_** : number, optional.  Spacing between values. For any output out, this is the distance between two adjacent values, out[i+1] - out[i]. The default step size is 1. If step is specified, start must also be given.  

*_Returns:_*  
**_arange_** : ndarray. Array of evenly spaced values.
For floating point arguments, the length of the result is ceil((stop - start)/step). Because of floating point overflow, this rule may result in the last element of out being greater than stop.  

_Example:_  

Python

    >>> import numpy
    >>> numpy.arange(3)
        array([0, 1, 2])
    >>> numpy.arange(3,7)
        array([3, 4, 5, 6])
    >>> numpy.arange(3,7,2)
        array([3, 5])

<br>
Javascript with PyExtJS

    > numpy.arange(3);
      [0, 1, 2]
    > numpy.arange(3,7)
      [3, 4, 5, 6]
    > numpy.arange(3,7,2)
      [3, 5]

<br>
**<a name="linspace">numpy.linspace</a>**

Return evenly spaced numbers over a specified interval.
Returns num evenly spaced samples, calculated over the interval [start, stop].  

*_Parameters:_*  
**_start_** : scalar, The starting value of the sequence.  
**_stop_** : scalar, The end value of the sequence, unless endpoint is set to False. In that case, the sequence consists of all but the last of num + 1 evenly spaced samples, so that stop is excluded. Note that the step size changes when endpoint is False.  
**_num_** : int, optional. Number of samples to generate. Default is 50. Must be non-negative.  
  
*_Returns:_*  
**_samples_** : ndarray. There are num equally spaced samples in the closed interval [start, stop] or the half-open interval [start, stop) (depending on whether endpoint is True or False).  

_Example:_  

Python

    >>> import numpy
    >>> numpy.linspace(2.0, 3.0, 5)
        array([ 2.  ,  2.25,  2.5 ,  2.75,  3.  ])

<br>
Javascript with PyExtJS

    > numpy.linspace(2.0, 3.0, 5);
      [2, 2.25, 2.5, 2.75, 3]

<br>
**<a name="logspace">numpy.logspace</a>**

Return numbers spaced evenly on a log scale.
In linear space, the sequence starts at base ** start (base to the power of start) and ends with base ** stop 

*_Parameters:_*  
**_start_** : float, base ** start is the starting value of the sequence.  
**_stop_** : float, base ** stop is the final value of the sequence, unless endpoint is False. In that case, num + 1 values are spaced over the interval in log-space, of which all but the last (a sequence of length num) are returned.  
**_num_** : int, optional. Number of samples to generate. Default is 50. Must be non-negative.  
**_base_** : float, optional.  The base of the log space. The step size between the elements in ln(samples) / ln(base) (or log_base(samples)) is uniform. Default is 10.0.  
  
*_Returns:_*  
**_samples_** : ndarraynum samples, equally spaced on a log scale.  

_Example:_  

Python

    >>> import numpy
    >>> numpy.logspace(2.0, 3.0, 5)
        array([100.,177.827941,316.22776602,562.34132519,1000.])

<br>
Javascript with PyExtJS

    > numpy.logspace(2.0, 3.0, 5);
      [100, 177.82794100389228, 316.22776601683796, 562.341325190349, 1000]

<br>

**<a name="shape">numpy.ndarray.shape</a>**  

Tuple of array dimensions.  

Python

    >>> import numpy
    >>> a = numpy.arange(6).reshape((3, 2))
    >>> a.shape
        (3, 2)

<br>
Javascript with PyExtJS

    > a = numpy.arange(6).reshape([3, 2]);
    [[0, 1], [2, 3], [4, 5]]
    > a.shape;
      [3, 2]

**<a name="shape">numpy.ndarray.strides</a>**  

Tuple of bytes to step in each dimension when traversing an array.  

Python

    >>> import numpy
    >>> a = numpy.arange(6).reshape((3, 2))
    >>> a.strides
        (16, 8)

<br>
Javascript with PyExtJS

    > a = numpy.arange(6).reshape([3, 2]);
    [[0, 1], [2, 3], [4, 5]]
    > a.strides;
      [2, 1]
    # Very important: in this library the element has 1 byte  

**<a name="ndim">numpy.ndarray.ndim</a>**  

Number of array dimensions.  

Python

    >>> import numpy
    >>> a = numpy.arange(6).reshape((3, 2))
    >>> a.ndim
        2

<br>
Javascript with PyExtJS

    > a = numpy.arange(6).reshape([3, 2]);
    [[0, 1], [2, 3], [4, 5]]
    > a.ndim;
      2

**<a name="size">numpy.ndarray.size</a>**  

Number of elements in the array.  

Python

    >>> import numpy
    >>> a = numpy.arange(6).reshape((3, 2))
    >>> a.size
        6

<br>
Javascript with PyExtJS

    > a = numpy.arange(6).reshape([3, 2]);
    [[0, 1], [2, 3], [4, 5]]
    > a.size;
      6

<br>

**<a name="T">numpy.ndarray.size</a>**  

Same as self.transpose(), except that self is returned if self.ndim < 2.

Python

    >>> import numpy
    >>> a = numpy.arange(6).reshape((3, 2))
    >>> a.T
        array([[0, 2, 4],
               [1, 3, 5]])

<br>
Javascript with PyExtJS

    > a = numpy.arange(6).reshape([3, 2]);
      [[0, 1], [2, 3], [4, 5]]
    > a.T;
      [[0, 2, 4], [1, 3, 5]]

<br>

**<a name="reshape">numpy.reshape</a>**  

Gives a new shape to an array without changing its data.  

Python

    >>> import numpy
    >>> numpy.arange(6).reshape([3, 2])
    array([[0, 1],
           [2, 3],
           [4, 5]])
<br>
Javascript with PyExtJS

    > numpy.arange(6).reshape([3, 2]);
    [[0, 1], [2, 3], [4, 5]]

<br>

**<a name="transpose">numpy.transpose</a>**  

Permute the dimensions of an array.

*_Parameters:_*  
**_a_** : array_like, Input array.  

*_Returns:_*  
**_p_** : ndarray, a with its axes permuted. A view is returned whenever possible.  

Python

    >>> import numpy
    >>> a = numpy.arange(6).reshape((3, 2))
    >>> np.transpose(a)
        array([[0, 2, 4],
               [1, 3, 5]])

<br>
Javascript with PyExtJS

    > a = numpy.arange(6).reshape([3, 2]);
      [[0, 1], [2, 3], [4, 5]]
    > np.transpose(a);
      [[0, 2, 4], [1, 3, 5]]

<br>

**<a name="flatten">numpy.ndarray.flatten</a>**  

Return a copy of the array collapsed into one dimension.  

*_Returns:_*  
**_y_** : ndarray, A copy of the input array, flattened to one dimension.  

Python

    >>> import numpy
    >>> a = numpy.arange(6).reshape((3, 2))
    >>> a.flatten()
        array([0, 1, 2, 3, 4, 5])

<br>
Javascript with PyExtJS

    > a = numpy.arange(6).reshape([3, 2]);
      [[0, 1], [2, 3], [4, 5]]
    > a.flatten();
      [0, 1, 2, 3, 4, 5]

<br>

**<a name="ravel">numpy.ravel</a>**  

Return a contiguous flattened array.  
A 1-D array, containing the elements of the input, is returned. A copy is made only if needed.  

*_Parameters:_*  
**_a_** : array_like, Input array. The elements in a are read in the order specified by order, and packed as a 1-D array.   

*_Returns:_*  
**_y_** : array_like, If a is a matrix, y is a 1-D ndarray, otherwise y is an array of the same subtype as a. The shape of the returned array is (a.size,). Matrices are special cased for backward compatibility.  

Python

    >>> import numpy
    >>> a = numpy.arange(6).reshape((3, 2))
    >>> numpy.ravel(a)
        array([0, 1, 2, 3, 4, 5])

<br>
Javascript with PyExtJS

    > a = numpy.arange(6).reshape([3, 2]);
      [[0, 1], [2, 3], [4, 5]]
    > numpy.ravel(a);
      [0, 1, 2, 3, 4, 5]

<br>
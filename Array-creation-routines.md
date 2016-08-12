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
    <td><a href="#linspace">linspace(start, stop[, num, endpoint])</a></td>
    <td>Return evenly spaced numbers over a specified interval.</td>
  </tr>
  <tr>
    <td>logspace(start, stop[, num, endpoint, base])</td>
    <td>Return numbers spaced evenly on a log scale.</td>
  </tr>
</table>  

### Array attributes  

<table>
  <tr>
    <td>ndarray.shape</td>
    <td>Tuple of array dimensions.</td>
  </tr>
  <tr>
    <td>ndarray.strides</td>
    <td>Tuple of bytes to step in each dimension when traversing an array.</td>
  </tr>
  <tr>
    <td>ndarray.ndim</td>
    <td>Number of array dimensions.</td>
  </tr>
  <tr>
    <td>ndarray.size</td>
    <td>Number of elements in the array.</td>
  </tr>
  <tr>
    <td>ndarray.T</td>
    <td>Same as self.transpose(), except that self is returned if self.ndim < 2.</td>
  </tr>
</table>

### Shape manipulation  
  

<table>
  <tr>
    <td>ndarray.reshape(shape)</td>
    <td>Returns an array containing the same data with a new shape.</td>
  </tr>
  <tr>
    <td>ndarray.transpose()</td>
    <td>Returns a view of the array with axes transposed.</td>
  </tr>
  <tr>
    <td>ndarray.flatten()</td>
    <td>Return a copy of the array collapsed into one dimension.</td>
  </tr>
  <tr>
    <td>ndarray.ravel()</td>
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
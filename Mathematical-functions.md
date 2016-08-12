### Trigonometric functions  

<table>
  <tr>
    <td><a href="#sin">sin(x)</a></td>
    <td>Trigonometric sine, element-wise.</td>
  </tr>
  <tr>
    <td><a href="#cos">cos(x)</a></td>
    <td>Cosine element-wise.</td>
  </tr>
  <tr>
    <td><a href="#tan">tan(x)</a></td>
    <td>Compute tangent element-wise.</td>
  </tr>
  <tr>
    <td><a href="#arcsin">arcsin(x)</a></td>
    <td>Inverse sine, element-wise.</td>
  </tr>
  <tr>
    <td><a href="#arccos">arccos(x)</a></td>
    <td>Trigonometric inverse cosine, element-wise.</td>
  </tr>
  <tr>
    <td><a href="#arctan">arctan(x)</a></td>
    <td>Trigonometric inverse tangent, element-wise.</td>
  </tr>
  <tr>
    <td><a href="#hypot">hypot(x1, x2)</a></td>
    <td>Given the “legs” of a right triangle, return its hypotenuse.</td>
  </tr>
  <tr>
    <td><a href="#arctan2">arctan2(x1, x2)</a></td>
    <td>Element-wise arc tangent of x1/x2 choosing the quadrant correctly.</td>
  </tr>
  <tr>
    <td><a href="#degrees">degrees(x)</a></td>
    <td>Convert angles from radians to degrees.</td>
  </tr>
  <tr>
    <td><a href="#radians">radians(x)</a></td>
    <td>Convert angles from degrees to radians.</td>
  </tr>
  <tr>
    <td><a href="#deg2rad">deg2rad(x)</a></td>
    <td>Convert angles from degrees to radians.</td>
  </tr>
  <tr>
    <td><a href="#rad2deg">rad2deg(x)</a></td>
    <td>Convert angles from radians to degrees.</td>
  </tr>
</table>

***
**<a name="sin">_numpy.sin(x)_</a>**

Trigonometric sine, element-wise.

_Parameters:_  
_x_ : array_like Angle, in radians (2 pi rad equals 360 degrees).  
_Returns:_  
_y_ : array_like The sine of each element of x.  
  
_Example:_  
Print sine of one angle  

_Python_

    >>> np.sin(np.pi/2.)  

_Javascript_

    > np.sin(np.pi/2)
  
**<a name="cos">_numpy.cos(x)_</a>**

Trigonometric cosine, element-wise.

_Parameters:_  
_x_ : array_like. Input array in radians.  
_Returns:_  
_y_ : ndarray. The corresponding cosine values.  
  
_Example:_  
Print cosine of one angle  

_Python_

    >>> np.cos(np.array([0, np.pi/2, np.pi]))  

_Javascript_

    > np.cos(np.array([-np.pi,np.pi/2,np.pi]))

  
**<a name="tan">_numpy.tan(x)_</a>**

Compute tangent element-wise.

_Parameters:_  
_x_ : array_like. Input array in radians.  
_Returns:_  
_y_ : ndarray. The corresponding tangent values.  
  
_Example:_  
Print tangent of one angle  

_Python_

    >>> np.tan(np.array([0, np.pi/2, np.pi]))  

_Javascript_

    > np.tan(np.array([-np.pi,np.pi/2,np.pi]));  
  
**<a name="arcsin">_numpy.arcsin(x)_</a>**

Inverse sine, element-wise.

_Parameters:_  
_x_ : array_like y-coordinate on the unit circle.  
_Returns:_  
_angle_ :  ndarray The inverse sine of each element in x, in radians and in the closed interval [-pi/2, pi/2]. If x is a scalar, a scalar is returned, otherwise an array.  
  
_Example:_  
Print inverse sine.  

_Python_

    >>> np.arcsin(1.)  

_Javascript_

    > np.arcsin(1)
  
  
**<a name="arccos">_numpy.arccos(x)_</a>**

Trigonometric inverse cosine, element-wise.

_Parameters:_  
_x_ : array_like. x-coordinate on the unit circle. For real arguments, the domain is [-1, 1].  
_Returns:_  
_angle_ : ndarray. The angle of the ray intersecting the unit circle at the given x-coordinate in radians [0, pi]. If x is a scalar then a scalar is returned, otherwise an array of the same shape as x is returned.  
  
_Example:_  
Print arccosine.

_Python_

    >>> np.arccos([1, -1])  

_Javascript_

    > np.arccos([1, -1])

  
**<a name="arctan">_numpy.arctan(x)_</a>**

Trigonometric inverse tangent, element-wise.

_Parameters:_  
_x_ : array_like. Input values. arctan is applied to each element of x.  
_Returns:_  
_angle_ : ndarray. Angle has the same shape as x. Its real part is in [-pi/2, pi/2] (arctan(+/-inf) returns +/-pi/2). It is a scalar if x is a scalar.  
  
_Example:_  
Print arctangent of the number.  

_Python_

    >>> np.arctan([0, 1])  

_Javascript_

    > np.arctan([0, 1]);  
  
**<a name="arctan">_numpy.hypot(x1, x2)_</a>**

Given the “legs” of a right triangle, return its hypotenuse.

_Parameters:_  
_x1_,_x2_ : array_like. Leg of the triangle(s).  
_Returns:_  
_z_ : ndarray. The hypotenuse of the triangle(s).  
  
_Example:_  

_Python_

    >>> np.hypot(np.ones([3, 3]), [4])  

_Javascript_

    > np.hypot(np.ones([3, 3]), [4]);  
  
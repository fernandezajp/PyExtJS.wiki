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
  

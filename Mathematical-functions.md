### Trigonometric functions  

<table>
  <tr>
    <td>sin(x)</td>
    <td>Trigonometric sine, element-wise.</td>
  </tr>
  <tr>
    <td>cos(x)</td>
    <td>Cosine element-wise.</td>
  </tr>
  <tr>
    <td>tan(x)</td>
    <td>Compute tangent element-wise.</td>
  </tr>
  <tr>
    <td>arcsin(x)</td>
    <td>Inverse sine, element-wise.</td>
  </tr>
  <tr>
    <td>arccos(x)</td>
    <td>Trigonometric inverse cosine, element-wise.</td>
  </tr>
  <tr>
    <td>arctan(x)</td>
    <td>Trigonometric inverse tangent, element-wise.</td>
  </tr>
  <tr>
    <td>hypot(x1, x2)</td>
    <td>Given the “legs” of a right triangle, return its hypotenuse.</td>
  </tr>
  <tr>
    <td>arctan2(x1, x2)</td>
    <td>Element-wise arc tangent of x1/x2 choosing the quadrant correctly.</td>
  </tr>
  <tr>
    <td>degrees(x)</td>
    <td>Convert angles from radians to degrees.</td>
  </tr>
  <tr>
    <td>radians(x)</td>
    <td>Convert angles from degrees to radians.</td>
  </tr>
  <tr>
    <td>deg2rad(x)</td>
    <td>Convert angles from degrees to radians.</td>
  </tr>
  <tr>
    <td>rad2deg(x)</td>
    <td>Convert angles from radians to degrees.</td>
  </tr>
</table>

***
**_numpy.sin(x)_**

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


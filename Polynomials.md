### Poly1d  

#### Fitting  

<table>
  <tr>
    <td><a href="#polyfit">polyfit(x, y, deg)</a></td>
    <td> Least squares polynomial fit.</td>
  </tr>
</table>  

**<a name="polyfit">numpy.polyfit</a>**  

Least squares polynomial fit.  

*_Parameters:_*  
**_x_** : array_like, x-coordinates of the M sample points (x[i], y[i]).  
**_y_** : array_like, y-coordinates of the sample points. Several data sets of sample points sharing the same x-coordinates can be fitted at once by passing in a 2D-array that contains one dataset per column.  
**_deg_** : int. Degree of the fitting polynomial.

*_Returns:_*  
**_p_** : ndarray. Polynomial coefficients, highest power first.  

_Example:_  

Python

    >>> import numpy
    >>> x = numpy.array([0.0, 1.0, 2.0, 3.0,  4.0,  5.0])
    >>> y = numpy.array([0.0, 0.8, 0.9, 0.1, -0.8, -1.0])
    >>> numpy.polyfit(x, y, 3)
        array([ 0.08703704, -0.81349206,  1.69312169, -0.03968254])

<br>
Javascript with PyExtJS

    > x = [0.0, 1.0, 2.0, 3.0,  4.0,  5.0];
      [0.0, 1.0, 2.0, 3.0,  4.0,  5.0]
    > y = [0.0, 0.8, 0.9, 0.1, -0.8, -1.0];
      [0.0, 0.8, 0.9, 0.1, -0.8, -1.0]
    > numpy.polyfit(x, y, 3);
      [0.0870370370370341, -0.8134920634920405, 1.6931216931216477, -0.039682539682528106]



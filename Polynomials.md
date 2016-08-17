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



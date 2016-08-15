### Welcome to the PyExtJS wiki!  
<sup>(Python Extension Packages in Javascript)</sup>  

### <a id="what-is-pyextjs">What is PyExtJs?</a>

Python Extension Packages in Javascript is open-source implementation of some common libraries used
in the scientific python programming. The main goal of this project is to improve migration from
python language to javascript.

### <a id="installation">Installation</a>

### on node.js  

		$ npm install pyextjs  
<br>

		> require('pyextjs');

		> numpy.linspace(2.0,3.0,5);
<br>

### on the browser  

Just include the following libraries in your html.

    <!doctype html>
    <html>
      <head>
        <script type="text/javascript" src="../js/ss.js"></script>
        <script type="text/javascript" src="../js/Numpy.js"></script>
        <script type="text/javascript" src="../js/PolySolve.js"></script>
        <script type="text/javascript" src="../js/Scipy.js"></script>
        <script type="text/javascript">

           // Use Numpy & Scipy like python in javascript

           function ready() {
               var ls = numpy.linspace(2.0,3.0,5);
           }

        </script>
      </head>
    </html>

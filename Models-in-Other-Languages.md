In addition to creating a Python model using `Model`, specialized models also exist that can interoperate with models defined elsewhere.  This page details other supported models.

## Native Functions

Native functions are functions written in C, C++, Fortran, or any other language that are compiled into a machine-specific binary file, such as a DLL on Windows or shared object on Linux.  In Rhodium, we use the `NativeModel` class from the `rhodium.ffi` package.  How one binds a Rhodium parameters and responses to the native function depends on how the function is defined.

### Function with a Return Value

Suppose we have the following function in C, which returns a value.

```c

double example1(double x, double y) {
    return x * y;
}
```

The only additional information required is the type of the arguments and return value.

```python
from rhodium.ffi import NativeModel

model = NativeModel("examples.dll", "example1")
model.parameters = [Parameter("x", type="double"),
                    Parameter("y", type="double")]
model.responses = [Response("z", type="double")]
```

### Returning Value via a Pointer

It is a common practice in C to return values using pointers.  For example, the function below returns the value `z` via a pointer:

```c

void example2(double x, double y, double* z) {
	*z = x * y;
}
```

Simply set the `asarg` argument to `True` to treat the response as an argument pointer.

```python

model = NativeModel("examples.dll", "example2")
model.parameters = [Parameter("x", type="double"),
                    Parameter("y", type="double")]
model.responses = [Response("z", type="double", asarg=True)]
```

Rhodium assumes that the order of the parameters and responses matches the order of arguments to the C function.  If this is not the case, you can specify the `order` argument.  

### Passing Fixed-Length Arrays

Suppose our C function accepts an array argument of known length.  For example, here the array will contain 10 elements.

```c

double example3(double* x) {
	int i;
	double sum = 0.0;

	for (i = 0; i < 10; i++) {
		sum += x[i];
	}

	return sum;
}
```

In Rhodium, we define the type as `"double*10"` to indicate its type is "an array of 10 doubles".

```python

model = NativeModel("examples.dll", "example3")
model.parameters = [Parameter("x", type="double*10")]
model.responses = [Response("sum", type="double")]
```

### Passing Variable-Length Arrays

Suppose instead the array is of variable length.  Typically in C this is handled by introducing a length argument, `n`, as shown below:

```c

void example4(double* x, double* y, long n, double* z) {
	int i;

	for (i = 0; i < n; i++) {
		z[i] = x[i] + y[i];
	}
}
```

To handle this case in Rhodium requires three changes.  First, we use the type `"double*"` to indicate the arguments are "an array of doubles".  Second, we introduce a new `Parameter` for the length argument, `n`.  Finally, we associate the arrays to the length argument by using `len_arg="n"`.  In this example, we require arrays `x`, `y`, and `z` to all be of length `n`.

```python

        model = NativeModel("examples.dll", "example4")
        model.parameters = [Parameter("x", type="double*", len_arg="n"),
                            Parameter("y", type="double*", len_arg="n"),
                            Parameter("n", type="int")]
        model.responses = [Response("z", type="double*", len_arg="n", asarg=True)]
```

_Note: When evaluating policies with Rhodium, it is not necessary to set the value of `n`.  Instead, Rhodium knows it is a length argument and will automatically populate the value using the lengths of the arrays._

## R

Use `RModel` from the `rhodium.rbridge` package.  This uses the `pyper` module to call R code from Python.  The `pyper` module will freeze if you provide a script with incomplete statements; therefore, it is strongly recommended you test the R code before using with Rhodium.  Lets suppose we have the R script `script.R` with the following content:

```R

f <- function(x, y) {
	return(x*y);
}
```

This code defines the function `f` with two inputs, `x` and `y`. and one output.  The Rhodium model would look like:

```python

from rhodium.rbridge import RModel

model = RModel("script.R", "f")
model.parameters = [Parameter("x"),
                    Parameter("y")]
model.responses = [Response("z")]
```

## Excel

Use `ExcelModel` from the `rhodium.excel` package.  Rhodium will automatically connect parameters and responses to named cells in the Excel file, or an explicit mapping can be provided using the `cell` argument.  For example:

```python
from rhodium.excel import ExcelModel

with ExcelModel("test.xlsx") as model:
    model.parameters = [Parameter("x", cell="A1"),
                        Parameter("y", cell="A2")]
    model.responses = [Response("z", cell="A3")]
```

Arrays are also supported.  For example, one could put an array parameter into cell `"A1:A100"`, as long as the selected Excel range is larger than then length of the array.

_Note: This functionality is only supported on Windows as it uses Win32 COM technology._  

## OpenMDAO

OpenMDAO is a multidisciplinary design and optimization library developed in Python.  When defining a system in OpenMDAO, the user defines one or more components.  Using OpenMDAO's Paraboloid example, we would construct our system as follows:

```python

class Paraboloid(Component):
    """ Evaluates the equation f(x,y) = (x-3)^2 + xy + (y+4)^2 - 3 """
        
    def __init__(self):
        super(Paraboloid, self).__init__()
        
        self.add_param('x', val=0.0)
        self.add_param('y', val=0.0)
        
        self.add_output('f_xy', val=0.0)
        
    def solve_nonlinear(self, params, unknowns, resids):
        """f(x,y) = (x-3)^2 + xy + (y+4)^2 - 3
        Optimal solution (minimum): x = 6.6667; y = -7.3333
        """
        
        x = params['x']
        y = params['y']
        
        unknowns['f_xy'] = (x-3.0)**2 + x*y + (y+4.0)**2 - 3.0
        
    def linearize(self, params, unknowns, resids):
        """ Jacobian for our paraboloid."""
        
        x = params['x']
        y = params['y']
        J = {}
        
        J['f_xy', 'x'] = 2.0*x - 6.0 + y
        J['f_xy', 'y'] = 2.0*y + 8.0 + x
        return J

top = Problem()
root = top.root = Group()
        
root.add('p1', IndepVarComp('x', 3.0))
root.add('p2', IndepVarComp('y', -4.0))
root.add('p', Paraboloid())
        
root.connect('p1.x', 'p.x')
root.connect('p2.y', 'p.y')
        
top.setup()
```

A quick summary of this code is as follows.  We first define the Paraboloid component.  Note how we define input parameters `x` and `y` and output `f_xy`.  Next, we build the problem.  The problem connects one or more components together.  Here, we have the single Paraboloid component.  It is also necessary to add unknowns.  These are our inputs.  We define two unknowns, `p1.x` and `p2.y`, and connect them to the Paraboloid model. 

When interfacing Rhodium with an OpenMDAO problem, you connect the Rhodium parameters to each unknown.  Similarly, the response(s) are connected to outputs from the OpenMDAO problem.  For example:

```python
from rhodium.openmdao import OpenMDAOModel

model = OpenMDAOModel(top)

model.parameters = [Parameter("x", connect="p1.x"),
                    Parameter("y", connect="p2.y")]

model.responses = [Response("f_xy", connect="p.f_xy")]
```

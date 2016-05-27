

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

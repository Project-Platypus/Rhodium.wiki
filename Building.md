# Building Rhodium Models #

At the core of any project using Rhodium is the Rhodium model.  The model contains all of the information about the problem under study, including identifying the parameters, responses, levers, and uncertainties.  Rhodium collects all this information upfront and references it later in the analysis and plotting codes.  The first step is defining a model, which in this example is a Python function.

```python

def lake_problem(pollution_limit,
         b = 0.42,        # decay rate for P in lake (0.42 = irreversible)
         q = 2.0,         # recycling exponent
         mean = 0.02,     # mean of natural inflows
         stdev = 0.001,   # standard deviation of natural inflows
         alpha = 0.4,     # utility from pollution
         delta = 0.98,    # future utility discount rate
         nsamples = 100): # monte carlo sampling of natural inflows)
    Pcrit = root(lambda x: x**q/(1+x**q) - b*x, 0.01, 1.5)
    nvars = len(pollution_limit)
    X = np.zeros((nvars,))
    average_daily_P = np.zeros((nvars,))
    decisions = np.array(pollution_limit)
    reliability = 0.0

    for _ in range(nsamples):
        X[0] = 0.0
        
        natural_inflows = np.random.lognormal(
                math.log(mean**2 / math.sqrt(stdev**2 + mean**2)),
                math.sqrt(math.log(1.0 + stdev**2 / mean**2)),
                size = nvars)
        
        for t in range(1,nvars):
            X[t] = (1-b)*X[t-1] + X[t-1]**q/(1+X[t-1]**q) + decisions[t-1] + natural_inflows[t-1]
            average_daily_P[t] += X[t]/float(nsamples)
    
        reliability += np.sum(X < Pcrit)/float(nsamples*nvars)
      
    max_P = np.max(average_daily_P)
    utility = np.sum(alpha*decisions*np.power(delta,np.arange(nvars)))
    intertia = np.sum(np.diff(decisions) > -0.02)/float(nvars-1)
    
    return (max_P, utility, intertia, reliability)
```

You'll notice that the function has many inputs.  These inputs correspond to parameters that are either levers (e.g., `pollution_limit`), uncertainties (e.g., `b` and `q`), or are other inputs that we will leave untouched (e.g., `nsamples`).  While Rhodium only cares about the levers and uncertainties, it is useful to include other configurable arguments that we may potentially want to modify later.  

Next, we create the Rhodium model using our `lake_problem` function:

```python

model = Model(lake_problem)
```

The Rhodium models lets us identify the parameters of interest.  Any function arguments not identified as parameters will be left untouched (so ensure they have a default value!).

```python

model.parameters = [Parameter("pollution_limit"),
                    Parameter("b"),
                    Parameter("q"),
                    Parameter("mean"),
                    Parameter("stdev"),
                    Parameter("delta")]
```

We can also modify these lists at any time; for example:

```python

model.parameters += Parameter("nsamples")
del model.parameters["nsamples"]
```

Next, we define the model outputs (which we call responses).  Generally, the model will return a list or tuple containing one or more values.  We assign names and indicate whether the response is minimized or maximized.  Order matters!

```python

model.responses = [Response("max_P", Response.MINIMIZE),
                   Response("utility", Response.MAXIMIZE),
                   Response("inertia", Response.MAXIMIZE),
                   Response("reliability", Response.MAXIMIZE)]
```

Sometimes we want to collect a response, but we don't necessarily want to optimize (e.g., minimize or maximize) the value.  In those cases, use `Response.INFO`.  Note that only numeric values can be optimized.  We can also use `Response.IGNORE` to simply ignore any responses.

Rather than returning a list or tuple, the model can also return a dict mapping the response names to their values, such as `{ "max_P" : 0.25, "utility" : 0.95, "inertia" : 0.5, "reliability" : 0.95 }`.  This can be helpful as it provides additional documentation.

Often, models will have constraints to indicate if the inputs/outputs are feasible.  Since Rhodium is tightly coupled with Python, you can use Python expressions in the constraints.

```python

model.constraints = [Constraint("reliability >= 0.95")]
```

Levers are the parameters that we can control.  Levers typically follow one of five types: `RealLever`, `IntegerLever`, `CategoricalLever`, `PermutationLever`, and `SubsetLever`.  Here, we create a real-valued lever for `pollution_limit` that represents 100 values between 0.0 and 0.1: 

```python

model.levers = [RealLever("pollution_limit", 0.0, 0.1, length=100)]
```

Finally, uncertainties are the parameters we can not control and which have some degree of variability or uncertainty in their true value.  Rhodium is expressly designed to explore the impacts of these uncertainties on the model and the decision making process.  Uncertainties follow different distributions, such as `UniformUncertainty`, `NormalUncertainty`, `LogNormalUncertainty`, `IntegerUncertainty`, and `CategoricalUncertainty`.  Additional types can be added by extending the `Uncertainty` class.

```python

model.uncertainties = [UniformUncertainty("b", 0.1, 0.45),
                       UniformUncertainty("q", 2.0, 4.5),
                       UniformUncertainty("mean", 0.01, 0.05),
                       UniformUncertainty("stdev", 0.001, 0.005),
                       UniformUncertainty("delta", 0.93, 0.99)]
```

That's it.  The Rhodium model is defined and can now be used with any supported analysis or plotting commands.

## Shorthand Notation with Decorators ##

The above method of specifying the parameters, responses, levers, and uncertainties is quite verbose.  In most cases, a special shorthand notation using Python decorators can be used.  Note that this shorthand notation is not as flexible as the above approach, but should cover most use cases.

```python

@RhodiumModel()
@Responses(Minimize("max_P"), Maximize("utility"), Maximize("inertia"), Maximize("reliability"))
@Constraint("reliability >= 0.95")
def lake_problem(
         pollution_limit = Real(0.0, 0.1, length=100),       # lever specifying yearly pollution limits
         b = Uniform(0.1, 0.45, default_value=0.42),         # decay rate for P in lake (0.42 = irreversible)
         q = Uniform(2.0, 4.5, default_value=2.0),           # recycling exponent
         mean = Uniform(0.01, 0.05, default_value=0.02),     # mean of natural inflows
         stdev = Uniform(0.001, 0.005, default_value=0.001), # standard deviation of natural inflows
         alpha = 0.4,                                        # utility from pollution
         delta = Uniform(0.93, 0.99, default_value=0.98),    # future utility discount rate
         nsamples = 100):                                    # monte carlo sampling of natural inflows)
    Pcrit = root(lambda x: x**q/(1+x**q) - b*x, 0.01, 1.5)
    nvars = len(pollution_limit)
    X = np.zeros((nvars,))
    average_daily_P = np.zeros((nvars,))
    decisions = np.array(pollution_limit)
    reliability = 0.0

    for _ in range(nsamples):
        X[0] = 0.0
        
        natural_inflows = np.random.lognormal(
                math.log(mean**2 / math.sqrt(stdev**2 + mean**2)),
                math.sqrt(math.log(1.0 + stdev**2 / mean**2)),
                size = nvars)
        
        for t in range(1,nvars):
            X[t] = (1-b)*X[t-1] + X[t-1]**q/(1+X[t-1]**q) + decisions[t-1] + natural_inflows[t-1]
            average_daily_P[t] += X[t]/float(nsamples)
    
        reliability += np.sum(X < Pcrit)/float(nsamples*nvars)
      
    max_P = np.max(average_daily_P)
    utility = np.sum(alpha*decisions*np.power(delta,np.arange(nvars)))
    inertia = np.sum(np.diff(decisions) > -0.02)/float(nvars-1)
    
    return (max_P, utility, inertia, reliability)
```

The end result is a variable called `lake_problem`.  This variable is both a function (which can be invoked as one would normally expect in Python) and a Rhodium model (with all its parameters, levers, responses, and uncertainties populated).  For example:

```python

lake_problem([0.01]*100)
```

works as expected.  We pass in an array of 100 values to the `pollution_limit` argument of the function.  All other parameters are set to their default values.  We can also pass this model to any Rhodium function.  For example, here we generate 1000 states-of-the-world by sampling the uncertainties:

```python

SOWs = sample_lhs(lake_problem, 1000)
```
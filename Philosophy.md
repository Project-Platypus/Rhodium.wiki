

Rhodium is a Python module for Robust Decision Making (RDM).  In addition to providing specific analysis routines for RDM, Rhodium can more generally be thought of as the "glue" between a computational model and analysis codes.

1. **The Rhodium Model** - The model binds to some "code", whether that is a plain Python function, a function compiled in a DLL, an R script, an Excel file, etc.  In addition, it provides a high-level description of the code.  This includes listing the model parameters (inputs), the responses (outputs), constraints, and uncertainties.

2. **The Data Set** - Rhodium provides its own internal data representation.  This data set is specifically intended to store outputs from many model runs.  Additionally, Python expressions can be applied directly to the data set to perform calculations, modify or transform the contents of the data set, or perform queries.

3. **The Analysis** - Rhodium itself does not perform the analysis, but transform the data set into the inputs required.  We leverage SciPy, Matplotlib, PRIM code from the EMA Workbench, and other libraries to provide a rich suite of analytical tools and visualizations.  This is aided by the automatic conversion from the data set into common representations, such as Pandas' DataFrame and NumPy arrays.

## I have a Jupyter notebook, how do I quickly view its contents?

There are two ways to do this. You will need Python installed. Then
- To view a HTML version, run `jupyter-notebook`. This should open a browser window, in which you can navigate to the Jupyter notebook. You should now be able to view it, as well as the output from the last run.
- To create a PDF version (which can be committed to the repository), run `jupyter-nbconvert name.ipynb --to pdf`, which requires LaTeX to be installed. This should generate a PDF. [Tested on Linux only]

## Best practice to reproduce a Python paper?
You should create a Python environment that is dedicated to the project. See [Anaconda instructions](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-with-commands) as one possible method, though others exist.

## Jupyter Notebook on CISER

![Step 1](https://github.com/labordynamicsinstitute/replicability-training/raw/master/images/Jupyter_howto_step1.png)

![Step 2](https://github.com/labordynamicsinstitute/replicability-training/raw/master/images/Jupyter_howto_step2.png)

![Step 3](https://github.com/labordynamicsinstitute/replicability-training/raw/master/images/Jupyter_howto_step3.png)

![Step 4](https://github.com/labordynamicsinstitute/replicability-training/raw/master/images/Jupyter_howto_step4.png)
## I have a Jupyter notebook, how do I quickly view its contents?

There are two ways to do this. You will need Python installed. Then
- To view a HTML version, run `jupyter-notebook`. This should open a browser window, in which you can navigate to the Jupyter notebook. You should now be able to view it, as well as the output from the last run.
- To create a PDF version (which can be committed to the repository), run `jupyter-nbconvert name.ipynb --to pdf`, which requires LaTeX to be installed. This should generate a PDF. [Tested on Linux only]

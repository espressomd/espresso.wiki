# Sphinx

This documentation is mostly relevant to ESPResSo users. It contains a user guide detailing the installation procedure, details ocuments all features exposed in the Python interface. Sphinx reads the .rst files in `doc/sphinx/` and extracts the docstrings from the Python and Cython files in `src/python/`. We use the [NumPy documentation style](https://numpydoc.readthedocs.io/en/latest/format.html) for docstrings with [sphinx.ext.napoleon](https://www.sphinx-doc.org/en/master/usage/extensions/napoleon.html), and the reStructuredText syntax in .rst files, for which you can find an excellent introduction in the [reStructuredText Primer](http://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html) and the [full specifications](http://docutils.sourceforge.net/rst.html) for a more advanced usage.

After merging a pull request into the master branch, the Sphinx documentation is automatically compiled and deployed to http://espressomd.org/html/doc/. Documentation of stable releases are available at http://espressomd.org/wordpress/documentation/.

Malformed Sphinx documentation will not pass CI! In the build directory, execute `make -t; make sphinx; ../maintainer/CI/doc_warnings.sh` using the maxset configuration to run Sphinx and the syntax checker. The syntax checker will list all links introduced by roles (e.g. <tt>:func:\`integrate\`</tt>) to non-existent functions/methods/classes/attributes. These links must be updated whenever the referenced object changed name or namespace, otherwise CI will fail. The syntax checker will also highlight possible typos in roles (e.g. <tt>:obj:float\`</tt>, which is missing a backtick and will appear as-is in the HTML output), but these won't fail CI.

# Doxygen

This documentation is mostly relevant to developers. Implementation details of core functions are written in the source code using Doxygen comments (.hpp/.cpp files for C++ code, .cuh/.cu files for CUDA code). Algorithms and Python interfaces are detailed in stand-alone Related Pages (.dox files). We use the standard Doxygen syntax, for which you can find the full specifications in the [manual](http://www.doxygen.nl/manual/index.html), together with LaTeX formula, Markdown syntax for Related Pages and sometimes HTML commands when there is no equivalent Doxygen markup command. We use both the `@param` and `\param` syntax, with a preference for the former.

After merging a pull request into the master branch, the Doxygen documentation is automatically compiled and deployed to http://espressomd.org/html/dox/.

Malformed Doxygen documentation will not pass CI! We try to keep Doxygen warnings to a minimum. In the build directory, execute `make doxygen; ../maintainer/CI/dox_warnings.sh` using the maxset configuration to run Doxygen and the syntax checker. The syntax checker will list all warnings that require fixing. Warnings caused by known Doxygen bugs or that don't change the HTML output are ignored. Please refer to [#2605](https://github.com/espressomd/espresso/pull/2605) for the list of warnings that can be safely ignored and for Clang compiler options used to detect common errors left unreported by Doxygen. In particular, do not write function parameter or template parameter without a description (e.g. `@param arg1` followed by a newline) to silence a warning about missing parameter documentation, as the `@param` command will in this situation take whatever text is on the following lines as the `arg1` description until it reaches a paragraph-level markup command (e.g. another `@param`).

The documentation of each function should contain a `@brief` description, if necessary a more detailed description and a description for the return value (`@return`, `@retval`) and parameters (`@param`, `@tparam`). This documentation should preferably be located above the function prototype if there is one, otherwise above the function definition. We configured the Doxyfile to merge the documentation of a function definition into the documentation of its prototype.

Look at the documentation of existing files and functions to get a feeling how it should be!

Doxygen is able to understand simple LaTeX and HTML commands as well as some special command in order to give the documentation a nice structure and to make it more readable. In the following list you find a short description of the most common commands we need:

- `@param` `[` *direction* `]` *name* *description*  
Document the parameter of a function. Use the optional direction specifier when an argument is an output argument. Never leave the description field empty!
- `@return` *description*  
Document the return value of a function.
- `@retval` *value*  
Document a return value (numerical constant, enum value, error code...). Stack multiple `@retval` if the function can return multiple values.
- `@anchor` *name* *description*  
Create an anchor to which you can refer using the `@ref` command.
- `@ref` *name* `[` *"text"* `]`  
Insert a link to another object in the documentation, e.g. an anchor, a function, a class. Optionally, you can change the name of the referenced object, e.g. to strip a namespace. For overloaded function, provide the function full signature.
- `[title](http://www.your_url.html)`  
Link to an external HTML source.
- `@file` *name* *description*  
Special anchor for a file, typically the name is left out and the description moved to the next line.
- `@image html` *image*  
Include a picture. The picture file should reside in the subdir `doc/doxygen/figs`. Do not use the HTML `<img>`-tag to include pictures, as doxygen will not copy the pictures into the documentation.
- `@li List entry 1 @li List entry 2`  
Create a list in the documentation. Avoid using the HTML structure `<ul> <li>List entry 1</li> <li>List entry 2</li></ul>`, which is prone to errors.

You can access the full list on the Doxygen [Special Commands](http://www.doxygen.nl/manual/commands.html) page.

# GitHub wiki

This documentation is mostly relevant to ESPResSo contributors. It contains our style guide, details design decisions and summarizes our core developer meetings.
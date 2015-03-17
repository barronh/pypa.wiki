#summary Tells how to install pypa

= pyPA Installation =

Known Platforms: 
 * Unix
 * Mac
 * Linux

Requirements:
* [http://python.org Python >=2.5]
* [http://numpy.scipy.org NumPy >=1.2]
* [YAML](http://www.yaml.org)
* One of the below netcdf readers (in descending order of preference):
 * [netCDF4](http://code.google.com/p/netcdf4-python)
 * [pynetcdf](http://pypi.python.org/pypi/pynetcdf/0.7)
 * [Scientific](http://dirac.cnrs-orleans.fr/plone/software/scientificpython/)
 * [pupynere](http://pypi.python.org/pypi/pupynere/)

Instructions
 # [https://dawes.sph.unc.edu/trac/pyPA/changeset/HEAD/trunk?old_path=%2F&format=zip&filename=pyPA-src Download current source distribution]
 # unzip pyPA-`*`.zip -d pyPA-src
 # cd pyPA-src/trunk
 # python setup.py install
These articles correspond to the recording of the [January 2022 Testing workshop](https://drive.google.com/file/d/1DaMrRz-rLRQ6-_y0J8O3GRpVPCn0rgYs/view).  
  
Article 1: Virtual environments   
Article 2: Deploying your plugin  
Article 3: Version management  
Article 4: Developer tools  
Article 5: This article  
Article 6: Survey  

# More than just best practices
[https://napari.org/plugins/stable/best_practices.html](https://napari.org/plugins/stable/best_practices.html) 

* Don’t include PySide2 or PyQt5 in your plugin’s dependencies. Use `qtpy` and let your users pick their backend.
* Try not to depend on packages that require C compilation, but do not offer _wheels_. Check whether they offer wheels at `pypi.org`.
* Don’t import heavy dependencies "greedily" at the top of your module. This is less relevant with npe2.
* Don’t leave resources (such as file handles) open:  
```  
   # yes  
    with open(..&) as fh:  
    text = fh.read()  
  
    # no--$cov-report=html  
    file = open(..&)  
    text = file.read()
```
     
* Aim for 100% test coverage!
    - https://coverage.readthedocs.io/
    - https://github.com/pytest-dev/pytest-cov

           $ pip install pytest-cov  
           $ pytest -$cov=<your_package>
           $ open htmlcov/index.html



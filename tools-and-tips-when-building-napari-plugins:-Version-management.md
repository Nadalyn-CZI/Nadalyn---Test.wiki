These articles correspond to the recording of the January 2022 Testing workshop.   
  
Article 1: Virtual environments   
Article 2: Deploying your plugin  
Article 3: This article  
Article 4: Developer tools  
Article 5: Best practices  
Article 6: Survey  

# Version management
Goal: Make sure that you bump your version string everywhere it may appear, in unison, prior to publishing your package.

(package/__init__.py, setup.cfg, etc...)

In increasing order of work, but decreasing order of _magic_...  
  
* Using git tags:  
         `setuptools_scm: [https://github.com/pypa/setuptools_scm](https://github.com/pypa/setuptools_scm)`   

         `# configure in pyproject.toml, then…`  

         `$ git tag -a v0.1.0 -m v0.1.0`  

     The next time you run `python -m build`, either locally or in GitHub actions, your package version will be based on the latest git tag.  
  
* Using a local script to edit files:  
         `bump2version: [https://github.com/c4urself/bump2version](https://github.com/c4urself/bump2version)`   
        
         `$ pip install bump2version`

         `# then configure all the places you use your version`  
     
         `$ bump2version -$current-version 0.5.1 minor`  

* Manually... (not recommended, you will eventually make mistakes and have mismatched version/metadata somewhere)


The "best" versioning and deployment workflow is the one you actually use!

Get comfortable with at least one workflow for versioning and deploying your package otherwise, you won't do it.
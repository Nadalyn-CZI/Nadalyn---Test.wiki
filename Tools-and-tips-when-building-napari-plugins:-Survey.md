These articles correspond to the recording of the [January 2022 Testing workshop](https://drive.google.com/file/d/1DaMrRz-rLRQ6-_y0J8O3GRpVPCn0rgYs/view).  
Article 1: Virtual environments   
Article 2: Deploying your plugin  
Article 3: Version management  
Article 4: Developer tools  
Article 5: Best practices  
Article 6: This article  

# Survey questions

## Testing plugins    
Question: What are the best practices to test a plugin with multiple sequential steps?  
e.g. Is it ok to rely on the "results" of a test to run the next test or should they all be fully independent?  

Answer:  
* Ideally, aim for unit testing.  
* Tests should not pass/fail together.  
* Use fixtures to provide a test with inputs, even if you have to make them up.  
  https://docs.pytest.org/en/6.2.x/fixture.html 
* Use mocks (mock-ups) to assert that specific calls are made, without necessarily caring about what happens after that call is made.  
  https://docs.python.org/3/library/unittest.mock.html 

This is definitely an art form. It takes time. Be patient :)

## Testing widgets
Question: How do you test widgets, the napari viewer, and graphical user interfaces? How do you test Qt in general?

Answer:
* Try not to!
* You should generally trust that a button click (for example) will call your callback and focus on testing that your callback does what it's supposed to do given that it gets called following some UI interaction.
* However: If you have a scenario where you are actually creating a complicated widget directly in Qt, see `pytest-qt` for lots of tips, specifically `qtbot`.
    - https://pytest-qt.readthedocs.io/en/latest/intro.html
    - https://pytest-qt.readthedocs.io/en/latest/reference.html?highlight=qtbot#module-pytestqt.qtbot
* Oftentimes, this just comes down to knowing/learning the Qt API really well.  

## Better signal/slot documentation/functionality
Question: How to create better signal/slot documentation/functionality as the user interacts with the core napari interface? For example, creating/editing/deleting a point or shape layer.

Answer: 
https://napari.org/guides/stable/events_reference.html
Granted, this is a work in progress. 

## Creating and/or deleting a point or shape layer:  
    Viewer.layers.events.inserted  
    Viewer.layers.events.removed  
    Viewer.layers.events.moved  
    Viewer.layers.events.changed  
    Viewer.layers.events.reordered  

Editing a point or shape layer:  
...complicated, because it may be a pure numpy object…  

### Github tests failing  
Question: How do you avoid github tests failing?  
  
Answer:  
* First make sure all your tests are passing locally.  
* After that, it's complicated. More background or context is needed to answer this question.  
  
### Cancelling a method  
Question: How do you make a process cancellable to interrupt a method that is running in a for loop, for example?  

Answer:  
* In single-threaded python, use `Ctrl-C`  
* In multithreaded python, there are many different patterns. Consider using a generator-based thread worker:  
  https://napari.org/guides/stable/threading.html#generators-for-the-win  

### Testing environments  
Question: Are there testing environments in napari?  
Answer: Napari does not create or otherwise manage environments.  
  
# Survey: Other areas to cover in dev tools/tips  
  
### npe2  
Question: Introduction to npe2? Migrating to new plug-in architecture?   
  
Answer:  
* The primary difference is in how plugins are discovered:  
    - npe1 used decorators, requiring module import.  
    - npe2 uses static manifests (`napari.yaml`), describing contributions without requiring import.  
    - Your first plugin: https://napari.org/plugins/stable/first_plugin.html  
  
* Contributions Reference: https://napari.org/plugins/stable/contributions.html  
* Guides for each type of contribution: https://napari.org/plugins/stable/guides.html  
* Migration guide: https://napari.org/plugins/stable/npe2_migration_guide.html  
  
### Widget development  
Question: What is the optimal setup to quickly iterate in widget development?    
  
Answer:   
* Create a script that will start napari and load your widget without any UI interaction.  
* Don't test as a plugin. Start by directly calling `viewer.window.add_dock_widget` with a manually created widget.  
* Familiarize yourself with auto-reload features.  
  https://ipython.readthedocs.io/en/stable/config/extensions/autoreload.html   
* Consider using watchmedo from watchdog:  
  https://github.com/gorakhargosh/watchdog  
  This will monitor a file/directory for changes, and re-run a command each time (which is why step #1 is also useful)  
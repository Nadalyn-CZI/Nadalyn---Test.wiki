


General tools
All of these are "optional"
Many are very helpful, but they do take a little time to learn.
The more time you spend coding, the greater the return-on-investment for using them.
It's a personal decision on whether the time saved by using these outweighs the time required to understand the tools.

Linting tools (these "check" your code)
flake8 (https://flake8.pycqa.org/) - check various code style conventions, unused variables, line spacings, etc…
mypy (https://github.com/python/mypy)
Static type checker: enforces proper usage of types
Super useful once you get the hang of it, but definitely an intermediate-advanced tool
Along with high test coverage, probably the best time-saver and project robustness tool I use


Formatting tools (these auto-modify your code)
black (https://github.com/psf/black)
Force code to follow specific style, indentations, etc...
autoflake (https://github.com/myint/autoflake)
Auto-fix some flake8 failures
isort (https://github.com/PyCQA/isort)
Auto-sort and format your imports
setup-cfg-fmt (https://github.com/asottile/setup-cfg-fmt)
Sort and enforce conventions in your setup.cfg


pre-commit (https://pre-commit.com/)
Runs all of your checks each time you run git commit, preventing bad code from ever getting checked in
     $ pip install pre-commit
     # install the pre-commit "hook"
     $ pre-commit install
     # then configure in .pre-commit-config.yaml
     # (optionally) Run hooks on demand
     $ pre-commit run -$all-files


pre-commit-ci (https://pre-commit.ci/)
Runs all your pre-commit hooks on CI
Useful even if your contributors don't install/run your pre-commit hooks locally before they open a PR.

Napari-plugin-specific developer tools
https://github.com/tlambert03/napari-plugin-checks 
This is a pre-commit hook. Intended to be added to your .pre-commit-config.yaml file
It statically (without importing) checks various best practices about your plugin  
    repo: https://github.com/tlambert03/napari-plugin-action  
    rev: v0.2.0  
    hooks: 
                                Id: napari-plugin-checks

https://github.com/tlambert03/napari-plugin-action  
This is a (work in progress) github-action. It is ntended to be added to your GitHub workflow.
It (currently) checks that your plugin is installable, and a few sanity checks about Qt backends and dock widgets

uses: [tlambert03/napari-plugin-actio](https://github.com/tlambert03/napari-plugin-action)n@main
with:     
               package_name:  <your-package-name>
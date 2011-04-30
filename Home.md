pyrobase assembles general Python helper functions and classes that 
can be applied to any project. That includes some additional tasks
for the Paver build tool, an improved xmlrpc2scgi module, unit test
helpers, and generic base modules for various domains.

All modules have unit tests (currently pyrobase.paver is an exception),
and the goal is to reach >80% coverage.

Links:

* [PyPI](http://pypi.python.org/pypi/pyrobase/)
* [API docs](http://packages.python.org/pyrobase/)
* [freshmeat.net](http://freshmeat.net/projects/pyrobase)
* [ohloh.net](https://www.ohloh.net/p/pyrobase)

## INSTALLATION

Install it with `easy_install pyrobase`, or more commonly just add 
it as a dependency to your project and call `setup.py develop -U`.

## USAGE
See the project's `pavement.py`, unit tests, and the full [API 
documentation](http://packages.python.org/pyrobase/).

## BUILD INSTRUCTIONS
First, check out the source:
```bash
    git clone git://github.com/pyroscope/pyrobase.git ~/src/pyrobase
    cd ~/src/pyrobase
```

You are strongly encouraged to build within a virtualenv. If your
machine has the "python-virtualenv" package installed, this is simply done by:

```bash
    virtualenv --no-site-packages $(pwd)
```

If you don't have that package, use these commands instead:

```bash
    venv='https://github.com/pypa/virtualenv/raw/master/virtualenv.py'
    python -c "import urllib2; open('venv.py','w').write(urllib2.urlopen('$venv').read())"
    deactivate 2>/dev/null
    python venv.py --no-site-packages $(pwd)
```

Next, install necessary tools and build the project:

```bash
    . bin/activate 
    easy_install -U setuptools paver
    paver develop -U
    paver docs
    paver lint -m
    paver coverage
```

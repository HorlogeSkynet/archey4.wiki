# Structure
## Code structure
Currently, Archey is written as a root Python package `archey` with modules for our core functionality:
 * `api.py` provides the JSON API, which may be extended in the future to support other notations.
 * `colors.py` provides functionality dealing with ANSI/ECMA escape codes for coloured text.
 * `configuration.py` provides a singleton `Configuration` class, which is hopefully self-explanatory.
 * `constants.py` currently provides some constants we use in the project; mappings of distributions to colors and logos, and the default configuration of Archey.
 * `distributions.py` contains the supported distributions and methods for detecting the running distribution.
 * `entry.py` is a base-class definition which is used by all of Archey's entries; more details below.
 * `output.py` has the `Output` class, which deals with all of Archey's output tasks.
 * `processes.py` contains a singleton class which gathers a list of all running processes on the system.
 * `singleton.py` contains the singleton meta-class used by `Processes` and `Configuration`.

There are also sub-packages:
 * `archey/entries` -- Each module in this package corresponds to one Archey entry.
 * `archey/logos` -- Each module in this package contains a distribution's logo.

## Directory structure
A brief overview of Archey's directory structure is:

<!-- C's syntax highlighting makes this look good in a code block -->
```c
.
├── .github/      // GitHub's issue/PR templates
├── archey/       // Python module root directory
│   ├── entries   // Code for each entry
│   ├── logos     // ASCII art logos
│   └── test      // Unit tests
├── packaging/    // Build scripts for packaging
├── .pylintrc     // PyLint configuration
├── .travis.yml   // CI configuration
├── archey.1      // *NIX manual page
├── COPYRIGHT.md  // Copyright info
├── LICENSE       // Project Licensing
└── setup.py      // Distutils packaging file
```

# Writing entries or modules
Some useful things to know while writing code for Archey...

## Configuration
If you're writing an entry, inheriting from the `archey.entry.Entry` class will provide you with configuration in the instance attribute `_configuration`.
```python
from archey.entry import Entry
class MyEntry(Entry):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # Now `self._configuration` contains the configuration.
        some_config_item = self._configuration.get('key')
```

Otherwise, to get the configuration set by the user, import the configuration module and simply instantiate the `Configuration` class:
```python
from archey.configuration import Configuration
config = Configuration()
some_config_item = config.get('key')
```
This works at all times in all modules, since `Configuration` is a singleton which is populated when Archey launches.

`Configuration` is also an iterable, so you can get the whole thing as a `dict` if you really want:
```python
from archey.configuration import Configuration
config_dict = dict(Configuration())
```

# Test guidelines
Archey uses the `unittest` Python module. All of our tests can be found in `archey/test`. Each file is named in the format `test_archey_{module name}`. All entry tests belong in the `entries` subfolder.

## Entries
There are some supplied helper methods in `archey/test/entries/__init__.py` to aid writing clean and stable entry tests. To use them, simply import them, e.g.:
```python
from archey.test.entries import HelperMethods
```

### `entry_mock`
Use to get a mock "instance" of an entry, e.g.:
```python
CPU_mock_instance = HelperMethods.entry_mock(CPU)
```
This method is intended to aid in writing tests for instance methods of an entry. It creates a `MagicMock` which wraps all attributes of the entry, and acts like a "default" entry which inherits from `archey.entry.Entry`. That is to say, it always additionally has:
 * `.name` attribute equal to the class-name of the entry supplied.
 * `.value` attribute as `None`.
 * `._configuration` attribute - see below.

When you use this method, `_configuration` is set as Archey's default configuration by default. There is an optional keyword argument `configuration`, where a dictionary can be supplied that will be merged onto the default configuration. That is to say any specified values are updated, and any new values are added to the default configuration.
```python
CPU_specific_configuration = {
    'a_key': {
        # keys already in this sub-dict but not specified are preserved.
        'existing_key': 'new_value',     # updates the value.
        'non_existing_key': 'new_value'  # adds the key/value pair.
    }
}
CPU_mock_instance = HelperMethods.entry_mock(CPU, configuration=CPU_specific_configuration)
```
In this way, you can always be sure that your methods are dealing with the default configuration, and easily update specific configuration values if required. **Note that you cannot delete key/value pairs already present in the default configuration**, as is consistent with Archey's runtime configuration loading.

## Other
<!-- TODO ? -->
## Step 0: Fork the repository
This is a requirement for GitHub's contribution flow. You need to:
 * Fork this repository.
 * [OPTIONAL] Create a new branch.
 * Make the desired changes in the steps below.
 * Commit your changes to your fork.
 * Open a pull request from your fork to `develop` in this repository.

See the [great GitHub guides](https://guides.github.com/activities/forking/) for help on doing this step.

## Step 1: Determine how to detect your distribution
Archey uses the `distro` Python package to determine the distribution. Running `python3 -m distro -j` should give an output similar to the following:
```
{
    "codename": "focal",
    "id": "ubuntu",
    "like": "debian",
    "version": "20.04",
    "version_parts": {
        "build_number": "",
        "major": "20",
        "minor": "04"
    }
}
```

The key lines to look at are the `id` and `like` lines. If one (or both) of these is populated, then you can continue. Preferentially use the `id` line (e.g. `ubuntu` in this case).

If both of these lines are empty, please [open an issue](https://github.com/HorlogeSkynet/archey4/issues/new/choose) for help.

## Step 2: Add your distribution's ID
In `archey/distributions.py`, add your distribution to the list in the `Distributions` class, with a sensible capitalised name. For example, Ubuntu is in the list as follows:
```python
UBUNTU = 'ubuntu'
```
If the output from above didn't contain an `id`, but has a `like` field, then use that instead (e.g. `debian` in this case). If it already exists, please open an issue for help.

## Step 3: Add ASCII art
We currently prefer ASCII art free of Unicode characters for backwards-compatibility. In `archey/logos`, create a new file (e.g. `ubuntu.py`) and enter your logo in the same style as the other files:
```python
# Describe which logo you're putting here in the first line
"""Ubuntu logo"""
# Use the same sensible capitalised name as before
UBUNTU = [
    # Each line of the logo is a triple-quoted string in this list.
    # Use `{c[0]}`, `{c[1]}`, `{c[2]}`, etc., to provide color.
    # (these will be chosen by you later)
    """{c[0]}Color 0 {c[1]}Color 1 {c[2]}Color 2""",
    """{c[3]}Color 3 {c[4]}Color 4 {c[4]}Color 4"""
]
```

Make sure to add your logo to `archey/logos/__init__.py` with the others:
```python
from archey.logos.ubuntu import UBUNTU
```

## Step 4: Update project constants
The logo you've just added in the previous step has now to be referenced in the `archey/constants.py` module:
```python
LOGOS_DICT = {
    # ...
    Distributions.UBUNTU: logos.UBUNTU,
    # ...
}
```

... but remember! It contained colors, so you'll have to set them anyhow.
For this, find the `archey/colors.py` module, and gather the names of the ones you need.
Then, re-edit `archey/constants.py` and add them:
```python
COLORS_DICT = {
    # ...
    Distributions.UBUNTU: [Colors.RED_BRIGHT, Colors.RED_NORMAL, Colors.YELLOW_BRIGHT],
    # ...
}
```

---

Congratulations, you did it! 🎉
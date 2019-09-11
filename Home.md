Welcome to the sfeprapy wiki!

## Installation

[Python](https://www.python.org/downloads/) 3.7 or later is required. [Anaconda Distribution](https://www.anaconda.com/distribution/#download-section) is recommended for new starters, it includes Python and few useful packages.

pip is a package management system for installing and updating Python packages. pip comes with Python, so you get pip simply by installing Python. On Ubuntu and Fedora Linux, you can simply use your system package manager to install the `python3-pip` package. [The Hitchhiker's Guide to Python](https://docs.python-guide.org/starting/installation/) provides some guidance on how to install Python on your system if it isn't already; you can also install Python directly from [python.org](https://www.python.org/getit/). You might want to [upgrade pip](https://pip.pypa.io/en/stable/installing/) before using it to install other programs.

1. to use `pip` install from PyPI:

    ```sh
    pip install --upgrade sfeprapy
    ```

2. to use `pip` install from GitHub (requires [git](https://git-scm.com/downloads)):

    ```sh
    pip install --upgrade "git+https://github.com/fsepy/SfePrapy.git@master"
    ```

![demo_save_example_input_file](./misc/fig/demo_install_sfeprapy.gif)

## Monte Carlo Simulation (MCS)

[Design Values](Design%20Values.md)

[Random Distributions](sfeprapy.func.mcs_gen%20Introduction.md)

[MCS0 Introduction](sfeprapy.mcs0%20Introduction.md)

[MCS0 Problem Definition](sfeprapy.mcs0%20Problem%20Definition.md)

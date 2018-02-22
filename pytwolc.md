# pytwolc.py: An experimental TWOLC compiler in Python

## Installing the pytwolc.py compiler

The instructions given here apply to Gnu/Linux and Mac OS X paltforms. On Windows 7, similar steps may or may not work.

1. Clone the repository, e.g.

    $ git clone https://github.com/koskenni/pytwolc.git

2. Check that you have a reasonably new version of Python 3.  At least versions 3.5 and 3.6 ought to work. See instructions at the python.org site for instructions, if you need to upgrade your Python 3.

3. Download the HFST finite-state software for Python, e.g.

    $ python3 -m pip install hfst

4. Download the PLY parser generator, e.g.

    $ python3 -m pip install ply

5. You can now run the compiler by giving it an [[example file]] and a two-level [[rule file]]. See separate pages for information on them.

    $ python3 pytwolc.py -e examples.fst -r rules.text


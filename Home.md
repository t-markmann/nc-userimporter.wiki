# Build release packages

Make sure you have all the Python packages installed. Including pyinstaller.

* `git clone https://github.com/t-markmann/nc-userimporter.git`
* `cd nc-userimporter`
* build with pyinstaller
  * Win / Linux: `pyinstaller --onefile nc-userimporter.py`
  * MAC: `~/Library/Python/3.7/bin/pyinstaller --onefile nc-userimporter.py`
* Pack it up. Exclude from zip/tgz file: nc-userimporter.py

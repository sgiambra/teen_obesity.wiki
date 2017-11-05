# Windows
1. The best way to install and use Python is through "Anaconda". If you have a pre-existing python installation, you can choose to keep it alongside Anaconda or uninstall it. Install the .exe file from [this link](https://repo.continuum.io/miniconda/Miniconda2-latest-Windows-x86_64.exe).
2. Open the Start Menu -> "All apps" (at the bottom) -> "Anaconda2" folder -> "Anaconda Prompt". This is the primary terminal through which you will run Python code.
3. Update the "setuptools" package by entering the following command: `python -m pip install -U pip setuptools`
4. Install prerequisites for `gslab_python` with the following command: `pip install mock coverage`
5. Install `git` with the following command: `conda install git`. Make sure to type `y` and press enter when it asks you to "Proceed?".
6. Install `gslab_python` with the following command: `pip install git+https://git@github.com/gslab-econ/gslab_python.git@master`
7. Open the File Explorer, and find the directory of your Stata installation. Mine was in ```C:\ -> Program Files (x86) -> Stata14```. If you are having trouble finding your installation, open Stata, and run the command `adopath`. Entry 1 (BASE) should show a path that ends in `*\ado\base`. The * represents the directory of your Stata installation.
8. In my case, I had two .exe files in this directory: `StataSE-64` and `StataSE-64_old`. Forget about the "old" exe. Hold the "Shift" key and right-click on the `StataSE-64` file. Then click "Copy as path".
9. If you are in Windows 10, open the Start menu and search "View advanced system settings" and click the search result. Otherwise, open the File Explorer, right-click "This PC" on the left-hand side, and click "Properties". Then in the left-hand side, click "Advanced system settings".
10. In the small window that comes up, there are 5 tabs at the top. You should be in the "Advanced" tab. Near the bottom, click the button that says "Environment Variables...".
11. At the top of the new small window that appears, it says "User variables for {your username}". In this panel, click "New". 
12. Type `STATAEXE` as the variable name.
13. Paste the string you copied in (7) as the Variable value and click "OK".
14. Click "OK" again in the "Environment Variables" window.
15. Click "OK" again in the "System Properties" window.
16. If you haven't already, install [GitHub Desktop](https://desktop.github.com/).
17. Clone this repository using GitHub Desktop ([instructions](https://help.github.com/desktop/guides/contributing-to-projects/cloning-a-repository-from-github-to-github-desktop/))
18. Modify "input_params.txt" at "lib/python/obesity" with the position of Google Drive in your local computer
19. Like in (2), open the Anaconda prompt. Here, use `cd` commands to navigate to your clone of the repo. Now, you can use `cd` commands to go into any directory and run code with the command `python make.py` 
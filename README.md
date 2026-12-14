To be completed


1 - The Start (Do once per machine)


Choose yout directory and clone the git:

```
git clone https://github.com/raphatrivium/analysis_DM_2HDM_had.git
```

Get inside the folder:

```
cd analysis_DM_2HDM_had/
```

Clone the HEPHERO git:

```
git clone https://github.com/DESY-CBPF-UERJ/HEPHero.git
```

Create an python enviroment to work:

```
python3 -m venv myenv
```

and activate it:

```
source myenv/bin/activate
```

After the update go to the folder ```PyLib``` inside HEPHero:

```
cd HEPHero/PyLib/
```

and execute the file ```update.sh``` to install several packages needed to work with the output of the HEPHero framework (h5 file):

```
bash update.sh
```

Here we have a problem that we have to check later !!!!.

For some reason we are having a problem with the installation of ```./dist/hepherolib-1.1.6.tar.gz```

with the output: 

```
Already up to date.
Traceback (most recent call last):
  File "*/home/raphael/Desktop/analysis_DM_2HDM_had/HEPHero/PyLib/setup.py", line 1, in <module>
    from setuptools import setup
ModuleNotFoundError: No module named 'setuptools'
WARNING: Requirement './dist/hepherolib-1.1.6.tar.gz' looks like a filename, but the file does not exist
Processing ./dist/hepherolib-1.1.6.tar.gz
ERROR: Could not install packages due to an OSError: [Errno 2] No such file or directory: '*/dist/hepherolib-1.1.6.tar.gz'

```

To fix that, I running

```
sudo bash update.sh
```

and after 

```
bash update.sh
```
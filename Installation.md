## 🔧 Prerequisites installation

In order to use **OPSE**, two package are required:
- Python & Python-pip
- Git

**OPSE** is developed in python so Python and his packet manager **pip** are required.

**Git** is necessary to get all repository of the **OPSE** project (Plugins & Core).

### Linux - Prerequisites installation

#### Python installation

**Python** installation commands for Linux:

```bash
sudo apt-get update
sudo apt-get install python3 -y
sudo apt-get install python3-pip -y
```

> ⚠️ Python version >3.8 is required !

#### Git installation

**Git** package installation for Linux:

```bash
sudo apt-get update
sudo apt-get install git -y
```

### Windows - Prerequisites installation

#### Python installation

For Windows, the Python installation executable can be downloaded from the Python website at the following address:
- <https://www.python.org/downloads/>

> ⚠️ During installation, don't forget to check the *Add Python 3.X to PATH* box. It will add python executable in your  variable `PATH`.

#### Git installation

**Git** executable can be downloaded at the following address:
- <https://git.scm.com/downloads>

## 🔧 OPSE Installation

### Get OPSE Repository

First, you will need to get **OPSE** repositories. It is possible with the `git` command:

```bash
git clone --recurse-submodules https://github.com/OPSE-Developers/OPSE-Framework.git
```

The `--recurse-submodules` option allows to clone all plugins in the `/core/tools/` directory.

Once you got the repositories, you have to install OPSE requirements.

```bash
python3 -m pip install -r requirements.txt
```

Once requirements are installed you can launch `./opse.py` launcher.
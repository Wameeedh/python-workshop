# Getting Started with Python

This guide walks you through installing Python, setting up a text editor, and running your first program. Do this before the workshop so we can spend the session writing code.

## 1. Install Python

### Linux

Most Linux distributions already include Python 3. Check by opening a terminal and running:

```bash
python3 --version
```

If you see a version number (for example `Python 3.12.1`), Python is installed. If not, install it with your package manager:

```bash
# Debian / Ubuntu
sudo apt update
sudo apt install python3 python3-pip

# Fedora
sudo dnf install python3 python3-pip

# Arch
sudo pacman -S python python-pip
```

Verify again with `python3 --version`.

### Windows

1. Go to the official download page: https://www.python.org/downloads/windows/
2. Download the latest stable installer for Windows.
3. Run the installer.
4. **Important:** check the box **"Add python.exe to PATH"** on the first screen.
5. Click **Install Now** and wait for it to finish.

Verify by opening PowerShell or Command Prompt and running:

```cmd
python --version
```

If that does not work, try the Python launcher:

```cmd
py --version
```

## 2. Install a text editor

To write Python code you need a text editor. Any editor works — Notepad, gedit, Sublime Text, Vim, or IDLE (included with Python). We recommend **Visual Studio Code (VS Code)**, which is free and available on both Linux and Windows.

### Linux

The easiest way is through your distribution's package manager, or via the official download:

```bash
# Debian / Ubuntu (via apt)
sudo apt update
sudo apt install code
```

For other distributions, or if the package is not available, download the `.deb` or `.rpm` package from https://code.visualstudio.com/download and install it with your package manager.

### Windows

1. Go to https://code.visualstudio.com/download.
2. Download the Windows installer (User Setup is fine).
3. Run the installer and follow the prompts.
4. Open VS Code from the Start menu to verify it works.

Optional: install the **Python** extension in VS Code (open the Extensions view and search for "Python") for syntax highlighting and easier running of your code.

## 3. Run your first program

Create a file named `hello.py` in a folder you can easily find — using your text editor (for example VS Code) — and put this line in it:

```python
print("Hello, World!")
```

Save the file, then run it from a terminal in the same folder:

```bash
# Linux
python3 hello.py
```

```cmd
:: Windows
python hello.py
```

You should see:

```
Hello, World!
```

You can also open `hello.py` in VS Code and use its Run button, or use IDLE (included with Python on Windows), to run it from there.

**That's it** — you are ready for the workshop. Bring your laptop with Python and a text editor installed, and this test working.

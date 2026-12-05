# Getting Started with Python

This guide walks you through installing Python and running your first program. Do this before the workshop so we can spend the session writing code.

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

## 2. Run your first program

Create a file named `hello.py` in a folder you can easily find, and put this line in it:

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

You can also open `hello.py` in any text editor (VS Code, Notepad, gedit) or in IDLE (included with Python on Windows) and run it from there.

**That's it** — you are ready for the workshop. Bring your laptop with Python installed and this test working.

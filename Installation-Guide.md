# 🧠 SPM Python Installation Guide

This guide will help you install all the necessary components to use **SPM Python**.

## 🚀 TL;DR

Just need the essentials? Here you go:

- 📦 Install [**Python 3.12**](https://www.python.org/downloads/release/python-31210/): [Windows](https://www.python.org/ftp/python/3.12.10/python-3.12.10-amd64.exe) | [Apple](https://www.python.org/ftp/python/3.12.10/python-3.12.10-macos11.pkg)
- 🧪 Install [**Matlab Runtime R2024b**](https://www.mathworks.com/products/compiler/matlab-runtime.html): [Directly from Matlab](https://github.com/spm/spm-python/wiki/Installation-Guide#-option-a-you-have-a-matlab-license-with-r2024b) | [Windows](https://ssd.mathworks.com/supportfiles/downloads/R2024b/Release/6/deployment_files/installer/complete/win64/MATLAB_Runtime_R2024b_Update_6_win64.zip) | [Linux](https://ssd.mathworks.com/supportfiles/downloads/R2024b/Release/6/deployment_files/installer/complete/glnxa64/MATLAB_Runtime_R2024b_Update_6_glnxa64.zip) | [Apple Intel](https://ssd.mathworks.com/supportfiles/downloads/R2024b/Release/6/deployment_files/installer/complete/maci64/MATLAB_Runtime_R2024b_Update_6_maci64.dmg.zip) | [Apple Silicon](https://ssd.mathworks.com/supportfiles/downloads/R2024b/Release/6/deployment_files/installer/complete/maca64/MATLAB_Runtime_R2024b_Update_6_maca64.dmg)
- 💡 Install **SPM Python**:
  ```bash
  pip install spm-python
  ```

---

## 🔧 Overview

To get started, you’ll need to install the following:

1. **Matlab Runtime**  
2. **Python (3.9–3.12)**  
3. **SPM Python**

---

## ① Install Matlab Runtime

### ✅ Option A: You **have** a Matlab license with **R2024b**
1. Open **Matlab R2024b**
2. Go to **Apps > Get More Apps**
3. Search for and install **Matlab Compiler SDK**

### ❌ Option B: You **don’t have** Matlab
1. Download the **Matlab Runtime** online:  
   [➡️ Matlab Runtime Download Page](https://www.mathworks.com/products/compiler/matlab-runtime.html)
2. Make sure to select:
   - **Version:** `R2024b`
   - **Platform:** Your OS (Windows/macOS/Linux)
3. Use the **default installation path** for simplicity

---

## ② Install Python

> ℹ️ **Note on Python Compatibility with MATLAB**  
> Your Python version **must match** the MATLAB version you are using.  
> To check compatible versions, visit:  
> [https://www.mathworks.com/support/requirements/python-compatibility.html](https://www.mathworks.com/support/requirements/python-compatibility.html)


> For Matlab R2024b, Python 3.9 to 3.12 is required

- ✅ Recommended: [Download Python 3.12](https://www.python.org/downloads/release/python-31210/)
- ⚠️ On **Windows**, **do not** use the Microsoft Store version

---

## ③ Install SPM Python

### Step 1: Open a terminal

- **Windows:** Open Command Prompt  
- **macOS/Linux:** Open Terminal

### Step 2: Install the package

```bash
pip install spm-python
```

---

## 🧪 Test Your Installation

1. Open a Python console:
   - **macOS:** `mwpython`
   - **Windows/Linux:** `python`

2. In Python, run the following:

```python
from spm import spm
spm()
```

You should see the SPM interface launch. You're good to go! 🎉
